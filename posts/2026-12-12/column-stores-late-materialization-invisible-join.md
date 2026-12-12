---
title: "Column-Stores vs. Row-Stores: How Different Are They Really?"
source: https://dl.acm.org/doi/10.1145/1376616.1376701
author: Daniel J. Abadi, Samuel Madden, Nabil Hachem
company: MIT / University of Maryland
date_posted: 2008-06-01
date_digested: 2026-12-12
---

# Column-Stores vs. Row-Stores: How Different Are They Really?

## What's new to learn

1. **Late materialization**: Rather than assembling multi-column row tuples immediately at scan time, a column store can keep each column as a dense array of integer *positions* through every operator — deferring the expensive tuple assembly until the last possible moment. This is the single largest source of column store speedup over a row store with projection pushdown.

2. **Invisible join**: For star-schema queries, the standard hash join against a dimension table can be replaced by a per-column bit-array lookup indexed by FK value — no hash table, no join-key materialization, no probe step. The join disappears from the logical plan; it becomes a bit-array and an AND of position lists.

3. **Compression as an execution primitive**: Column-major layout enables homogeneous-type compression (run-length, delta, bit-packing) that lets predicates and aggregates execute *on compressed data without decompressing* — so compression reduces not just storage but actual CPU work.

## Prerequisites

- **Star schema / data warehouse patterns**: a large fact table (e.g., `lineorder`) FK-joined to small dimension tables (e.g., `date`, `customer`, `product`). Most analytical queries touch 2–5 columns of the fact table but filter on dimension columns.
- **How a row-store query plan works**: scan → filter → hash join → aggregate, with the scan immediately materializing rows as tuples.
- **Vectorized execution** (MonetDB/X100 post in this archive): the idea of processing data in vectors of ~1000 values to stay cache-resident. That post covers *how to process a batch*; this post is about *what representation to pass between operators*.

## The core idea

The standard explanation for why column stores are fast — "they only read the columns a query touches" — turns out to be only a small part of the story.

The paper tests this by simulating column store optimizations *inside a row store*, incrementally adding each feature. The result: naive column-projection in a row store gives only ~1.5–2× speedup over a full scan. The 50–1000× speedups seen in real column stores come from three algorithmic ideas that become possible only when data *stays in columnar form through the pipeline*:

**1. Keep positions, not tuples.** Every operator — filter, join, aggregate — takes a **position array** (a list of integer row indices satisfying the current predicate set) and returns a narrower position array. The final `SELECT` clause is the only point where column values are fetched and assembled into output rows.

**2. Turn star-schema joins into bit-array lookups.** For a fact-dimension join, pre-filter the dimension table to get a bitmap indexed by FK value; then scan the fact table's FK column and look up each value in O(1). This is semantically a join but has no join keys, no hash table, and costs the same as a predicate scan.

**3. Operate on compressed data.** Since a column holds a single type, you can apply compression that also makes computation faster. A run-length-encoded column's predicate check costs O(runs), not O(rows).

The paper's headline result on the Star Schema Benchmark Q1.1: a row store baseline takes ~11 seconds; a column store with all three features takes ~0.006 seconds — a 1,800× gap, most of which cannot be explained by projection alone.

## Mechanics

### Late materialization in detail

In a traditional scan, the operator reads column A, B, C, constructs a tuple `{A=v1, B=v2, C=v3}`, filters it, and passes the tuple downstream. By row 10, the tuple has been touched three times in memory (one per column) even if only the predicate column is relevant.

With late materialization:

1. **Scan `A`** (the predicate column): emit a **position bitmap** of rows where `A` satisfies the predicate.
2. **Scan `B`** using that bitmap: for each set position `i`, read `B[i]`; apply any `B` predicate; emit a narrower bitmap. No tuple construction.
3. Repeat for further predicates.
4. **Final project**: with the final position array in hand, fetch actual values from every needed column only at surviving positions; now construct tuples.

What passes between operators is an integer array (8 bytes per row), not a full tuple (potentially 100s of bytes per row). Cache pressure, branch misprediction, and memory bandwidth all improve.

The technique works because relational algebra's pipeline operators are *referentially transparent* on row identity: you can pass a surrogate row-id through every operator and fetch actual column values only when the query semantics demand it.

### Invisible join in detail

Consider the classic SSB query pattern:

```sql
SELECT sum(lo_revenue)
FROM   lineorder, date, supplier
WHERE  lo_orderdate = d_datekey
  AND  d_year = 1994
  AND  lo_suppkey = s_suppkey
  AND  s_nation = 'UNITED STATES';
```

**Traditional column store (early materialization)**:
1. Build hash table on `date` where `d_year=1994` (keyed by `d_datekey`).
2. Build hash table on `supplier` where `s_nation='UNITED STATES'` (keyed by `s_suppkey`).
3. Scan `lineorder`, probe both hash tables, produce matching tuples.
4. Aggregate.

**Invisible join** (requires that FK domains are integer-valued and bounded):

**Dimension-side pass** (run once per unique FK domain value):
1. Scan `date.d_year`, filter `= 1994` → collect matching `d_datekey` values → store in a **bit vector** `Bdate` of size |d_datekey domain|. `Bdate[k] = 1` iff datekey `k` satisfies the predicate.
2. Same for `supplier.s_nation = 'UNITED STATES'` → bit vector `Bsupp` over suppkey domain.

**Fact-side pass**:
3. Scan `lineorder.lo_orderdate` (a single column of integers) → for each row `i`, emit position `i` iff `Bdate[lo_orderdate[i]] = 1`. This is an O(1) array lookup per row, no hash probe.
4. Intersect with positions where `Bsupp[lo_suppkey[i]] = 1`.
5. Scan `lineorder.lo_revenue` only at surviving positions → aggregate.

There is no traditional join. The dimension hash tables are replaced by dense bit vectors whose lookups are SIMD-amenable. The name "invisible" reflects that this structure looks like a predicate scan on the fact table, not a join.

**Why FK domains are dense integers**: In a column store, fact-table FK values are typically dictionary-encoded into compact integers (0..N-1) at load time. The bit vector is indexed by that integer, so its size is O(dimension table cardinality), which is small (thousands to millions, not billions).

### Compression as an execution primitive

The key distinction from row-store compression: in a column store, all values in a buffer belong to the same attribute, so the codec can exploit:

- **Run-length encoding (RLE)**: `d_year` for 1994 is stored as `(1994, 365)` rather than 365 individual values. A `d_year = 1994` predicate scans O(distinct_years) entries, not O(rows).
- **Dictionary encoding**: string columns like `s_nation` map to small integers, so comparisons become integer comparisons, and the dictionary is tiny enough to fit in L1.
- **Bit-packing**: an attribute with 256 distinct values fits in 1 byte, or 8 values per 64-bit word with SIMD extraction.
- **Delta encoding**: monotone sequences (timestamps, auto-increment IDs) store only deltas; the predicate `ts > T` becomes a range check on a small delta.

The critical property: every operator in the pipeline can be implemented to work *directly on these compressed representations*. An RLE column's group-by sums runs × aggregation value instead of iterating each row. A bit-packed column's equality check uses SIMD to test 8 values at once. Decompression occurs only when the tuple assembly step (late materialization) writes output.

### Putting it together: breakdown of SSB Q1.1 gains

The paper isolates each factor by adding one feature at a time to a row store baseline (approximated numbers from the paper's Table 2 discussion):

| Configuration | Relative speedup |
|---|---|
| Row store baseline | 1× |
| + column projection only | ~1.5× |
| + compression | ~8× |
| + late materialization | ~25× |
| + block iteration | ~37× |
| + invisible join | ~50× |
| Full column store (C-Store) | ~1800× |

The gap between "column projection only" and the full column store is entirely explained by these algorithmic ideas — not by the physical storage format.

## Where it breaks

**Write-intensive workloads**: Updating a row requires writing to N separate column files, one per attribute. OLTP at any significant UPDATE rate is not viable. Column stores accept this trade-off for append-heavy analytical workloads.

**Narrow point lookups**: `SELECT * FROM users WHERE user_id = 42` reads one row across all columns. Late materialization adds overhead (constructing position arrays for a single result row). Row stores win here.

**Invisible join requires star schema structure**: The bit-vector approach works when FK domains are dense integers of bounded cardinality. Snowflake schemas (FK to FK) or many-to-many joins require hash joins at some level. The invisible join does not compose transitively.

**Memory pressure for wide position arrays**: For high-selectivity predicates (most rows pass), position arrays are as large as the full column. The bitmap representation helps, but with 10% selectivity and 10B rows, the position list is 1B entries × 4 bytes = 4 GB.

**Sort order conflicts**: Compressing for one query's sort order may hurt another. C-Store uses multiple "projections" (sorted copies of the same column), each optimized for a different access pattern. This multiplies storage.

## Why it works

The deeper principle: **query execution should preserve each data structure's cheapest representation through every operator, deferring coercion into an expensive representation until the query semantics require it.**

A multi-column row tuple is expensive: it's large (can't fit many in cache), heterogeneous (can't use SIMD), uncompressed (all columns are decoded eagerly), and strongly typed (can't be operated on without interpreting all fields).

A position array is cheap: a dense integer array, tiny (8 bytes per surviving row), cacheable, SIMD-friendly, and type-independent.

The column store's insight is to build its entire execution engine around the invariant that *operators consume and produce position arrays*, with column values fetched only on demand. This is:

- **Lazy evaluation in functional languages**: don't evaluate a thunk until its result is demanded by the program. Here: don't fetch column values until they're demanded by the output.
- **FlashAttention's tiling**: never materialize the N×N attention matrix; operate on tiles that fit in SRAM. Here: never materialize full rows; operate on integer position arrays.
- **Predicate pushdown in SQL planners**: filter before joining, so joins operate on fewer rows. Here: taken further — work only on row *identifiers* through every operator.
- **Register renaming in CPUs**: decouple the logical "which value" from the physical "where it lives." Here: decouple logical row identity (position) from physical column values.

The invisible join makes this concrete: a SQL `JOIN` is semantically a Cartesian product filtered by an equality condition. When the FK domain is a dense integer range, an equality condition is equivalent to a bit-array membership test. The "join" becomes an O(1) lookup per fact row — the same transformation that turns any equality-based dispatch from a hash lookup into an array index.

## Going deeper

1. **"The Design and Implementation of Modern Column-Oriented Database Systems"** (Abadi, Boncz, Idreos, 2012, *Foundations and Trends in Databases*) — comprehensive survey of C-Store, MonetDB, Vertica, ParAccel, and VectorWise; covers each optimization in production depth. Available at [ir.cwi.nl/pub/21772](https://ir.cwi.nl/pub/21772/1900000024-Abadi-Vol5-DBS-024.pdf).

2. **"C-Store: A Column-Oriented DBMS"** (Stonebraker et al., VLDB 2005) — the academic prototype that the 2008 paper used as its column store reference. Introduces the distinction between *storage keys* (physical sort order) and *join indices* (pre-computed FK → position maps), which are the hardware prerequisite for the invisible join.

3. **DuckDB VLDB 2019 paper: "DuckDB: an Embeddable Analytical Database"** (Raasveldt and Mühleisen) — describes how DuckDB re-implements these ideas in a library with vectorized execution and late materialization, and how integrating them with an in-process buffer manager (instead of a client-server model) closes the remaining constant factors. See also the follow-up 2025 VLDB work on *selective* late materialization, which shows that early materialization can be better for very wide queries.
