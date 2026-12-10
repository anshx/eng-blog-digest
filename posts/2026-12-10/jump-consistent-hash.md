---
title: "A Fast, Minimal Memory, Consistent Hash Algorithm"
source: https://arxiv.org/abs/1406.2294
author: John Lamping, Eric Veach
company: Google
date_posted: 2014-06-09
date_digested: 2026-12-10
---

# A Fast, Minimal Memory, Consistent Hash Algorithm (Jump Consistent Hash)

## What's new to learn

1. **Consistent hashing without a ring**: bucket assignment can be computed by simulating the sequence of "last assignment changes" as more buckets are added, using the key itself as a PRNG seed — no ring structure, lookup table, or inter-node coordination required. The entire state fits in CPU registers.

2. **Geometric jumping via inverse-transform sampling**: the distribution of "next jump target" given the current bucket telescopes into a closed-form CDF, so each loop iteration skips forward in O(1) using one PRNG advance and one division. This collapses an O(n) simulation into O(log n) steps.

3. **Optimal consistency is free**: exactly 1/(n+1) of all keys move when a new bucket is added — the mathematical minimum. This is not a design goal the algorithm tries to achieve; it falls out of the construction as the only assignment that is both consistent and uniform.

## Prerequisites

- Ring-based consistent hashing (Karger et al., 1997): what a hash ring is, what virtual nodes do, and why consistent hashing matters for distributed systems at all.
- Linear congruential generators (LCG): a PRNG defined by `x' = x * a + b mod 2^64`. The sequence is fully determined by the seed.
- Inverse-transform sampling: given a CDF F, generate X ~ F by drawing r ~ Uniform[0,1] and solving X = F⁻¹(r).

## The core idea

Ring-based consistent hashing solves a real problem — minimize key churn when the server count changes — but it needs a shared ring data structure: every client must know all node positions, and node joins/leaves must be broadcast. Jump Consistent Hash achieves the same consistency guarantee with zero shared state.

The key observation: for a fixed key, as we increase the number of buckets from 1 to n, the key "jumps" to the new (highest-numbered) bucket at some steps and stays put at others. Each jump decision is independently random. If we seed those decisions using the key itself — via a deterministic PRNG — then any node can replay the same sequence of decisions in isolation and get the same final bucket.

Finding the final bucket naively takes O(n) steps — simulate every bucket addition from 1 to n. But the distribution of "when does the next jump happen?" has a CDF with a closed form, so we can skip entire runs of "no jump" events in one step. That's the trick.

## Mechanics

The complete algorithm is eleven lines of C++:

```cpp
int32_t JumpConsistentHash(uint64_t key, int32_t num_buckets) {
  int64_t b = -1, j = 0;
  while (j < num_buckets) {
    b = j;                                             // accept j as confirmed bucket
    key = key * 2862933555777941757ULL + 1;            // advance LCG
    j = (b + 1) * (double(1LL << 31) /
                   double((key >> 33) + 1));           // skip to next jump
  }
  return b;
}
```

**Variables**: `b` is the last confirmed bucket (the answer so far); `j` is the candidate next bucket (the one we're testing whether the key would have jumped to).

**Loop invariant**: at the start of each iteration, `b` is the correct bucket assignment for `num_buckets = b+1`. The loop asks: "would the key have been reassigned to some bucket ≥ b+1 by the time we reach `num_buckets`?" If `j < num_buckets`, yes — accept it as the new confirmed bucket. If `j >= num_buckets`, no — `b` is the final answer.

**Derivation of the jump formula**:

Consider a key sitting at bucket `b` after the `b+1`-th bucket was added. When the next bucket is added, the key moves to it with probability `1/(b+2)`, and stays with probability `(b+1)/(b+2)`. The same logic applies at every subsequent bucket addition.

The probability that the key's NEXT jump is to bucket `j` (for j > b) is:

```
P(next jump = j | currently at b)
  = P(no jump at b+1, b+2, ..., j-1) × P(jump at j)
  = [(b+1)/(b+2)] × [(b+2)/(b+3)] × ... × [(j-1)/j] × [1/(j+1)]
  = (b+1)/j × 1/(j+1)
  = (b+1) / (j(j+1))
```

The telescoping product leaves just `(b+1)/j`. The sum over all j > b equals 1 (∑ 1/j - 1/(j+1) = 1/(b+1), times (b+1) = 1). The CDF is:

```
P(next jump ≤ j | currently at b) = 1 - (b+1)/(j+1)
```

Solving for j given a uniform random r in (0, 1]: j = ⌊(b+1)/r⌋ − 1. (The code computes this as `(b+1) * (1/r)` using the LCG's output as r.)

**Why O(log n) iterations**: When at bucket b, the expected next jump target is:

```
E[j | at b] = ∑_{j > b} j × (b+1)/(j(j+1))
            = (b+1) ∑_{j > b} 1/(j+1)
```

Each iteration, j advances by at least `b+1`, and in expectation roughly doubles. So the number of iterations until j ≥ num_buckets is O(log n). The paper proves this more carefully; empirically it's about 1.4 × log₂(n) iterations.

**Uniformity proof**: The final bucket for key k with n buckets is whichever bucket k last jumped to. P(last jump = b) = P(jumped to b at step b) × P(no jump at steps b+1, ..., n−1):

```
P(last jump = b) = (1/(b+1)) × [(b+1)/(b+2)] × ... × [(n-2)/(n-1)] × [(n-1)/n]
                 = (1/(b+1)) × (b+1)/n
                 = 1/n
```

Every bucket is equally likely. ✓

**Optimal churn**: when going from n to n+1 buckets, exactly 1/(n+1) fraction of keys jump to bucket n (by the per-step probability). Every other key's assignment is unchanged. This is the minimum possible churn: you need 1/(n+1) keys to move to fill the new bucket uniformly.

## Where it breaks

**You can only remove the last bucket.** Jump requires buckets to be a contiguous range [0, num_buckets). Removing bucket 2 from a 5-bucket system is impossible unless buckets 3 and 4 have already been removed. This makes Jump unsuitable for peer-to-peer systems (where any node may crash) or any topology where arbitrary nodes leave. Ring-based consistent hashing handles arbitrary node removal natively.

**No per-bucket weights.** All buckets receive equal expected load. If your storage nodes have different capacities, you cannot express that. Ring-based hashing uses virtual nodes to simulate weights; Maglev's precomputed lookup table supports weights directly.

**Small-n variance.** With n = 3 buckets, actual load can easily be 25%/35%/40% by chance. The expected load is 1/n, but variance is high for small n. Bounded-load consistent hashing (Mirrokni et al.) adds an overflow mechanism to control this, at the cost of coordination.

**Cache invalidation on scale-down.** If you use Jump for a distributed cache and need to shrink the cluster, every key that was in the removed bucket (1/n of keys) cold-misses. This is unavoidable — but note it's the minimum possible, not a limitation of Jump specifically.

## Why it works

The deeper principle: **any randomized structure that is "consistent under monotone growth" can be computed on-the-fly from the seed alone, without maintaining the structure at all**.

Ring-based consistent hashing materializes the mapping (the ring) and maintains it. Jump consistent hash shows the mapping does not need to exist at runtime — it can be re-derived by any party from the key and num_buckets, in O(log n) time. The structure is implicit in the PRNG decisions.

This is exactly the same insight behind:

- **Skip lists** (Pugh, 1990): a balanced BST's shape can be implied by random coin flips on the key height; no rotations or rebalancing required. We already have an upper bound on how many levels there can be.
- **Treaps** (Aragon & Seidel, 1989): a priority determines the heap property; the BST structure falls out of the key order. No rotation needed to maintain invariants — the random priority does it.
- **Power-of-Two Choices** (Mitzenmacher, 1996): instead of maintaining a fully sorted queue, sample two and pick the lighter. The structure is never materialized; each decision is local.

In all four, the invariant that would naively require O(n) synchronized shared state to maintain can instead be sampled locally in O(log n) from the problem instance itself.

The contrast with Maglev is instructive: Maglev precomputes a large lookup table to achieve O(1) lookup at the cost of setup time and table storage. Jump achieves O(log n) with zero precomputation and zero storage. Neither is strictly better — the right choice depends on whether lookup cost or memory matters more.

## Going deeper

1. **The original paper** (Lamping & Veach, 2014): [arxiv.org/abs/1406.2294](https://arxiv.org/abs/1406.2294). Only 5 pages; includes the derivation, timing benchmarks against ring-based hashing, and a discussion of where contiguous-bucket-only matters.

2. **Consistent Hashing with Bounded Loads** (Mirrokni, Thorup, Zadimoghaddam, 2018): adds a capacity parameter ε so no bucket exceeds (1+ε) × average load, turning Jump's probabilistic load distribution into a hard deterministic bound. The mechanism is exactly linear probing on a virtual ring. Already in this archive (2026-08-23).

3. **Maglev: A Fast and Reliable Software Network Load Balancer** (Eisenbud et al., 2016): Google's production consistent hash for network load balancing, using a precomputed permutation table for O(1) lookup. Trades O(n) setup and table memory for faster per-request lookup. Already in this archive (2026-07-20) and makes a natural contrast with Jump.
