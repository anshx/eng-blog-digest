---
title: "An Improved Data Stream Summary: The Count-Min Sketch and its Applications"
source: https://doi.org/10.1016/j.jalgor.2003.12.001
author: Graham Cormode, S. Muthukrishnan
company: Rutgers / AT&T Labs (academic; widely deployed in industry)
date_posted: 2005 (journal); LATIN 2004 (conference)
date_digested: 2026-12-19
---

# An Improved Data Stream Summary: The Count-Min Sketch and its Applications

> Note: the sandbox could not reach the paper host today, so this write-up is from the well-known construction and proofs, not a fresh read of the PDF. Constants (e.g. `e/ε`) are the standard ones from the paper.

## What's new to learn
1. **Count-Min Sketch (CMS)**: a `d × w` grid of counters; each item increments one cell per row (chosen by a per-row hash). Estimate = *minimum* over the item's `d` cells. Never underestimates; overestimates by at most `εN` with probability `1−δ`.
2. **One-sided error + min-of-independent-estimates**: when noise can only add, taking the min of several noisy estimates is the right amplifier.
3. **Sketches are linear**: `sketch(A) + sketch(B) = sketch(A ∪ B)`, so they merge by cell-wise addition and support deletions — ideal for distributed aggregation.

## Prerequisites
- Hash functions and collisions; pairwise-independent (universal) hash families.
- Markov's inequality.
- Streaming model: one pass, memory far smaller than the number of distinct items.
- Bloom filters (helpful analogy; covered elsewhere in this archive).

## The core idea
You want "how many times have I seen key K?" over a huge stream (query strings, IPs, user IDs) without a hash map entry per key. A hash map costs O(distinct keys). Instead, hash keys into a small array of counters and accept collisions: each counter holds the true count of K *plus* the counts of every other key that landed there. So a single counter is an **overestimate**. Collisions only add, never subtract.

One counter is too noisy, so use `d` independent rows, each with its own hash. K collides with different strangers in each row. The row where K had the *least* bad luck gives the tightest overestimate, so take the **min**. That is the whole structure.

Whiteboard version: `d` Bloom-filter-like rows, but with counters instead of bits, and "min" instead of "AND".

## Mechanics
**Parameters.** Pick error `ε` and failure probability `δ`:
- width `w = ⌈e/ε⌉`
- depth `d = ⌈ln(1/δ)⌉`
- space: `w·d` counters, i.e. O((1/ε)·log(1/δ)) — independent of the number of distinct keys and of stream length (counter width aside).

**Update(x, c):** for each row `j` in 1..d: `T[j][h_j(x)] += c`.

**Query(x):** return `min_j T[j][h_j(x)]`.

```python
class CMS:
    def __init__(s, eps, delta):
        s.w = math.ceil(math.e/eps); s.d = math.ceil(math.log(1/delta))
        s.T = [[0]*s.w for _ in range(s.d)]
        s.seeds = [random.getrandbits(64) for _ in range(s.d)]
    def add(s, x, c=1):
        for j in range(s.d): s.T[j][hash((s.seeds[j], x)) % s.w] += c
    def est(s, x):
        return min(s.T[j][hash((s.seeds[j], x)) % s.w] for j in range(s.d))
```

**Guarantee.** Let `N` = total count (L1 norm), `a_x` = true count. Then `a_x ≤ est(x)`, and `P[est(x) > a_x + εN] ≤ δ`.

**Proof sketch.** In one row, the noise `X = Σ_{y≠x, h(y)=h(x)} a_y`. With a universal hash, `P[h(y)=h(x)] ≤ 1/w`, so `E[X] ≤ N/w = εN/e`. Markov: `P[X > εN] ≤ 1/e`. Rows are independent, so all `d` rows are bad with probability `(1/e)^d = δ`. The min is only wrong if every row is wrong.

**Applications built on it:**
- *Heavy hitters / top-k*: keep a small heap of candidates alongside the sketch; on each update, re-estimate the key and keep it if it beats the heap minimum. Report items with estimate ≥ `φN`.
- *Range and quantile queries*: keep sketches at dyadic levels (ranges of size 1, 2, 4, …); a range decomposes into O(log U) dyadic pieces.
- *Inner product / join size*: `min_j Σ_i T_A[j][i]·T_B[j][i]` estimates `Σ a_x·b_x`, useful for join-size estimation in query optimizers.
- *Deletions*: `add(x, -c)` works (turnstile model); the min estimator remains valid if true counts stay non-negative.

**Common improvement — conservative update** (Estan & Varghese): on increment, compute the current estimate `m`, and only raise cells to `max(cell, m + c)`. Cells inflated by others are left alone. Empirically a large accuracy gain on skewed data; cost: you lose linearity/mergeability and deletions.

## Where it breaks
- **Error is relative to total mass `N`, not to the item.** `εN` is huge for rare items: a key seen 5 times in a 10⁹-event stream with `ε=10⁻⁴` can read as 10⁵. CMS is good for heavy hitters, poor for the long tail.
- **Skew is the friend, uniformity the enemy.** The bound is worst-case; on Zipfian data actual error is far smaller (the paper itself gives tighter bounds under skew, in terms of the tail mass after removing the top items). On near-uniform data, nothing is "heavy" and the estimates are mostly noise.
- **Only overestimates.** With negative updates (non-strict turnstile) the min trick breaks and you need Count-Sketch (signed hashes + median) instead, which gives two-sided error in L2 terms.
- **Cannot enumerate keys.** The sketch has no key list; finding heavy hitters needs a candidate heap or dyadic structure.
- **Counter saturation / memory layout**: in practice `w` is rounded up to a power of two and counters to 32-bit; real systems also age/decay counters (e.g. TinyLFU halves all counters periodically).
- Hash quality matters: the proof needs pairwise independence; weak hashes plus adversarial keys can concentrate collisions.

## Why it works
- **Randomized hashing turns an adversarial input into an average-case one.** Collisions become independent coin flips with probability `1/w`, so expectations compute cleanly.
- **Expectation + Markov + independence = exponential confidence.** A weak constant-probability guarantee per row (`≥ 1−1/e`) is boosted to `1−δ` by repetition, the same "median/min of independent trials" trick used in HyperLogLog averaging, LSH banding, and the Chernoff-style amplification of randomized algorithms.
- **Linearity.** The sketch is a linear projection of the frequency vector `a`: `T = M·a` for a random sparse 0/1 matrix `M`. That is a *compressed sensing* view: you're keeping a low-dimensional random projection of a huge vector and recovering large coordinates. Linearity explains why merging is addition, why deletions work, and why distributed sketching (per-shard sketches summed centrally) is trivial.
- **Choice of estimator follows error shape.** Error is one-sided positive → min. Error is symmetric → median (Count-Sketch). "Oh, so CMS vs Count-Sketch is just choosing the order statistic that matches the noise."
- Same family as Bloom filters (one-sided error, space independent of set size) — CMS is "a Bloom filter that counts", and counting Bloom filters are a special case with `d` hashes sharing one row.

## Going deeper
- Charikar, Chen, Farach-Colton, *Finding Frequent Items in Data Streams* (Count-Sketch) — the signed, median-based sibling.
- Cormode & Hadjieleftheriou, *Methods for Finding Frequent Items in Data Streams* — empirical comparison of counter-based (Misra-Gries/SpaceSaving) vs sketch-based approaches.
- Einziger, Friedman, Manes, *TinyLFU* — CMS used as a cache admission filter (see the W-TinyLFU entry in this archive).
