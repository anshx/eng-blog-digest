---
title: Harvest, Yield, and Scalable Tolerant Systems
source: https://www.usenix.org/legacy/events/hotos99/full_papers/fox/fox.pdf
author: Armando Fox, Eric A. Brewer
company: UC Berkeley / Inktomi
date_posted: 1999 (HotOS VII)
date_digested: 2027-01-01
---

# Harvest, Yield, and Scalable Tolerant Systems

> Note: the source host was unreachable from the sandbox when this was written, so this deep dive is written from prior knowledge of the paper rather than a live read. Check specific numbers and quotes against the original.

## What's new to learn
1. **Yield vs. harvest**: yield is the fraction of requests that get an answer. Harvest is the fraction of the complete data reflected in an answer. Failures can be spent on either one.
2. **The DQ principle**: for a data-intensive system, Data-per-query × Queries-per-second is roughly constant for a given hardware and software configuration. Faults and load cut DQ, and you choose how to spend the loss.
3. **Graceful degradation as a design input**: you can decide up front, per feature, whether a shortfall should reduce harvest, yield or latency.

## Prerequisites
- CAP, informally: C, A and P can't all hold during a partition.
- Replication versus partitioning (sharding) of data across nodes.
- Throughput-bound services, such as search engines, that fan out over many nodes.
- Helpful: ACID transactions, so you can see what BASE relaxes.

## The core idea
CAP is a binary statement: you choose consistency or availability. Real services rarely fail all-or-nothing. A search engine with 1 of 10 index shards down can still answer every query from 90% of the corpus. The paper replaces "available or not" with two continuous quantities:

- **yield** = completed requests / total requests. This is like uptime, but counted per request, so it weights outages by when the traffic arrives. A one-minute outage at peak costs more yield than the same outage at 4am.
- **harvest** = data in the answer / data in the complete answer.

A fault then becomes a budget problem. You've lost some capacity, and you pick which kind of degradation to take: reject some queries (lower yield) or answer every query with less data (lower harvest).

## Mechanics
**The DQ principle.** Think of the cluster as a pipe that moves a fixed amount of data through the CPUs and disks each second. Total DQ is set by the bottleneck resource, such as I/O bandwidth or memory. Two consequences follow.

- **Replication and partitioning lose the same DQ.** Take N nodes and kill one.
  - *Replicated* (every node holds all the data): D stays the same, so harvest is 100%. Capacity falls to (N-1)/N, so if you're at capacity, yield falls.
  - *Partitioned* (each node holds 1/N of the data): every query can still be answered, so yield holds, but harvest drops to (N-1)/N.
  - The DQ loss is identical. Replication doesn't buy you free availability. It only changes which axis you lose on. A replicated system also has to be over-provisioned to keep harvest intact, and that headroom costs money.
- **Choosing the axis is a product decision.** Search can take lower harvest, because users rarely notice that a few results are missing. A bank balance can't. If a service has to hold harvest at 100%, it has to shed yield under overload.

**Design techniques the paper recommends:**
- *Capacity planning in DQ terms.* Measure DQ per node and compute how many nodes a given fault level costs you. Upgrades and failures are then the same kind of event: take some nodes away for a while.
- *Graceful degradation*: on overload, cut harvest or cut the expensive parts of each query (for example, answer from a cache, or skip rarely-used ranking features) instead of queueing everything and timing out.
- *Randomized data placement*: spread data so that losing a node doesn't remove a *specific important* slice. The loss is then statistically average harvest, not "all results about topic X".
- *Admission control*: reject low-value requests early so the DQ you still have goes to requests that matter.
- *Orthogonal mechanisms*: build each fault-tolerance mechanism so it doesn't depend on internals of the others. Fewer assumptions means fewer places for a failure to compound.
- *Online evolution*: upgrade by taking a fraction of nodes out at a time, and treat it as a planned, bounded DQ loss. The paper describes "fast reboot", "rolling" and "big flip" strategies, trading upgrade speed against how much DQ you give up and for how long.

## Where it breaks
- The DQ model assumes one dominant bottleneck and work that can be divided evenly. Skewed queries, hot keys, or multiple bottlenecks make "DQ is constant" only an approximation.
- It fits read-mostly, aggregate, approximate-answer services (search, recommendations, feeds). It fits poorly where a partial answer is wrong, not just smaller: payments, inventory counts, authorization. Harvest is undefined or unacceptable there.
- "Harvest" is a product judgment. Whether 90% of the results is fine depends on the user, the query and the ranking, and the paper doesn't give you a way to measure that.
- It's a 1999 HotOS position paper. It has no formal theorem, and it simplifies the CAP framing. Later commentary, including Brewer's own 2012 "CAP Twelve Years Later", treats partitions as a spectrum with modes of operation and recovery. Harvest/yield is one concrete way to do that.

## Why it works
This is a resource-allocation view of fault tolerance. Failures reduce a scarce quantity (DQ), and you then have a policy choice about how to take the loss, in the same way that an overloaded router chooses between dropping packets and adding delay. It is the same idea as:
- **Load shedding and brownouts** (drop optional features to stay up).
- **Approximate query processing** (trade accuracy for bounded latency).
- **Tail-latency hedging and partial results** in fan-out systems, where you return whatever shards answered by a deadline.
- The quorum and availability trade-offs in **Dynamo-style systems**, which also make the guarantee a dial instead of a switch.

Once consistency and availability are tunable quantities, "CP or AP?" turns into a question of how much of each to give up for a given operation and a given user.

## Going deeper
- Eric Brewer, "CAP Twelve Years Later: How the 'Rules' Have Changed" (IEEE Computer, 2012). It revisits the trade-off as a spectrum.
- Fox et al., "Cluster-Based Scalable Network Services" (SOSP 1997). The architecture behind the BASE and harvest ideas.
- Jeff Dean and Luiz Barroso, "The Tail at Scale" (CACM 2013). It covers partial results and hedged requests in fan-out services. It's also already in this archive.
