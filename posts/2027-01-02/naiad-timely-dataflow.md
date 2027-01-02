---
title: "Naiad: A Timely Dataflow System"
source: https://www.microsoft.com/en-us/research/wp-content/uploads/2013/11/naiad_sosp2013.pdf
author: Derek G. Murray, Frank McSherry, Rebecca Isaacs, Michael Isard, Paul Barham, Martín Abadi
company: Microsoft Research Silicon Valley
date_posted: 2013-11 (SOSP'13)
date_digested: 2027-01-02
---

# Naiad: A Timely Dataflow System

## What's new to learn
1. **Structured logical timestamps** — a timestamp `(epoch, [loop counter 1..k])` that mirrors the *nesting of loops in the graph*, so one clock serves streaming and iteration.
2. **Pointstamps + "could-result-in"** — (timestamp, location) pairs plus a graph-derived partial order that tells a vertex when *no more messages at time t can ever arrive*. That is the whole coordination mechanism.
3. **Opt-in coordination** — a vertex can emit immediately in `OnRecv` (no coordination, low latency) or wait for `OnNotify` (consistent, final answers). The same graph mixes both.

## Prerequisites
- Dataflow graphs: vertices (operators), edges, data-parallel partitioning by key.
- Watermarks/punctuations in stream processing: "no more events earlier than T will arrive."
- Bulk-synchronous iteration (Pregel, MapReduce loops) and why per-iteration barriers cost latency.
- Partial orders and simple graph reachability / shortest-path propagation.

## The core idea
Batch systems iterate well but are slow; stream processors are fast but can't loop; trigger/async systems loop but give no consistent answers. Naiad's claim: all three differ only in *when an operator is allowed to know that a slice of the computation is finished*. So give every message a logical time, and build one primitive: "tell me when everything at time ≤ t has been delivered to me."

The time has structure. Input data carries an integer **epoch**. Every loop context the message is inside adds a **loop counter**. Three system vertices maintain that:
- **Ingress** (entering a loop): append counter 0.
- **Egress** (leaving): drop the last counter.
- **Feedback** (the back edge): increment the last counter.

Rules on graph shape: every cycle lies inside a loop context and passes through a feedback vertex. Times compare lexicographically/componentwise; callbacks may only send at times `t' ≥ t` (no sending into the past). Because time can only move forward along edges, the graph itself bounds what times future messages can have. That bound is what makes completion computable.

Whiteboard version: "Epoch 5, iteration 3 of the inner loop" = `(5,[3])`. A vertex holding a notification request for `(5,[3])` is told to fire only once nothing upstream — including anything that could loop back around — can still produce a message at a time ≤ `(5,[3])`.

## Mechanics
**Vertex API.** `OnRecv(edge, msg, t)`, `OnNotify(t)`, and system calls `SendBy(edge, msg, t)` and `NotifyAt(t)`. Example (distinct-count): `OnRecv` forwards a record the first time it sees it (distinct output, immediate, no coordination) and bumps a count; the count output is sent in `OnNotify(t)`, because counts are only right once all of time `t` has arrived.

**Pointstamps.** Every outstanding event (an undelivered message on edge `e`, or a pending notification at vertex `v`) has pointstamp `(t, location)`. The scheduler keeps, per active pointstamp:
- **occurrence count (OC)**: `SendBy` and `NotifyAt` +1; the matching `OnRecv`/`OnNotify` completing −1.
- **precursor count (PC)**: number of other active pointstamps that *could-result-in* it.

**Could-result-in.** `(t1,l1)` could-result-in `(t2,l2)` iff some path from `l1` to `l2` maps `t1` (applying ingress/egress/feedback adjustments along it) to something `≤ t2`. Per location pair, Naiad precomputes the minimal path summary `Ψ[l1,l2]` (a function on timestamps; the loop structure guarantees a minimum exists), so the test is `Ψ[l1,l2](t1) ≤ t2`.

**Frontier.** Active pointstamps with PC = 0 are the frontier; any notification in it is safe to deliver. Inputs seed pointstamps at the current epoch; finishing epoch `e` adds `e+1`, removes `e`, unblocking downstream notifications for `e`.

**Distribution.**
- The logical graph (stages) expands to a physical graph (many vertices/stage, keyed by a partitioning function). Progress tracking runs on *projected* pointstamps at the logical-graph level, so state scales with the program, not the cluster (at the cost of some lost precision).
- Each worker keeps a local view of occurrence counts and broadcasts `(pointstamp, ±δ)` updates, FIFO per sender. Safety: a local frontier never runs ahead of the global one. Positive updates are sent before negative ones.
- Optimizations: accumulate/net out updates locally (and optionally at a cluster-level accumulator) as long as doing so can't hide an earlier frontier; optimistic UDP broadcast with sequence numbers; eventcount-based wakeups. Result: progress traffic down 1–2 orders of magnitude (Fig. 6c).
- Workers share nothing but queues; `SendBy` to a local vertex just calls `OnRecv` directly (bounded re-entrancy optional).

**Fault tolerance.** `Checkpoint`/`Restore` per stateful vertex; periodic pause-flush-checkpoint; on failure all processes roll back to the last durable checkpoint. Favors common-case speed over availability.

**Micro-stragglers** (the practical heart of the low-latency story): Nagle/delayed ACK (200 ms stall) disabled / reduced to 10 ms; min retransmit timeout 300→20 ms for incast; 1 ms timer granularity so spinlock back-off doesn't sleep 15 ms; GC avoided via buffer pools and value types.

**Numbers.** Global barrier: median 753 µs on 64 machines (512 workers). Strong scaling on 64 machines: WordCount 46×, WCC 38×. Graph algorithms on ClueWeb Category A: PageRank 4,656 s vs 68,791 (DryadLINQ) and 156,982 (PDW). WCC 268 s vs 26,210 (SHS). Streaming k-exposure: 483K tweets/s with ~40 ms median latency, vs Kineograph's 185K/s at ~90 s delay. Interactive queries over a live incremental graph answer in 4–100 ms using slightly stale data.

## Where it breaks
- Progress tracking is a broadcast protocol; the authors note it may limit scalability beyond 64 machines and expect a deeper accumulation tree would be needed.
- Global-barrier tail latency grows with cluster size (p95 is hit by micro-stragglers); speculative duplicate execution isn't an option because vertices hold mutable state.
- Working set must fit in aggregate RAM.
- Fault tolerance is coarse: global rollback, so availability during failure is weak. Fine-grained per-key logging (MillWheel style) gives faster recovery but higher per-message latency.
- Projected (logical-graph) pointstamps lose precision and can delay notifications a finer-grained analysis would allow.
- "Fresh" queries queue behind updates (500–900 ms "shark fin"); low latency required accepting stale-but-consistent reads.
- Low-level API is hard to use; you depend on libraries (LINQ, Pregel, GAS) for ergonomics.

## Why it works
- **Completeness as a reachability problem.** "Can any message at time ≤ t still arrive at v?" is answered by asking whether any active event's timestamp, pushed forward along graph paths, can land ≤ t. That is the same logic as a watermark, generalized from a line to a graph with cycles. Streaming watermarks are the special case with no loops.
- **Monotone time + acyclic-in-time.** Cycles exist in space but not in time: the feedback vertex increments a counter, so every trip around a loop strictly advances the timestamp. This is the same trick as Lamport clocks or well-founded recursion — termination/progress arguments come from a measure that only grows.
- **Separating mechanism from policy.** The platform only provides "when is t done?"; batching, incrementality, Pregel, Datalog-style async are libraries that choose whether to wait. This is the end-to-end argument applied to coordination: pay for it only where correctness needs it.
- **Reference counting on events.** Occurrence counts are distributed reference counting of in-flight work; the frontier is the set of minimal live items. Many later systems (Timely Dataflow in Rust, Differential Dataflow, Materialize, Flink's watermarks, Google's Dataflow model) are direct descendants.
- The performance results come as much from systems hygiene (TCP timers, GC, lock back-off) as from the model: for 1 ms phases, rare tail events dominate.

## Going deeper
- McSherry et al., *Differential Dataflow* (CIDR 2013) and the Timely Dataflow Rust crate docs / Frank McSherry's blog — how incremental computation is layered on timely time (partially ordered timestamps).
- Akidau et al., *The Dataflow Model* (VLDB 2015) and MillWheel (VLDB 2013) — watermarks and the streaming side of the same completeness question.
- Abadi et al., *Timely dataflow: a model* (FORTE 2015) — the formal specification and safety proof of the progress protocol.
