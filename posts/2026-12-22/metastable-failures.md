---
title: Metastable Failures in Distributed Systems (and "Metastable Failures in the Wild")
source: https://sigops.org/s/conferences/hotos/2021/papers/hotos21-s11-bronson.pdf
author: Nathan Bronson, Abutalib Aghayev, Aleksey Charapko, Timothy Zhu (HotOS '21); follow-up by Lexiang Huang et al. (OSDI '22)
company: Meta / Penn State / Univ. at Buffalo / Univ. of Michigan
date_posted: 2021 (HotOS), 2022 (OSDI)
date_digested: 2026-12-22
---

# Metastable Failures in Distributed Systems

> Note: written from knowledge of the papers; the sandbox could not fetch the sources, so specific figures are given loosely and should be checked against the originals.

## What's new to learn
1. **Metastable failure** — a failure state that persists *after* the trigger that caused it has been removed, because a sustaining feedback loop inside the system keeps it overloaded.
2. **Trigger vs. sustaining effect** — the root cause of the outage is the feedback loop, not the spike. Fixing "what started it" does not fix the outage.
3. **Goodput collapse via work amplification** — under overload, the system spends capacity on work that is wasted (timeouts, retries, cache misses), so useful throughput drops *below* what it handled at lower load.

## Prerequisites
- Basic queueing: utilization, latency blowup near saturation, goodput vs. throughput.
- Retries and timeouts in RPC clients; caches in front of a database.
- Positive vs. negative feedback loops.
- Nice to have: the "Tail at Scale" and "Exponential Backoff and Jitter" entries in this archive.

## The core idea
Picture a ball in a landscape. A healthy system sits in a valley (the **stable** state). A capacity-planning view says: load goes up, the ball climbs; load goes down, it rolls back. That assumes one valley.

Metastable systems have a **second valley**. Past some load, the system tips over a ridge into a state where it is *worse off at the same load*: it's busy doing wasted work. Now lowering load back to normal doesn't help, because the wasted work itself generates enough load to stay in the bad valley. The ball needs a big push (shed load drastically, restart, flip a switch) to get back.

Three regimes:
- **Stable**: can absorb a spike and recover on its own.
- **Vulnerable**: works fine at current load, but a trigger of sufficient size could tip it. Crucially, *vulnerable states look healthy*, and often come from efficiency optimizations (e.g., a cache hit rate of 99% lets you run a DB that could only serve 1%).
- **Metastable**: trigger gone, still failing.

The practical lesson: **the sustaining loop is the bug.** Triggers are plentiful and unpredictable (deploys, a slow disk, a traffic spike, a cache flush); you can't remove them all. Loops are structural and you can find them in design review.

## Mechanics
**Canonical loops**

1. *Retry storm.* A backend slows briefly; clients time out and retry. Offered load is now original + retries (with a 3-retry policy up to ~4x). The backend, already slow, times out more requests, causing more retries. Even when the original slowdown is gone, the 4x load keeps it saturated. Requests that complete after the client timed out are pure waste, so goodput approaches zero.
2. *Cache-hit-rate collapse (the Facebook-style example).* A DB is sized assuming a ~high cache hit rate. A trigger (cache restart, a hot-key expiry) drops hit rate; DB load jumps; DB slows; fills of the cache time out or are slower than evictions, so the cache stays cold; the DB stays overloaded. The cache that "protected" the DB is the load-bearing part, and the system is vulnerable by design.
3. *Queue/GC/lock thrash.* Longer queues → more memory → more GC pauses → slower service → longer queues. Or lock-convoys and context-switch overhead growing with concurrency.
4. *Failure-recovery load.* Nodes fail, replicas re-replicate/re-sync, which loads surviving nodes, causing more failures.
5. *Stale-work processing.* Queues serve oldest-first (FIFO), so by the time a request is served the client has already given up; the server processes only dead requests.

**Diagnosing:** look for load that is *a function of the system's own recent slowness*: retries, cache refills, health-check flapping, re-replication, autoscaler churn. Plot goodput vs. offered load; a metastable-prone system shows a cliff, not a plateau.

**Mitigations** (target the loop, not the trigger)
- *Cut amplification*: retry budgets (e.g., retries ≤10% of requests), exponential backoff with jitter, retry only at one layer of the stack, circuit breakers.
- *Shed load early and cheaply*: admission control, concurrency limits, reject-fast when queue time exceeds the client deadline; deadline propagation so servers drop work whose client is gone.
- *Prefer LIFO / adaptive LIFO* under overload so the freshest (still useful) requests get served.
- *Don't depend on the cache for capacity*: size backends to survive a cold cache, or protect with request coalescing, stale-while-revalidate, and gradual cache warm-up.
- *Break the correlation*: prioritization (user-facing over background), separate pools for retries.
- *Recovery levers*: a pre-built "big red button" (drop traffic, then ramp back up slowly) because after tipping, only a large reduction in load escapes the bad valley.
- *Test for it*: load tests that include trigger-then-remove scenarios, and check whether the system returns to baseline.

The OSDI '22 follow-up studied a couple dozen real incidents across many organizations and found retry policies were the most common amplifier, with load spikes and misbehaving deploys among the common triggers, and that these incidents often had very long recovery times (hours).

## Where it breaks
- The framing is **descriptive, not a predictive theory**: there's no formula that tells you your system's tipping threshold. It is hard to know that you're in the vulnerable state until you've tipped.
- Mitigations cost something: retry budgets reduce success rate for transient errors; load shedding drops valid requests; sizing backends for cold cache is expensive, which is precisely the efficiency that created vulnerability.
- Sometimes it is hard to distinguish metastable from plain "capacity is just too low now" (e.g., a permanent traffic increase). The test: does it recover when the trigger is gone?
- Multi-layer systems have loops that cross team boundaries; each layer's retry policy looks reasonable alone.

## Why it works
This is **positive feedback with a nonlinear gain** — the same structure as a bank run, a TCP congestion collapse (1986 Internet meltdown fixed by Van Jacobson's slow start and backoff), or a hysteresis loop in physics. Systems with hysteresis have path-dependent state: the same input maps to different outputs depending on history. Capacity planning assumes memoryless systems (state = f(current load)); metastability is the failure of that assumption, with *queued and in-flight work* acting as the memory.

It also reframes "efficiency" vs "resilience": any optimization that reduces steady-state cost by relying on a component being warm (caches, connection pools, JIT, autoscaler headroom) creates a latent second operating point. And it clarifies post-mortems: "what triggered it" is a question about luck; "what sustained it" is a question about design.

## Going deeper
- Bronson et al., *Metastable Failures in Distributed Systems*, HotOS 2021.
- Huang et al., *Metastable Failures in the Wild*, OSDI 2022 (incident taxonomy and the Spotify/AWS-style case studies).
- Marc Brooker, *Timeouts, retries, and backoff with jitter* (Amazon Builders' Library) and Google SRE book chapters on "Handling Overload" and "Addressing Cascading Failures".
