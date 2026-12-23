---
title: Computing Accurate Percentiles with DDSketch
source: https://www.datadoghq.com/blog/engineering/computing-accurate-percentiles-with-ddsketch/
author: Datadog engineering (Charles Masson, Jee Rim, Homin Lee; VLDB 2019 paper "DDSketch: A Fast and Fully-Mergeable Quantile Sketch with Relative-Error Guarantees")
company: Datadog
date_posted: 2019
date_digested: 2026-12-23
---

# Computing Accurate Percentiles with DDSketch

## What's new to learn
1. **Relative-error quantile guarantee**: the returned p-quantile q̂ satisfies |q̂ − q| ≤ α·q, where α is e.g. 2%. The error scales with the value, not with the rank.
2. **Logarithmic bucketing**: pick bucket boundaries as powers of γ = (1+α)/(1−α). Every bucket is then "the same relative width", so a plain counter array gives the guarantee.
3. **Mergeability by construction**: because bucket boundaries are a fixed function of α, merging sketches is just adding counters index by index, with no accuracy loss.

## Prerequisites
- **Percentiles don't aggregate.** The p99 of a fleet is not a function of per-host p99s. You need a mergeable summary of the distribution.
- **Rank error vs. value error.** GK and similar sketches guarantee that the returned element's *rank* is within εn of the true rank. That says nothing about how far off its *value* is.
- **Heavy-tailed latency data.** Values span many orders of magnitude (µs to minutes) and the tail is sparse.
- Logarithms and geometric series.

## The core idea
Whiteboard version: a histogram with *exponentially growing* bucket widths.

Pick α = 0.02. Make bucket k cover (γ^(k−1), γ^k] with γ = 1.02/0.98 ≈ 1.0408. To insert x, increment counter ⌈log_γ x⌉. To answer a quantile, walk the counters until the cumulative count passes rank p·n, then report that bucket's representative value.

The representative is 2γ^k/(γ+1). It is chosen so it is within a factor (1±α) of *every* value in the bucket. That is the whole guarantee: any x in the bucket and the reported value differ by at most α·x.

Why this beats rank-error sketches (GK): for latency, you want to know "p99.9 is 1.00s, not 1.5s". Rank-error sketches can return a value whose rank is nearly right but whose value is far off in a sparse tail, where a few ranks span a huge value range. A relative-error guarantee asks the question operators care about.

## Mechanics
- **Mapping**: `index(x) = ceil(log(x) / log(γ))`, `γ = (1+α)/(1−α)`. Value estimate for index i: `2·γ^i / (γ+1)`. Negative values use a mirrored store. Zero (or near-zero) values use a separate zero counter.
- **Store**: a sparse or dense map from index to count. With α = 2%, ln γ ≈ 0.04, so buckets needed ≈ ln(max/min)/0.04. The post's numbers check out:
  - 1 ms to 1 min: ln(60000)/0.04 ≈ 275 buckets, about 2 kB with 64-bit counters.
  - 1 ns to 1 day: ln(8.6e13)/0.04 ≈ 802 buckets.
  The bucket count grows only with the *log of the dynamic range*.
- **Insert**: one log, one increment. This is why ingestion is about 10× faster than GK and comparable to HDR Histogram.
- **Query**: linear scan of cumulative counts, find the bucket holding rank ⌊p(n−1)⌋.
- **Merge**: for each index, add counts. Since α fixes the boundaries, the merged sketch is *exactly* what you would get by ingesting both streams into one sketch. Datadog uses this for host-level pre-aggregation in the Agent, then re-merging in the backend across hosts and time windows.
- **Bounded memory (paper)**: if the number of buckets would exceed a limit m, collapse the lowest-index buckets into one. The guarantee then holds for all quantiles above a threshold. Tails you care about (high quantiles) stay accurate. Collapsing is also mergeable.

## Where it breaks
- **Guarantee is on value, not rank.** If the true distribution has a dense cluster, a returned value can be within 2% of the true quantile value while its rank differs a lot. For some uses (e.g. "what fraction exceeds X?") a rank guarantee is the better fit.
- **Positive-heavy assumption.** Values near zero need a special bucket, and a *relative* guarantee near zero is meaningless. Data crossing zero (e.g. signed deltas) does not suit it well.
- **Collapsing sacrifices low quantiles.** With a memory cap, p1 or p5 can become inaccurate on very wide-range data. The paper's collapse direction is configurable but you must choose.
- **α is a fixed global parameter.** Sketches with different α cannot merge losslessly (they can be merged only to the coarser accuracy). It must be agreed on across the fleet.
- **Counts only.** It stores no raw values, so you cannot recover outliers' exact values or correlations.
- The blog post itself is light on formulas. The above formulas come from the paper and were sanity-checked against the post's bucket counts.

## Why it works
- **Logarithms turn relative error into absolute error.** Relative error α on x is absolute error ~α on ln x. A uniform grid in log space is therefore the natural grid for a relative guarantee. DDSketch is "an equal-width histogram on log(x)". The same insight underlies floating-point numbers (exponent buckets) and HDR Histogram (log-linear buckets).
- **Mergeability = data-independent partitioning.** GK and t-digest choose boundaries adaptively from the data, so merging two summaries needs re-approximating and costs accuracy. DDSketch's boundaries depend only on α, so the summary is a *commutative monoid* under counter addition, the same property that makes HyperLogLog and Count-Min Sketch distributable (both already in this archive). Anything that is a monoid can be pre-aggregated at any tree depth.
- **Trade-off principle:** adaptive structures win on pure space for a fixed rank guarantee, while data-oblivious structures win on composability and speed. In distributed telemetry, composability usually matters more.

## Going deeper
- Masson, Rim, Lee, "DDSketch: A Fast and Fully-Mergeable Quantile Sketch with Relative-Error Guarantees", VLDB 2019 (proofs, collapsing, comparison with GK/HDR/Moments).
- Dunning & Ertl, "Computing Extremely Accurate Quantiles Using t-Digests": the adaptive-cluster alternative.
- Greenwald & Khanna, "Space-Efficient Online Computation of Quantile Summaries" (GK), and Gil Tene's HDR Histogram docs for the log-linear bucketing cousin. The open-source `sketches-java`/`sketches-go` repos by Datadog implement DDSketch.
