---
title: "Monkey: Optimal Navigable Key-Value Store"
source: https://cs-people.bu.edu/mathan/publications/sigmod17-dayan.pdf
author: Niv Dayan, Manos Athanassoulis, Stratos Idreos
company: Harvard DASlab (academic; SIGMOD 2017, extended in ACM TODS 2018)
date_posted: 2017
date_digested: 2026-12-30
---

# Monkey: Optimal Navigable Key-Value Store

> Note: the sandbox blocked fetching the paper's host, so this is written from the paper's well-known results plus search summaries. The derivation below is my own, and I checked it. Exact constants and the paper's benchmark numbers are deliberately left out. Verify them against the paper before quoting.

## What's new to learn
1. **Non-uniform Bloom filter allocation.** Spend filter memory where it buys the most false-positive reduction per bit, not evenly per key. In an LSM-tree the optimum gives each level a false-positive rate (FPR) proportional to that level's size.
2. **Navigable design space.** Write the lookup cost R, update cost W and memory use as closed-form functions of the knobs (size ratio T, merge policy, memory split). You then pick the knobs by optimization instead of folklore.
3. **Bits-per-key is the wrong unit.** The thing to budget is the *sum of FPRs*, because that sum is the expected number of wasted disk I/Os.

## Prerequisites
- **LSM-tree.** Writes go to an in-memory buffer. The buffer is flushed to disk as immutable sorted runs. Runs are merged into progressively larger levels. Level i is about T times larger than level i-1, so there are L ≈ log_T(N/buffer) levels.
- **Leveling vs tiering.** Leveling keeps 1 run per level and merges often (good reads, costly writes). Tiering keeps up to T runs per level (cheap writes, more runs to check).
- **Bloom filter.** For a run of n entries and m bits, FPR ≈ e^(−(m/n)·ln²2). Each extra bit/entry cuts the FPR by a constant factor (~0.62×).
- **Zero-result lookup.** A lookup for a key that doesn't exist. It is the worst case, since every run must be ruled out. Each false positive costs one wasted disk I/O.

## The core idea
Real systems (LevelDB, RocksDB, Cassandra, HBase) give every run's filter the same bits-per-entry, e.g. 10. That means the same FPR at every level, so a zero-result lookup costs about L × FPR I/Os. Adding data adds levels, and lookups get slower even though nothing changed per-run.

Monkey's insight: the lookup cost is the **sum of FPRs across runs**, but the memory cost of a filter is proportional to *entries × log(1/FPR)*. The last level holds ~(T−1)/T of all the data. Giving it a tight FPR costs a huge amount of memory. Giving a tiny level a tight FPR costs almost nothing. So the budget should be reallocated: take bits from the big levels and give them to the small ones. The small levels get exponentially lower FPRs, and the biggest level may get an FPR near 1, or no filter at all.

The result is that zero-result lookup cost is **independent of the number of levels (and so of data size)** and depends only on bits/entry. Under uniform allocation it is O(L · e^(−M/N)). Under Monkey it is O(e^(−M/N)) for leveling (times T for tiering, which has T runs per level).

## Mechanics
**Setup.** Level i holds n_i entries, with n_i = n_{i-1}·T. Give it FPR p_i. Memory is M = Σ n_i · ln(1/p_i) / ln²2 bits.

**Objective.** Minimize R = Σ p_i (leveling, one run per level) subject to the fixed M.

**Solve (Lagrange multipliers).** Minimize Σ p_i + λ(Σ n_i ln(1/p_i) − const). Setting the derivative to zero gives 1 − λ n_i / p_i = 0, so **p_i ∝ n_i**. Each level's FPR is proportional to its entry count:

p_i = p_L / T^(L−i)

Level L (the biggest) has the largest FPR. Each smaller level has an FPR T× lower.

**Intuition for the exchange rate.** Halving p_i costs n_i extra bits-ish for level i, and saves p_i/2 expected I/Os. The optimum equalizes the marginal "I/Os saved per bit" across levels. That is p_i/n_i constant, which gives p_i ∝ n_i.

**Boundary.** p_i can't exceed 1. When memory is scarce, the biggest levels hit p = 1 (no filter) and the remaining memory is distributed proportionally across the levels that do have filters. As memory grows, filters appear from the smallest level up to the largest.

**Worked intuition.** T=10, L=5, with p_5=0.1. Then p = 0.1, 0.01, 0.001, 0.0001, 0.00001 going from the biggest level down. The sum is ~0.111, about 1.1× the largest level's FPR. Under uniform allocation with the same memory, you'd pay 5× one level's FPR.

**Navigable part.** With R, W, point-read cost for existing keys, range cost and space as closed-form functions of (T, policy, buffer memory, filter memory), the system picks the combination that maximizes throughput for a given workload mix (e.g. lookup:update ratio). It can also decide how to split a fixed RAM budget between the write buffer and the filters. Because Monkey changed the R formula, the optimal T and policy shift compared with uniform filters.

**Implementation.** The paper built it on RocksDB. Per-run filter sizing is computed when a run is created, from the run's level and the current data size. It is a small change to the filter-sizing logic, not a new data structure.

## Where it breaks
- **Optimized for zero-result lookups.** For lookups that find the key, the cost is ~1 I/O for the hit plus the false positives. The filters help less, and the gain is smaller.
- **Range queries** don't use Bloom filters, so Monkey doesn't help them.
- **Skewed access.** The model assumes uniform lookups over keys. If hot keys live in small levels, or lookups mostly target recent data, the optimum differs. Later work has explored this.
- **Moving target.** The allocation depends on N and L. As data grows, filters for old runs would ideally be resized. In practice they are recomputed only when runs are rewritten by merges.
- **Memory held for filters.** Fine for RAM-resident filters. If filters are paged or very large, the model's cost assumptions break.
- **Assumes the I/O cost of a false positive is uniform.** On tiered storage (a cache hit in upper levels, a cold read in the last level), the actual cost per level isn't equal.

## Why it works
This is a **resource-allocation problem under a convex cost.** Bloom filter memory has diminishing returns (log of 1/FPR), so the optimal policy equalizes marginal returns across consumers, the same logic as water-filling in communications, or "equalize the slope" in portfolio and capacity planning. The default "same bits per key" is the *uniform* split, which is only optimal when all consumers have identical marginal cost. Here they don't, because levels differ exponentially in size.

It also shows a general habit: **optimize the metric you actually pay for.** Bits per key is a convenient knob, but the cost is expected I/Os, which is Σ FPR. Once the objective is written down, the answer falls out of a five-line derivation. The same pattern shows up in cache sizing across tiers, replica placement, and per-shard index memory.

## Going deeper
- Dayan & Idreos, *Dostoevsky: Better Space-Time Trade-Offs for LSM-Tree Based Key-Value Stores via Adaptive Removal of Superfluous Merging* (SIGMOD 2018): extends Monkey by making the merge policy differ per level (lazy leveling).
- Dayan, Athanassoulis, Idreos, *Optimal Bloom Filters and Adaptive Merging for LSM-Trees*, ACM TODS 2018: the extended Monkey paper.
- Luo & Carey, *LSM-based Storage Techniques: A Survey* (VLDB Journal 2020): a map of the LSM design space. Also see the RocksDB wiki on Bloom filters and tuning.
