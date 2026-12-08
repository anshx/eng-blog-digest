---
title: "Are You Sure You Want to Use MMAP in Your Database Management System?"
source: https://db.cs.cmu.edu/mmap-cidr2022/
author: Andrew Crotty, Viktor Leis, Andrew Pavlo
company: Carnegie Mellon University
date_posted: 2022-01-09
date_digested: 2026-12-08
---

# Are You Sure You Want to Use MMAP in Your Database Management System?

## What's new to learn

1. **mmap IS a buffer pool — just one the OS controls**: mmap maps a file's byte range directly into the process's virtual address space, so reading a byte "from the file" is actually loading a physical page on demand. That IS a buffer pool: a mapping from file offset to physical memory, with eviction on memory pressure. The difference is that all policy decisions (eviction order, writeback timing, prefetch) are made by the kernel, which has none of the DBMS's application-level knowledge.

2. **Page fault overhead is fundamentally synchronous and unschedulable**: When a buffer pool needs a cold page it can issue a `pread()` asynchronously (via `io_uring`, AIO, or a thread pool), overlap it with other work, and wake the waiting transaction exactly when the page arrives. When mmap needs a cold page the hardware raises a synchronous page fault: the CPU takes a trap, the thread blocks in kernel mode, and no other work from that thread proceeds until the page is loaded. There is no portable "async mmap" at the POSIX level.

3. **TLB shootdown scales with core count, not eviction count**: Evicting a page from an mmap'd region requires the kernel to invalidate TLB entries on every core sharing the mapping. This is done by sending an inter-processor interrupt (IPI) to each core. At 128 cores, one eviction generates ~128 IPIs. Under memory pressure, eviction rate × core count IPIs per second accumulates into a coordinated overhead that buffer-pool eviction never pays (because pool eviction changes which physical page backs a fixed virtual address, which costs no cross-core synchronization).

## Prerequisites

- **Virtual memory and page tables**: pages, the TLB, page faults, the difference between a virtual and physical address.
- **Write-ahead logging (WAL)**: the STEAL/NO-FORCE policy — that a DBMS may evict an uncommitted dirty page to disk (STEAL) only if the corresponding WAL record was written first, so crash recovery can undo it.
- **POSIX mmap basics**: `mmap(fd, offset, length, MAP_SHARED)` creates a virtual memory window onto a file; reads and writes go through the OS page cache; `msync()` forces dirty pages to disk.

## The core idea

A database buffer pool is the entity responsible for three things:

1. **Demand-loading pages** from the file into memory when a query needs them.
2. **Controlling writeback order** so dirty data pages never reach disk before their WAL records do (STEAL/NO-FORCE invariant).
3. **Evicting pages** according to a policy that the DBMS can observe and tune (recency, frequency, query plan hints).

mmap performs all three — but entirely inside the kernel, with no application input. The kernel does not know about transaction boundaries, WAL ordering constraints, or which pages a query plan will access next. It knows only virtual addresses and LRU approximations.

The result is a buffer pool with the wrong implementation owner: the entity managing the resource (the OS) is not the entity with the knowledge to manage it correctly (the DBMS). This is a direct violation of the End-to-End Argument: correctness requires application-level participation at both endpoints, and "the kernel said the page is in memory" is a statement about kernel policy success, not DBMS invariant success.

The practical consequences are four distinct failure modes, described below.

## Mechanics

### Failure mode 1: Dirty page writeback ordering

The WAL protocol requires that a dirty data page D must not reach disk before its log record L is durable. This guarantees that crash recovery can undo a partially-written transaction by replaying L and rolling back D.

A buffer pool enforces this invariant by tracking each dirty page's recovery LSN (the LSN of the latest WAL record that modified it). Before evicting page D, it flushes the WAL through D's LSN, then writes D.

With mmap, the kernel's `kswapd`/`pdflush` background threads write dirty pages in memory-pressure order — which is unrelated to LSN order. There is no hook to intercept a writeback and check the WAL first. The only workaround is `msync(MS_SYNC)` before every write, which forces an immediate synchronous flush to disk, destroying the entire caching benefit of mmap.

This is not a theoretical concern. MongoDB's original MMAP v1 storage engine suffered exactly this failure mode and was deprecated in MongoDB 3.2, removed in 4.0. InfluxDB similarly replaced its mmap-based I/O layer after encountering severe data-consistency issues and performance instability once databases grew beyond a few GB.

### Failure mode 2: Synchronous page faults with no async escape

A cold page miss in a traditional buffer pool is explicit: the DBMS calls `pread(fd, buf, 4096, offset)`. It can issue this call:
- **Asynchronously** via `io_uring` (submit and get a completion event later)
- **Concurrently** by running it in a background thread while the transaction does other work
- **Prefetched** by looking ahead in the query plan and issuing reads before they're needed

A cold page miss with mmap is implicit: the first access to the virtual address at `base + offset` triggers a hardware page fault (a CPU trap). The kernel takes control, initiates synchronous I/O, and returns control to the thread only after the page is loaded. The thread cannot do other work. There is no POSIX API to register a "wake me when this virtual address becomes resident" callback, so the async-I/O patterns that make buffer pools efficient are structurally unavailable with mmap.

Measured page fault latency on modern NVMe SSDs is roughly 50–100 µs per cold page. Under concurrent load, faults queue up: when N threads simultaneously fault on N distinct pages, they serialize through the kernel's page-fault handling and disk queue, adding N × 100 µs of effective latency to queries that would otherwise parallelize.

### Failure mode 3: I/O errors become unrecoverable signals

With `pread()`, a disk I/O error returns `-1` with `errno = EIO`. The DBMS catches this, aborts the affected transaction, marks the page as unavailable, logs the error, and continues serving other transactions.

With mmap, a disk I/O error while loading a page generates a `SIGBUS` signal. `SIGBUS` cannot be caught in a way that safely continues execution: the signal handler's context does not know which query or transaction caused the fault, what lock was held at the time, or what cleanup is required. The only safe response is to terminate the process. For a production DBMS handling thousands of concurrent transactions, this is catastrophic.

SQLite, which supports optional mmap since 3.7.17, explicitly notes this in its documentation: a SIGBUS from mmap will kill the process, and SQLite has no way to prevent it. SQLite therefore limits its mmap use to read-only paths in WAL mode.

### Failure mode 4: TLB shootdown amplification

The TLB (Translation Lookaside Buffer) on each CPU core caches virtual-to-physical address translations. When the kernel evicts a physical page from an mmap'd region, it must invalidate the TLB entries on every core that has mapped that region. This is done by sending an IPI (Inter-Processor Interrupt) to each of those cores, interrupting whatever work they are doing to perform the TLB flush.

At 128 cores, one mmap eviction = ~128 IPIs. At 10,000 evictions per second (not unusual under memory pressure), = 1,280,000 IPIs per second, all cores, per process.

A traditional buffer pool avoids this entirely. The pool is a fixed virtual address range (a large mmap'd anonymous region or a slab allocator). "Evicting" page D and "loading" page E means: copy E's bytes into D's fixed virtual address slot. The virtual→physical mapping for that slot changes, but only on the local core (at the next TLB miss). No IPI is needed because no other core's TLB cached the old mapping in a way that matters.

The buffer pool's eviction is O(1) synchronization cost. mmap's eviction is O(num_cores) broadcast cost.

### Failure mode 5 (secondary): NUMA blindness

On multi-socket NUMA machines, memory accesses to a "remote" NUMA node cost 2–4× more than local accesses. A DBMS buffer pool can explicitly allocate each page's backing memory on the NUMA node running the thread that will access it, using `numa_alloc_onnode()` or memory policy hints.

With mmap, page faults allocate physical memory on whichever NUMA node has free pages at fault time, determined by kernel heuristics that have no DBMS query plan context. In the worst case, every page of a hot table lands on the remote NUMA node, tripling all memory latency.

## Where it breaks

**When mmap is fine**: single-process, read-only workloads that fit in RAM (or close to it), where you need a zero-copy, zero-syscall read path and don't care about eviction control. Memory-mapped lookup tables, read-only datasets, and static indexes are all reasonable mmap uses.

**LMDB's successful counterexample**: LMDB (Lightning Memory-Mapped Database) uses mmap exclusively and runs in production at scale. It handles failure modes 1 and 2 by design: its single-writer architecture means writeback ordering is simpler, and its use of `MDB_WRITEMAP` with explicit `msync()` on commit accepts the synchronous flush cost in exchange for simplicity. LMDB's design accepts the constraints; it is not evidence the constraints don't exist.

**The VMCache response**: The TUM VMCache paper (Leis et al., 2022) proposed using `userfaultfd` to intercept page faults in user space, giving the DBMS a hook to handle cold-page loading asynchronously while keeping the simplicity of a virtual-address file window. This "mmap with user-space fault handling" approach works but adds engineering complexity that largely recreates a buffer pool in user space — which is the point.

**The paper's scope**: This is a CIDR position paper, intentionally polemical to generate debate. It does not evaluate every possible mmap configuration or every DBMS design. The benchmarks are targeted at demonstrating the specific failure modes rather than providing a comprehensive apples-to-apples comparison.

## Why it works

The deeper principle is the **End-to-End Argument** (Saltzer, Reed, and Clark, 1984): "correct implementation of a function requires end-to-end application participation — a lower-layer 'optimization' is always a performance hint, never a correctness substitute."

The function being implemented is "correct durable I/O." The DBMS is the endpoint that knows the correctness requirements: WAL ordering constraints, transaction boundaries, query access patterns. The kernel's mmap subsystem is the lower-layer optimization: it cannot know any of these things, and therefore cannot implement the correctness requirement on the DBMS's behalf.

This principle keeps appearing:
- **Ping-pong effect in distributed caches** (TAO's CDN story): a caching layer that doesn't know about application access patterns provides no durability, only apparent performance.
- **Aurora's "log is the database"**: Aurora realized that shipping redo records (not full dirty pages) gives the storage layer enough information to materialize pages correctly, because the storage layer is now told what the application knows — not forced to infer it.
- **io_uring's value**: io_uring's main advantage over AIO is that it gives applications a full-featured async I/O interface without the kernel-callback complexity — keeping I/O control at the endpoint that knows when and how to issue it.

The mmap failure is simply a case of moving resource management into a system that lacks the information to manage it correctly. Any time you delegate control of a resource to a layer below your application, you trade off correctness guarantees and performance visibility for simplicity. The trade-off is worth it sometimes. For database I/O, the paper argues, it is not.

## Going deeper

1. **"Virtual-Memory Assisted Buffer Management" (Leis et al., VLDB 2023)** — the VMCache paper, which proposes `userfaultfd`-based user-space page fault handling as a middle path between mmap simplicity and buffer pool control. Direct follow-on to this paper.

2. **"Efficient IO with io_uring" (this archive, 2026-06-01)** — how io_uring's shared ring buffer gives applications the async, zero-syscall I/O interface that mmap promises but cannot deliver correctly, using the same "replace per-I/O syscall with shared memory" principle.

3. **"Amazon Aurora: Design Considerations for High Throughput Cloud-Native Relational Databases" (this archive, 2026-09-30)** — the extreme case of DBMS-controlled I/O: by shipping only WAL records to storage, Aurora ensures the DBMS retains full control over what the storage layer knows and when it knows it.
