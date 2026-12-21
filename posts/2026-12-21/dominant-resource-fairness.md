---
title: "Dominant Resource Fairness: Fair Allocation of Multiple Resource Types"
source: https://www.usenix.org/legacy/event/nsdi11/tech/full_papers/Ghodsi.pdf
author: Ali Ghodsi, Matei Zaharia, Benjamin Hindman, Andy Konwinski, Scott Shenker, Ion Stoica
company: UC Berkeley (used in Apache Mesos, YARN, Kubernetes-adjacent schedulers)
date_posted: 2011-03
date_digested: 2026-12-21
---

# Dominant Resource Fairness: Fair Allocation of Multiple Resource Types

## What's new to learn
1. **Dominant share**: for each user, the largest fraction they hold of any single cluster resource (CPU, RAM, GPU...). One scalar that summarizes a multi-dimensional allocation.
2. **DRF**: repeatedly give the next task slot to the user with the *smallest dominant share* — i.e. max-min fairness applied to dominant shares.
3. **Fairness as axioms**: instead of "this seems fair", define properties (sharing incentive, strategy-proofness, envy-freeness, Pareto efficiency) and show which policies satisfy them. Simple alternatives provably fail some.

## Prerequisites
- Max-min fairness for a single resource (water-filling: raise everyone equally; capped users free up leftover for the rest).
- Cluster schedulers hand out discrete "tasks", each with a fixed per-task demand vector, e.g. ⟨1 CPU, 4 GB⟩.
- Basic game-theory vocabulary: a user may *lie* about demands if lying pays.

## The core idea
Single-resource fairness is easy: split equally. With several resources it's not obvious, because users need them in different *ratios*. Job A is memory-heavy (⟨1 CPU, 4 GB⟩/task), job B is CPU-heavy (⟨3 CPU, 1 GB⟩/task). What does "equal" mean?

Two naive answers:
- **Asset fairness**: equalize the *sum* of resource shares. Breaks sharing incentive: a user can be worse off than with a static 1/n partition of the cluster, so they'd rather leave the pool.
- **CEEI (competitive equilibrium from equal incomes)**: market-based; efficient but manipulable — users gain by lying about demands.

DRF's trick: each user's *bottleneck* resource is what actually limits them, so equalize *that*. Define for user i: dominant share s_i = max_r (usage_{i,r} / capacity_r). Run max-min fairness on s_i.

Worked example (from the paper): cluster = 9 CPU, 18 GB. A: ⟨1, 4⟩, B: ⟨3, 1⟩.
- A's dominant resource is memory (4/18 per task = 22%); B's is CPU (3/9 = 33%).
- DRF equalizes: A runs 3 tasks → 3 CPU, 12 GB → dominant share 12/18 = 2/3. B runs 2 tasks → 6 CPU, 2 GB → dominant share 6/9 = 2/3. Both have 2/3 of their bottleneck resource; the cluster is nearly full on both dimensions (9/9 CPU, 14/18 GB).

## Mechanics
Progressive filling, one task at a time:
```
shares s_i = 0 for all users; consumed = 0
while some user can still launch a task:
    pick user i with minimal dominant share s_i  (that can still fit its next task)
    D_i = demand vector of i's next task
    if consumed + D_i <= capacity:
        consumed += D_i
        usage_i  += D_i
        s_i = max_r usage_{i,r} / capacity_r
    else: stop (or mark i blocked)
```
- Implementation: a min-heap keyed on dominant share; O(log n) per allocation decision.
- Weighted version: divide s_i by weight w_i (e.g. priority queues in Mesos/YARN).
- Mesos uses it for resource *offers*; YARN's Fair/Capacity schedulers expose a "DominantResourceCalculator".
- Users with caps (finite demand) drop out and their leftover is redistributed, exactly as in water-filling.

Properties proven in the paper:
- **Sharing incentive**: each user gets at least as many tasks as under a static 1/n partition.
- **Strategy-proofness**: inflating or misreporting per-task demand cannot increase your task count (extra resources claimed are wasted on you, not given for free).
- **Envy-freeness**: nobody prefers another user's allocation.
- **Pareto efficiency**: can't improve one user without hurting another (with the discrete-task caveat).
- Not satisfied (by design): *resource monotonicity* (adding resources can reduce someone's allocation) and *bottleneck fairness* is only partially achieved.

## Where it breaks
- Assumes **fixed, known per-task demand vectors** and a Leontief utility (a task needs resources in strict proportion; extra CPU alone is useless). Elastic workloads, bursty usage, or unknown requests don't fit.
- Treats resources as **fungible and divisible**; real clusters have bin-packing, fragmentation across machines, and placement constraints (data locality, anti-affinity). The paper's guarantee is for the pooled cluster; per-machine fragmentation can strand capacity.
- Equalizing dominant shares says nothing about *latency*, preemption cost, or gang scheduling (all-or-nothing GPU jobs).
- Choosing "fair" is a policy; DRF optimizes none of throughput/utilization directly. Pareto efficiency isn't the same as maximal utilization.
- Heterogeneous resources like GPUs make "dominant" resource often a single scarce one, so DRF degenerates toward single-resource max-min.

## Why it works
It's a reduction: a multi-dimensional problem collapses to a one-dimensional one (dominant share) where the already-understood max-min machinery applies. Because every task's demand is *proportional*, the dominant resource is stable per user, so a user's dominant share is linear in their number of tasks — which makes the equalization well-behaved, and makes lying useless (claiming a larger vector only raises your own dominant share per task).

The deeper lesson is the **axiomatic method**: pick the properties you need (don't-leave, don't-lie, don't-envy, don't-waste), then derive the mechanism. This is the same move as mechanism design (strategy-proofness as incentive compatibility) and social choice theory (Arrow-style impossibility results: you can't have everything, e.g. resource monotonicity is dropped). "Fair scheduling" turns out to be an instance of "choose a mechanism satisfying chosen axioms".

## Going deeper
- Ghodsi et al., NSDI 2011 (the source above), plus Parkes, Procaccia, Shah "Beyond Dominant Resource Fairness" for extensions to non-Leontief utilities.
- Mesos paper (Hindman et al., NSDI 2011) and the YARN `DominantResourceCalculator` source for DRF in production.
- Bhattacharya et al., "Hierarchical Scheduling for Diverse Datacenter Workloads" (SoCC 2013) — DRF over queue hierarchies; and Gandiva/Themis for GPU-cluster fairness beyond DRF.
