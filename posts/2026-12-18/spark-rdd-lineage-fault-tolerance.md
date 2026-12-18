---
title: "Resilient Distributed Datasets: A Fault-Tolerant Abstraction for In-Memory Cluster Computing"
source: https://www.usenix.org/system/files/conference/nsdi12/nsdi12-final138.pdf
author: Matei Zaharia, Mosharaf Chowdhury, Tathagata Das, Ankur Dave, Justin Ma, Murphy McCauley, Michael J. Franklin, Scott Shenker, Ion Stoica
company: UC Berkeley (AMPLab) / Apache Spark
date_posted: 2012-04 (NSDI '12)
date_digested: 2026-12-18
---

# Resilient Distributed Datasets (Spark RDDs)

> Note: written from knowledge of the paper; the source host was unreachable from the sandbox, so specific benchmark figures are approximate and marked "~".

## What's new to learn
1. **Lineage-based recovery**: instead of replicating data to survive failures, log the *coarse-grained transformation graph* that produced it and recompute lost pieces.
2. **Narrow vs. wide dependencies**: a classification of dataflow edges that determines pipelining, scheduling stages, and how cheap recovery is.
3. **Restricting the abstraction to buy fault tolerance**: RDDs are immutable and only coarse-grained-transformable, which is exactly what makes lineage logging cheap.

## Prerequisites
- MapReduce basics (map, shuffle, reduce) and why it writes to disk (HDFS) between jobs.
- Distributed shared memory (DSM) idea: fine-grained reads/writes to a global address space, usually made fault-tolerant by checkpointing or replication.
- Idea of deterministic functions: same input + same code = same output.

## The core idea
Iterative algorithms (ML, PageRank) and interactive queries reuse the same data repeatedly. MapReduce forces each step to write to replicated disk storage. In-memory systems existed (Pregel, memcached, RAMCloud, DSM) but they offered *fine-grained updates* (write to cell X), so fault tolerance meant replicating data or logging every update across the network, which costs as much as the memory bandwidth you wanted to save.

RDDs make a trade: the dataset is **read-only and partitioned**, and you can only create it through **bulk transformations** (`map`, `filter`, `join`, `groupByKey`...) applied to every record. Because an operation applies the *same function to many records*, you can record it once ("B = A.filter(f)") instead of logging per-record changes. That record is the **lineage**. If a partition is lost, re-run the recorded chain on just the parent partitions that fed it.

Whiteboard version: *an RDD = (partitions, function to compute a partition from parents, parent RDDs, optional partitioner, preferred locations)*. Fault tolerance is "re-run the function".

## Mechanics
**Interface.** Five pieces per RDD: a list of partitions; a list of dependencies on parent RDDs; a `compute(partition, parentIterators)` function; optional partitioner metadata (hash/range); optional preferred locations (e.g., HDFS block hosts).

**Transformations are lazy.** `lines = sc.textFile(...)`, `errors = lines.filter(_.startsWith("ERROR"))` build graph only. **Actions** (`count`, `collect`, `save`) trigger execution. This lets the scheduler see the entire graph before running.

**Dependencies:**
- *Narrow*: each parent partition feeds at most one child partition (`map`, `filter`, `union`, co-partitioned `join`). Executed pipelined in one task on one node; recovering a lost partition recomputes only its single parent chain, and recomputation of multiple lost partitions can run in parallel.
- *Wide*: a child partition depends on many parent partitions (`groupByKey`, non-co-partitioned `join`). Needs a shuffle. A single lost child partition may need *all* parent partitions recomputed.

**Scheduler (DAGScheduler).** Cuts the graph at wide dependencies into **stages**; inside a stage narrow ops are fused into pipelined tasks. Tasks are placed by data locality (delay scheduling). Map-side shuffle outputs are materialised on local disk of the producing node, so a failed reduce task re-fetches without redoing the map stage; if map outputs were lost, only those map tasks are rerun. Stragglers get speculative copies.

**Caching/persistence.** `persist()` keeps partitions in memory (or spill to disk) with LRU eviction at partition granularity; if an uncached partition is needed, lineage recomputes it. Users choose storage level and can hint partitioning (e.g., hash-partition both PageRank `links` and `ranks` so the join is narrow and no shuffle of `links` each iteration).

**Checkpointing.** Optional, for long lineage chains or those with wide dependencies (PageRank's lineage grows each iteration). Because RDDs are immutable, checkpointing can happen in the background with no pause or consistency protocol, unlike DSM.

**Results (approximate).** Iterative logistic regression and k-means ran up to ~20x faster than Hadoop (first iteration similar, later iterations dominated by in-memory reads vs. HDFS deserialisation/disk); PageRank ~2-3x faster, more with controlled partitioning; interactive query over ~1 TB Wikipedia data in a few seconds vs. minutes from disk; after killing a node mid-job, the iteration after failure was only modestly slower (tens of percent) as lost partitions were recomputed in parallel.

## Where it breaks
- **Not for fine-grained updates**: no "update row 17"; a key-value store, web crawler's incremental index, or OLTP workload is a bad fit. Bulk-synchronous only.
- **Long/wide lineage** makes recovery expensive (the entire shuffle upstream); needs manual or periodic checkpoints.
- **Determinism required**: recomputation must produce the same data. Non-deterministic functions, random seeds, or external side effects (e.g., calling a service) break the guarantee (cf. Spark's later issues with non-deterministic shuffles and retried stages).
- **Memory pressure**: working sets larger than RAM degrade towards disk speeds; JVM object overheads and GC were a practical cost (motivating Tungsten, columnar formats, DataFrames).
- **Opaque closures** limit optimisation: the engine can't reorder or push down lambdas, which is why Spark SQL/Catalyst later added a declarative layer.
- **Driver is a single point of failure** for the lineage graph.

## Why it works
It's the **log-vs-state duality** again: store the *program* (small, deterministic) rather than the *data* (big). This is the same trade as database redo logs, event sourcing, and build systems (rebuild artifact from recipe) and functional-programming referential transparency. Coarse granularity amortises the log: one lineage entry covers millions of records, so the log is O(#operations), not O(#writes). Immutability removes the hard parts of recovery: no concurrent mutation, no need to snapshot consistently, recomputation is idempotent. And the narrow/wide distinction is the right notion because it measures the *blast radius* of a failure: how many upstream partitions you must touch to rebuild one. Compare to MapReduce, which reached fault tolerance by materialising every stage to disk; RDDs materialise only when the user (or a shuffle) asks.

## Going deeper
- Zaharia et al., "Spark: Cluster Computing with Working Sets" (HotCloud 2010) and the Spark SQL paper (SIGMOD 2015) for how the abstraction was later made declarative/optimisable.
- Dean & Ghemawat, "MapReduce" (OSDI 2004), the baseline RDDs generalise (already in this archive).
- Naiad / Differential Dataflow and Ray's lineage-based object reconstruction (OSDI 2018) for descendants of the idea.
