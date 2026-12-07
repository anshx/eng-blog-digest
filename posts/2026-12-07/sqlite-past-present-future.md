---
title: "SQLite: Past, Present, and Future"
source: https://vldb.org/pvldb/volumes/15/paper/SQLite%3A%20Past%2C%20Present%2C%20and%20Future
author: Kevin P. Gaffney, Martin Prammer, Larry Brasfield, D. Richard Hipp, Dan Kennedy, Jignesh M. Patel
company: University of Wisconsin-Madison / SQLite developers
date_posted: 2022-09-01
date_digested: 2026-12-07
---

# SQLite: Past, Present, and Future

## What's new to learn

1. **The serverless database model**: eliminating the process boundary between the database and the application doesn't just reduce latency — it fundamentally changes *which* design problems exist. Connection pooling, session management, network serialization, and cross-process crash recovery are all non-problems when the database is a library.

2. **VDBE coroutines for subquery execution**: SQLite compiles SQL to bytecode for a virtual machine called the VDBE (Virtual DataBase Engine), and sub-queries are implemented as first-class coroutines that share the same VDBE stack. The `OP_Yield` opcode suspends a subquery and returns a row to the outer query, making nested SQL transparent at the execution layer without callbacks or continuations.

3. **Page-granularity B-tree storage with write-ahead logging**: SQLite stores every table row and index entry in fixed-size pages (default 4 KB) in a single file. Its WAL mode enables concurrent readers and a single writer by decoupling "where committed data lives" from "which data is current," giving MVCC-lite semantics without transaction IDs.

## Prerequisites

- **B-trees**: how interior nodes hold separator keys and child pointers; how leaf nodes store actual records. The archive's ART, Bε-tree, and BwTree posts all assume this.
- **Write-Ahead Logging (WAL)**: the invariant that every modification must be durable in the log before it can reach the data pages. The ARIES post covers this in depth.
- **Volcano/iterator model of query execution**: the idea that each operator is a coroutine that calls `next()` on its children and returns one tuple at a time. The MonetDB/X100 post introduces this as the model that vectorized execution improves upon.
- **Coroutines** (not strictly required, but helpful): the concept that a function can suspend mid-execution and be resumed from the same point.

## The core idea

Every design decision in a client-server database — connection multiplexing, wire protocol, authentication, shared buffer pool, background writer, autovacuum daemon — exists because the database must serve processes it cannot trust and must survive crashes independently.

SQLite makes a radical simplifying observation: *if you give up multi-process access, all of that complexity disappears*. The application links `libsqlite3.so` as a library. The database "server" is the application itself. There is no listening socket, no connection handshake, no authentication.

This isn't just a packaging difference. Because SQLite runs in-process:

- Reads and writes cross zero network serialization boundaries — `sqlite3_step()` is a function call.
- The "connection" is a struct on the heap; a database "open" is a file open, not a socket connect.
- Crash recovery is the responsibility of the caller's process (which SQLite handles via WAL/journal), not an external daemon.
- The entire source is 230,000 lines of heavily-tested C, versus millions for Postgres or MySQL.

The result: for read-heavy OLTP workloads on a single machine, SQLite routinely outperforms client-server databases by 10–50× on the same hardware, purely because of the eliminated round-trip overhead.

## Mechanics

### Storage: the page-based B-tree file

The database file is a sequence of fixed-size pages (default 4096 bytes, configurable 512–65536). Every page serves exactly one of three roles:
- **Table leaf page**: stores up to `N` row payloads, encoded as variable-length integer keys (rowids) followed by the row's field values in a compact binary format.
- **Table interior page**: holds `M` separator rowids and child page numbers; navigated during lookups.
- **Index pages**: parallel B-tree structure where the key is the indexed column value concatenated with the rowid, and the payload is empty (or the remaining columns for a covering index).

The first page is a "database header" that contains the page size, file version, the root page numbers for each table and index, and the WAL position.

Overflow pages handle payloads larger than roughly half a page; a chain of overflow pages stores the remainder of large BLOBs or long VARCHAR values.

### Concurrency: rollback journal and WAL mode

SQLite has two durability modes:

**Delete/rollback mode** (default before SQLite 3.7.0): on `BEGIN WRITE`, copy the original pages to a rollback journal file (`.db-journal`). Write in-place. On `COMMIT`, fsync the modified pages, then delete the journal. On `ROLLBACK` or crash, restore from the journal. Readers block writers because readers might be reading pages the writer hasn't journaled yet.

**WAL mode** (default for many deployments): instead of modifying pages in-place, all writes go to a separate WAL file (`.db-wal`). The original database file is *never modified during a transaction*. On `COMMIT`, the writer appends a commit frame to the WAL and fsyncs it; the commit is durable. Readers check the WAL-index (a memory-mapped shared-memory file, `.db-shm`) to find the most-recent commit that is at or before their snapshot timestamp, then read pages from either the WAL or the database file.

The WAL-index stores a compact hash table mapping (page number → WAL offset of its last committed version). A reader walks this table to decide where to find each page. This lookup is O(1) per page and happens in shared memory, so it costs a few hundred nanoseconds rather than a disk seek.

**Checkpointing**: eventually the WAL must be folded back into the database file. A checkpoint (triggered automatically when the WAL exceeds a threshold, or explicitly via `PRAGMA wal_checkpoint`) copies WAL frames back to the database in page-number order. Because checkpointing only copies pages that no live reader is using (tracked via "read locks" in the WAL-index), it is safe to run concurrently with readers.

Result: WAL mode gives readers-never-block-writers and writer-never-blocks-readers (at the cost of one writer at a time, and a background checkpoint obligation).

### Query compilation: the VDBE bytecode machine

SQLite compiles SQL text through four stages:

1. **Tokenizer + Parser**: a hand-written recursive-descent parser produces an AST.
2. **Semantic analysis**: resolves column names and table references; type-affinity checking.
3. **Query planner**: chooses indexes, determines join order using the N-nearest-neighbor algorithm over estimated row counts.
4. **Code generator**: traverses the query plan and emits VDBE instructions.

The VDBE is a register-based virtual machine with roughly 160 opcodes. It has an array of "registers" (typed values: null, integer, float, text, blob) and a program counter. Key opcodes include:
- `OP_OpenRead r, pgno, ncols`: open a cursor on the B-tree rooted at `pgno`.
- `OP_SeekGE r1, dest, r2`: advance cursor to first row with key ≥ register r2; jump to `dest` if none found.
- `OP_Column r_cursor, col, r_dest`: read column `col` of the current row into register.
- `OP_ResultRow r_start, n`: emit registers `r_start` through `r_start+n-1` as one result row.
- `OP_Yield r_coro`: suspend execution, returning to the VDBE that invoked this coroutine.

### Coroutines for subquery execution

Here is the genuinely novel part: in SQLite, every subquery (a coroutine-based "subroutine" in VDBE terms) is compiled to a separate VDBE "co-routine program" that is wired into the outer query through `OP_InitCoroutine` and `OP_Yield`.

Consider a query like:
```sql
SELECT * FROM orders
WHERE customer_id IN (SELECT id FROM customers WHERE country = 'US');
```

The inner `SELECT id FROM customers WHERE country = 'US'` is compiled to a VDBE sub-program that, on each `OP_Yield`, produces one customer ID and suspends. The outer query loop calls `OP_Yield` on the coroutine to get the next value, checks whether the current order's customer_id matches, and continues.

This matters because:

- **No materialization**: the subquery is not executed in full upfront, then the results stored in a temp table. Each row is produced on demand.
- **No callbacks**: the inner and outer loops are not entangled through function pointers. They are two flat loops connected by `OP_Yield`.
- **Composable**: a coroutine can itself contain a nested coroutine; the VDBE stack handles multiple levels of nesting naturally.

This is cooperative multitasking applied to query execution. The Volcano model achieves the same demand-driven evaluation via virtual function dispatch (`operator.next()`); SQLite's coroutine approach achieves it via cooperative stack switching within a single process, without the per-call overhead of virtual dispatch.

### Why SQLite is slow at analytics

The paper benchmarks SQLite on the Star Schema Benchmark (SSB), a typical analytical workload. SQLite is 100–500× slower than DuckDB on these queries. The reasons are architectural:

1. **Row-at-a-time execution**: the VDBE processes one row per `OP_ResultRow`. The MonetDB/X100 post showed that this causes cache misses on every row, costing ~49 cycles/tuple vs. ~2 for vectorized execution.
2. **No SIMD**: the VDBE's register machine has no concept of SIMD predicates or vectorized projections.
3. **No late materialization**: SQLite reads all columns from a page even if only one is needed.
4. **No compression**: the binary page format is not compressed; columnar stores like Parquet achieve 5–10× space reduction.

The paper proposes "SQLite+DuckDB": replace SQLite's query engine with DuckDB's while keeping SQLite's storage layer. DuckDB can use SQLite's B-tree cursors to scan rows and hand them to DuckDB's vectorized engine. This hybrid achieves 4.2× speedup on SSB while maintaining SQLite's single-file, in-process, zero-dependency deployment model.

## Where it breaks

**Single writer at a time**: even in WAL mode, SQLite serializes all writes. For write-heavy workloads on multi-core machines, this is a hard limit. Postgres and MySQL use row-level locking or MVCC to allow concurrent writers.

**No horizontal scaling**: there is no replication, sharding, or distributed transaction protocol in SQLite. It is emphatically a single-machine database.

**Analytics at scale**: as shown by the paper, full table scans over millions of rows are order-of-magnitude slower than columnar engines. SQLite is not a data warehouse.

**Long-running transactions hold the write lock**: a transaction that takes hours (e.g., a migration) blocks all other writers for the duration. The WAL shrinks this window for readers but not for concurrent writers.

**Large datasets**: the design assumes the working set fits in RAM (or the OS page cache). A 1 TB database on a machine with 16 GB of RAM will thrash. Server databases have smarter buffer pool managers that handle this gracefully.

## Why it works

**The process-boundary removal is a category collapse, not an optimization**. Eliminating the network boundary between caller and database doesn't just halve a round-trip time — it removes the entire *class* of problems caused by not sharing an address space. No connection pooling, no protocol negotiation, no serialization of query results into a wire format, no deserialization on the other side, no ACLs on network ports, no background writer process to coordinate with.

The deeper principle is the same End-to-End Argument (covered in the archive) applied to data locality: if the caller and the database are in the same process, the caller *is* the database. The reliability and security guarantees enforced at the network boundary are redundant — the caller already has access to the data.

**The coroutine insight is lazy evaluation for SQL**. In SQL, every subquery is semantically a function that returns a result set. In a traditional iterator model, that function is virtualized via a `next()` interface. In SQLite, it is a coroutine with explicit suspend/resume. The two are equivalent in behavior but differ in mechanism: coroutines allow the compiler to optimize the shared-stack layout and the register assignments across the boundary, something that is harder through opaque virtual calls.

This is the same lazy pull-evaluation pattern as:
- Haskell's lazy thunks (evaluate only when forced)
- Python generators (yield/send)
- Reactive Streams (subscribe → produce on demand)
- The Volcano iterator model (pull from child only when parent calls next)

SQLite just implements it with the minimum possible overhead: a stack pointer swap and a jump, both of which fit in a single cache line.

**Single-file = single failure domain**. Because all data lives in one file — schema, data pages, index pages, free-list pages — there is exactly one consistency point for crash recovery. Postgres has tablespace directories, pg_wal, pg_clog, pg_multixact — a crash recovery procedure that must reconcile multiple directories. SQLite's WAL and the database file are the only two things to reconcile, and the protocol is a single atomic "switch to committed WAL frames on next open."

## Going deeper

1. **SQLite's official architecture documentation** at [sqlite.org/arch.html](https://www.sqlite.org/arch.html) — the authoritative description of the tokenizer, parser, code generator, VDBE, B-tree, and OS interface layers written by the SQLite team.

2. **"DuckDB: an Embeddable Analytical Data Management System"** by Mühleisen and Raasveldt (SIGMOD 2019) — the complementary paper describing why DuckDB makes the opposite architectural bet from SQLite (columnar, vectorized, OLAP-first) while sharing the same in-process, single-file deployment model. Reading both together makes the analytical OLTP/OLAP tradeoff vivid.

3. **WiscKey: "Separating Keys from Values in SSD-Conscious Storage"** (covered in the archive, 2026-08-30) — how the same kind of single-insight architectural simplification (sort by pointer, not by payload) achieves massive write-amplification reduction in LSM trees. The mental habit of "what constraint is everyone else accepting that we can question?" runs through both SQLite and WiscKey.
