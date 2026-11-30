---
title: "Velox: Meta's Unified Execution Engine"
source: https://www.vldb.org/pvldb/vol15/p3372-pedreira.pdf
author: Pedro Pedreira, Orri Erling, Masha Basmanova, et al.
company: Meta
date_posted: 2022-08-29
date_digested: 2026-11-30
---

# Velox: Meta's Unified Execution Engine

## What's new to learn

1. **Encoding-polymorphic expression evaluation** — treating vector encodings (Flat, Dictionary, Constant, Lazy) as first-class algebraic types so that optimization strategies like peeling and memoization fall out of type dispatch rather than being hand-coded per operator.
2. **Execution engine composition via interface standardization** — a formal type system + operator contract collapses N SQL dialects × M function implementations into N+M, the same way TCP/IP collapsed N applications × M transports.
3. **Lazy evaluation at the columnar batch level** — deferring column materialization until a filter or join has already reduced the row set, achieving savings proportional to selectivity without any operator-level changes.

## Prerequisites

- Columnar in-memory execution (MonetDB/X100 / vectorized query processing): why batches of column values rather than tuples beat the Volcano row-at-a-time model.
- Dictionary encoding in columnar stores: a column represented as a small dictionary of distinct values + an integer-index array.
- SQL query execution pipeline: scan → filter → project → join → aggregate, and what a physical operator DAG looks like.
- C++ memory management basics (unique_ptr, memory pools) — Velox is a C++ library.

## The core idea

In 2022, Meta ran an informal internal survey and found **at least 12 different implementations of `substr()`** across their data systems — Presto (JVM), Hive, Spark, their feature store, PyTorch analytics, and others — each with subtly different index bases, null-handling rules, and error behaviors. The inconsistency was not a bug; it was a consequence of architecture: each engine owned its execution layer, so every new engine had to re-implement every function.

Velox answers this with a reusable C++ execution library. The key design decision is the **type system and in-memory Vector representation**: instead of each engine defining its own internal batch format, they all agree on Velox's typed Vectors. Once that contract exists, every operator (hash join, group-by aggregation, sort) and every scalar function (`substr`, `upper`, date arithmetic) is implemented once and shared.

The model is:

```
Query Planner (Presto / Spark / PyTorch)
        │  produces logical PlanNode tree
        ▼
Velox: converts PlanNode → physical Operators
        │  each Operator takes typed Vector inputs
        │  produces typed Vector outputs
        ▼
     Result (Arrow IPC for export, or next operator)
```

The calling engine owns the query plan and optimizer; Velox owns the execution. It is a library, not a service.

## Mechanics

### Type system

Velox defines a richer type system than Apache Arrow's because Arrow was designed for interchange (simplicity matters) while Velox is designed for execution (expressiveness matters):

- Scalar: `BOOLEAN`, `TINYINT`, `SMALLINT`, `INTEGER`, `BIGINT`, `REAL`, `DOUBLE`, `VARCHAR`, `VARBINARY`, `TIMESTAMP`, `DATE`, `INTERVAL`
- Complex: `ARRAY(T)`, `MAP(K, V)`, `ROW(name:T, ...)` (struct)
- Special: `OPAQUE` (user-defined binary blobs), `FUNCTION(T1,...→R)` (first-class lambdas for HOFs like `filter`, `map`, `reduce`)

Types carry null-handling semantics, comparison rules, and casting contracts — not just shape. This matters: `upper(null)` must return null; `coalesce(null, 'x')` must return `'x'`. The type system makes these contracts explicit.

### Vector encodings

Every column in a batch is a **Vector**, an algebraic type with six constructors:

| Encoding | Representation | Best for |
|---|---|---|
| `FlatVector<T>` | null bitmap (bit 1 = not-null) + contiguous typed data buffer | general case; SIMD-friendly |
| `ConstantVector<T>` | a single value (or null) for all rows in the batch | literals, constant-folded subexpressions |
| `DictionaryVector<T>` | indices buffer (int32 array) + inner `Vector<T>` (the dict) | low-cardinality string/enum columns |
| `LazyVector<T>` | a `VectorLoader` callback that fills a FlatVector on first access | columns that may never be accessed |
| `BiasVector<INTEGER>` | int32 data stored as int8/int16 relative to a bias constant | small integers (timestamps, IDs) |
| `SequenceVector<ARRAY>` | start-offset + run-length encoding | repeated nested arrays |

The key design choice: **these are not optimization hints; they are types that the expression evaluator dispatches on**.

### Expression evaluation: peeling and memoization

Consider `upper(city)` where `city` is a `DictionaryVector` with 50 unique values across 1,000,000 rows.

**Naive approach:** decode every row, call `upper()` 1,000,000 times.

**Velox peeling:**
1. Detect that `city` is a `DictionaryVector`.
2. "Peel" off the wrapper: extract the inner `FlatVector` of 50 unique strings.
3. Evaluate `upper()` on 50 strings → 50-string result vector.
4. Re-wrap: construct a `DictionaryVector` by reusing the original 1,000,000 indices, pointing into the 50 uppercased results.

Cost: 50 `upper()` calls instead of 1,000,000. The 20,000× speedup is automatic — no changes to the `upper()` implementation, no planner hint.

Peeling generalizes: any node in the expression tree that depends on a single dictionary-encoded column is evaluated once per unique value. For multi-column expressions, Velox peels the outermost dictionary that covers all inputs.

**Dictionary memoization:** When the same dictionary object (same pointer, same epoch) reappears across batches, Velox caches the result keyed on dictionary identity. `upper(city)` on a reused dictionary returns the cached result in O(1).

**ConstantVector fast path:** If any input is `ConstantVector(null)` and the function propagates nulls (true for most functions), the result is `ConstantVector(null)` immediately — no data movement.

**LazyVector deferral:** `LazyVector` columns are not loaded until an expression actually touches them. A `FilterProject` operator that filters 99% of rows loads the lazy column only for the surviving 1%, fetching 100× fewer rows from storage.

**Common subexpression elimination (CSE):** The expression tree is DAG-deduplicated: if `substr(url, 1, 10)` appears twice, it is evaluated once and the result vector is shared.

**Lazy evaluation for conditionals:** `IF(cond, then_expr, else_expr)` only evaluates `then_expr` for rows where `cond` is true and `else_expr` for rows where it is false — no wasted computation on the false branch.

### Operator model

Velox uses a **push-based pipeline model** with pipeline breaks at blocking operators (sort, hash join build side, exchange):

- **Driver**: a single-threaded executor that iterates a linear pipeline of operators.
- **Pipeline**: a chain of Operators that pass Vector batches through without buffering.
- **Task**: owns all Drivers and Pipelines for a query fragment; manages memory.

Key operators: `TableScan`, `FilterProject`, `HashJoin` (probe/build), `HashAggregation`, `MergeJoin`, `OrderBy`, `TopN`, `Limit`, `Exchange` (for distributed execution).

Operators are written once against the `Operator` interface (virtual methods `addInput`, `getOutput`, `isBlocked`). They see only typed Vectors; they never decode or re-encode.

### Resource management

Velox uses a **memory pool hierarchy**: each Task has a root pool; each Operator gets a sub-pool. Pools track allocations for memory accounting. When a query exceeds its memory budget, Velox spills the largest hash aggregation or hash join build table to disk and continues.

This matters for multi-tenant production use: a runaway analytics query can be spilled rather than OOM-killed.

## Where it breaks

**Not Arrow internally:** Velox's internal `Vector` representation diverges from Arrow in several ways (richer encodings, different null-bit convention, Lazy/Bias types that Arrow doesn't have). Engines that use Velox must convert to/from Arrow at system boundaries. The conversion is cheap for flat columns but non-trivial for deeply nested ROW/ARRAY types.

**No query planner:** Velox is execution-only. Each calling engine (Presto, Spark) keeps its own query optimizer, logical planner, statistics, and cost model. Semantic divergences between engines still exist at the planning layer; Velox only unifies the physical execution.

**C++ ABI coupling:** Velox is a native C++ library. Integrating it into a JVM-based engine (Presto's coordinator, Spark's driver) requires JNI or an in-process C++ executor (Prestissimo runs a C++ Presto worker). ABI stability across compiler versions and distros requires care.

**Operator-level complexity:** Push-based execution with spilling, lazy columns, and cancellation interacts in subtle ways. A `LazyVector` column that gets spilled mid-load, or a `DictionaryVector` that spans a pipeline break, requires explicit lifecycle management.

**Peeling only applies to expressions, not arbitrary C++:** If a UDF is written as a raw C++ function `std::string upper(std::string)`, it won't benefit from dictionary peeling unless it implements the `VectorFunction` interface.

## Why it works

The deeper principle is **"encoding polymorphism as structural optimization."**

Classical vectorized engines (MonetDB/X100) achieved their speedup by moving from one-row-at-a-time (Volcano) to one-batch-at-a-time — keeping data cache-resident and enabling SIMD. Velox adds a second axis: **the encoding of the batch itself is a first-class type**, so the evaluator can case-analyze on structure rather than just value.

This is the execution-engine analog of **algebraic data types in functional programming**:

```
-- Haskell: pattern match on structure
eval (ConstantVector v) rows = replicate (length rows) v
eval (DictionaryVector idx dict) rows = map (dict !!) (applyIndices idx rows)
eval (FlatVector buf) rows = map (buf !!) rows
```

When compression is a type (not a flag or hint), optimizations become a property of **type dispatch** rather than hard-coded special cases. The operator author never writes `if (input.isDictionary()) {...}` — the evaluator's dispatch handles it.

This is the same principle behind:
- **SQL late materialization**: don't fetch heap rows until after the index scan filter reduces the row count. Velox's `LazyVector` is this principle applied to individual column loads within a batch.
- **Haskell's lazy evaluation**: `LazyVector` is a thunk — a deferred computation that fires on first force. The savings proportional to selectivity mirror the savings of non-strict evaluation on infinite lists.
- **Java HotSpot inline caches**: specialize a call site to the observed receiver type, then execute the specialized version. Velox's dictionary peeling specializes an expression to the observed encoding type.
- **FlashAttention's tiling** (covered): defer SRAM ↔ HBM traffic as long as possible to avoid materializing the N×N attention matrix. Velox defers column decoding as long as possible to avoid materializing decoded flat arrays.

The N×M → N+M insight (N engines × M functions → N+M implementations) is powerful but secondary. The deeper reason it works is that the shared interface is **structurally typed**: it encodes not just the type of the data (`VARCHAR`) but the type of its encoding (`DictionaryVector<VARCHAR>`). Optimization strategies are then properties of the type, not of the system.

## Going deeper

1. **Velox documentation** — `https://facebookincubator.github.io/velox/develop/vectors.html` and `expression-evaluation.html` give the full API contract and encoding lifecycle rules.
2. **"Composable Data Management: An Execution Overview"** (Pedreira et al., PVLDB 2024, `https://www.vldb.org/pvldb/vol17/p4249-pedreira.pdf`) — a 2024 follow-on that extends the composable execution story to the full data management stack (planning, connectors, metadata), showing how Arrow Flight and the Arrow Columnar IPC format wrap Velox at the interchange boundary.
3. **MonetDB/X100: Hyper-Pipelining Query Execution** (Boncz et al., CIDR 2005) — the foundation Velox builds on. Covered in this archive at `posts/2026-05-27/monetdb-x100-vectorized-query-execution.md`: start there for the why of columnar batches, then return here for the what of encoding polymorphism on top.
