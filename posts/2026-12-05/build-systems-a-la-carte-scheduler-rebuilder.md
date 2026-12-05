---
title: "Build Systems à la Carte"
source: https://www.microsoft.com/en-us/research/publication/build-systems-la-carte/
author: Andrey Mokhov, Neil Mitchell, Simon Peyton Jones
company: Microsoft Research / Newcastle University / Digital Asset
date_posted: 2018-09-27
date_digested: 2026-12-05
---

# Build Systems à la Carte

## What's new to learn

1. **Scheduler × Rebuilder decomposition**: every build system is fully specified by two independent choices — how it orders task visits (scheduler) and how it decides whether to re-run a task (rebuilder). These dimensions are orthogonal and together classify Make, Shake, Bazel, Excel, Buck2, and Nix.

2. **Applicative vs. Monadic tasks**: if a task's dependencies can be listed before it runs, it is Applicative (statically analyzable); if deps depend on runtime values, it is Monadic. This distinction — not performance or language choice — determines which schedulers are even applicable.

3. **Rebuilding strategies as a memory hierarchy**: dirty bit / verifying traces / constructive traces are ordered by how much history the system retains; each step buys fewer unnecessary rebuilds by paying more storage and cache management overhead.

## Prerequisites

- Some experience with Make, Bazel, or npm (you've run them; you don't need to understand their internals)
- A hand-wavy intuition for `map` vs `flatMap` (or `fmap` vs `>>=`): "applicative = static shape, monad = dynamic shape" — no Haskell required
- What a DAG is and why topological sort yields an execution order

## The core idea

Build systems all do the same thing: given a set of tasks where some depend on others, run only the tasks whose inputs have changed since the last build.

Mokhov, Mitchell, and Peyton Jones show that **every build system is a product of exactly two independent choices**:

1. **Rebuilder**: does this specific task need to run again?
2. **Scheduler**: in what order do we visit tasks?

These two dimensions are orthogonal — you can combine any rebuilder with any scheduler to get a valid build system. Make, Shake, Bazel, Excel, Buck2, and Nix each occupy a specific cell in the resulting grid. This decomposition makes it possible to:

- understand *why* two systems behave differently (they differ on one axis, not both);
- prototype new systems by mixing components that have never been combined;
- prove correctness properties for each component independently.

The key insight that makes the whole paper click: the scheduler choice is **constrained** by whether tasks have static or dynamic dependencies — but the rebuilder choice is independent of both. Dynamic dependencies (Monadic tasks) require a scheduler that can discover new dependencies at runtime; static dependencies (Applicative tasks) allow pre-computing the full order upfront.

## Mechanics

**Three rebuilder types** (ordered by how much history they store):

| Rebuilder | State stored | Rule |
|-----------|-------------|------|
| **Dirty bit** | Last-modified time per file | Rebuild if mtime > last build time |
| **Verifying traces** | Hash of each input → hash of output | Rebuild if any input hash changed |
| **Constructive traces** | (key, input hashes) → output artifact | Rebuild only if no cached result for this exact input set exists |

Dirty bits are cheapest but trigger false rebuilds: if `foo.c` changes from version A to B and back to A, Make rebuilds `foo.o` both times even though the second time is a no-op. Verifying traces (Shake) catch this by storing content hashes instead of times. Constructive traces (Bazel's remote cache) go further: if `gcc foo.c` with this exact version of `foo.c` already produced a known output anywhere in the cache, download that artifact rather than running the compiler at all.

**Three scheduler types:**

- **Topological** (Make, Ninja): pre-compute the full dependency graph, topologically sort it, execute in order. Fast and simple. Works *only* for Applicative tasks (static deps); breaks if any task's dep list is dynamic.
- **Restarting** (Excel, old Shake): start building task K. If K calls `fetch("A")` and A is dirty, abort K, build A, restart K from scratch. Handles dynamic deps at the cost of potentially restarting the same task many times.
- **Suspending** (new Shake, Buck2): start building K. If K needs dirty dep A, *suspend* K, build A to completion, then resume K exactly where it left off. Zero wasted work, but requires coroutine / continuation infrastructure.

**The Applicative / Monadic split explained concretely:**

```
-- APPLICATIVE: deps can be listed before the task runs
compile = zip (fetch "foo.c") (fetch "foo.h")
-- A tool can walk this expression and extract ["foo.c", "foo.h"]
-- without evaluating it. The structure is static.

-- MONADIC: deps depend on the runtime value of an earlier result
buildTarget =
  cfg = fetch "config.json"          -- read config first
  if cfg.release:
    return fetch "release.o"          -- dep is config-dependent!
  else:
    return fetch "debug.o"
-- You cannot know whether the dep is "release.o" or "debug.o"
-- without actually reading config.json.
```

The first form uses only `map` and `zip` (applicative structure); a static analyzer can enumerate all deps by walking the expression tree. The second form uses `flatMap`/`bind` (monadic structure); the dep list is a function of a runtime value, so it is unknowable before execution. This is not a Haskell quirk — it is a fundamental information-theoretic limit.

**The full classification table:**

| System | Scheduler | Rebuilder | Task type |
|--------|-----------|-----------|-----------|
| Make | Topological | Dirty bit | Applicative |
| Excel | Restarting | Dirty bit | Monadic (via INDIRECT) |
| Shake | Suspending | Verifying traces | Monadic |
| Bazel | Restarting | Constructive traces | Applicative |
| Buck2 | Suspending | Constructive traces | Monadic |
| Nix | Restarting | Deep constructive traces | Applicative |

## Where it breaks

**Constructive traces require deterministic (hermetic) builds.** If the same source compiles to different bytes on two machines (because gcc embeds the full path of the source file in DWARF debug info, or because a timestamp leaks into the binary), the cache produces incorrect results silently. Bazel's hermeticity requirements are so strict that many real-world projects spend significant effort on sandbox configuration just to satisfy them.

**Suspending schedulers have real implementation overhead.** Shake implements suspending via Haskell's lightweight threads; Buck2 uses async/await. This is not a theoretical complaint — the coroutine machinery adds engineering complexity and debugging difficulty.

**Static applicative dependencies break down in practice.** Make with auto-generated `.d` files (compiler-emitted header deps) is effectively Monadic: the first build runs the compiler to find out what it needs, then re-runs it. This is why Make's topological scheduler needs a "dry run" pass and why Makefiles with `include` are fragile.

**The taxonomy is two-dimensional, not a total order.** A "better" build system is not simply one with a more capable rebuilder or scheduler — it is one whose two choices match the application. Using constructive traces for a local developer build adds roundtrip overhead to a remote cache that is never populated; using dirty bits in a large distributed CI system means constant unnecessary rebuilds.

## Why it works

The deeper principle: **the applicative/monad boundary IS the static/dynamic analysis boundary.**

Applicative structure can be analyzed without running code — you traverse the expression tree and collect all keys before any computation starts. Monadic structure requires executing code to determine what comes next (`bind` takes the *output* of one step as the *input* to the next step's choice of what to do).

This is a direct consequence of Rice's theorem: any non-trivial property of a program's input/output behavior is undecidable. A build system trying to predict "what will this monadic task fetch?" is asking what the task will *compute* given arbitrary inputs — undecidable in general. The restarting and suspending schedulers are not clever workarounds; they are the only correct responses to undecidability: discover dependencies lazily at runtime, then track them.

The same boundary recurs across CS:

- **SQL query optimizers** can reorder and push down relational operators (applicative algebra) but cannot optimize procedural UDFs (monadic). This is why SQL's optimizer is so powerful for joins but falls off a cliff the moment you call a stored procedure.
- **Parser generators**: applicative (regular/context-free) grammars are statically analyzable, monadic parser combinators (parsec-style `>>=`) require running code to know what token is expected next — which is why they cannot left-factor or report clean error messages without extra annotations.
- **Reactive programming**: MobX tracks which reactive values a computed property accessed during its last run (verifying traces); React's dependency arrays in `useEffect` require the programmer to statically declare deps (applicative) because the framework cannot introspect JavaScript closures.
- **Rust-analyzer's Salsa framework**: uses verifying traces over a query graph. Every analysis query is Applicative (deps are declared), which is what allows Salsa to invalidate and recompute precisely on each keystroke without rerunning the entire type checker.

The rebuilder hierarchy (dirty bit → verifying traces → constructive traces) is a pure space/accuracy trade-off: each step remembers more history to avoid unnecessary rebuilds, at the cost of more storage and more complex cache management. This is structurally identical to W-TinyLFU's ghost list admission policy (covered in this archive), SIEVE's lazy promotion, and ARC's ghost eviction — all are "pay storage for precision in deciding what to recompute or retain."

## Going deeper

1. **[Salsa: on-demand incrementalized computation](https://github.com/salsa-rs/salsa)** — Rust-analyzer's incremental engine; a production Rust implementation of the verifying-traces rebuilder applied to compiler queries. Its design guide explains how "query revision numbers" implement verifying traces without storing full content hashes.

2. **[Build Systems à la Carte: Theory and Practice (JFP 2020)](https://www.cambridge.org/core/journals/journal-of-functional-programming/article/build-systems-a-la-carte-theory-and-practice/097CE52C750E69BD16B78C318754C7A4)** — the extended journal version; adds deep constructive traces, a full proof of correctness, and a section on turning the theory into Hadrian, the new GHC build system.

3. **[Jane Street's Incremental library](https://github.com/janestreet/incremental)** — a production Applicative incremental computation library used in trading systems, with sub-millisecond change propagation. Demonstrates concretely how the static-dependency constraint (no monadic structure allowed) enables a cut-only invalidation propagation that never re-evaluates nodes upstream of an unchanged input.
