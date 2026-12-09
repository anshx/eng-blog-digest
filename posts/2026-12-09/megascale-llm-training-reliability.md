---
title: "MegaScale: Scaling Large Language Model Training to More Than 10,000 GPUs"
source: https://www.usenix.org/conference/nsdi24/presentation/jiang-ziheng
author: Ziheng Jiang, Haibin Lin, Yinmin Zhong, et al.
company: ByteDance
date_posted: 2024-04-16
date_digested: 2026-12-09
---

# MegaScale: Scaling Large Language Model Training to More Than 10,000 GPUs

## What's new to learn

1. **Scale changes failure categories**: at 10,000+ GPUs, hardware failures stop being "exceptional events" and become *expected daily occurrences*, forcing reliability engineering to dominate the system design before any algorithmic tuning can matter.
2. **Optimal checkpoint frequency is the Economic Order Quantity formula in disguise**: the same √(2DS/h) arithmetic that determines inventory reorder points and disk I/O batch sizes also determines how often to checkpoint a training run.
3. **Computation-communication overlap as the primary efficiency knob**: hiding AllReduce latency behind forward/backward computation — not algorithmic improvements — accounts for most of the gap between theoretical peak FLOPs and actual throughput.

## Prerequisites

- 3D parallelism in LLM training: data parallelism (DP), tensor parallelism (TP), pipeline parallelism (PP). The Megatron-LM and PipeDream posts in this archive cover each.
- AllReduce for gradient aggregation. The Ring AllReduce post in this archive covers it.
- Roughly what Model FLOPs Utilization (MFU) means: the fraction of a GPU's theoretical peak FLOP rate actually used for model computation.
- Basic queuing theory: failure rate λ (failures/hour), mean time between failures (MTBF = 1/λ).

## The core idea

MegaScale trained a 175B-parameter model on 12,288 GPUs and achieved 55.2% MFU — a 1.34× improvement over a Megatron-LM baseline on the same hardware. Rather than introducing a single breakthrough, the paper is a *full-stack systems audit* covering six layers: model architecture choices, operator implementations, computation/communication scheduling, data pipeline, network configuration, and reliability.

The reliability section is the most novel. Consider the arithmetic. A single GPU might fail roughly once every few months — say every 1,000 hours. With 12,288 GPUs running in lockstep, the *cluster* failure rate is 12,288× higher: roughly one failure every five hours. The GPU you're worried about is not *a* GPU — it's *the whole cluster acting as one failure domain*. A training job that takes two weeks of continuous compute will, in expectation, be interrupted dozens of times.

This arithmetic turns reliability from an afterthought into the main event. All the operator-level tuning that gets you from 41% MFU to 55% MFU is irrelevant if a hardware fault forces you to restart from an old checkpoint and re-compute 10 hours of work. The right engineering order is: **first make the system fault-tolerant at scale, then tune the happy path**.

## Mechanics

### Why 55% MFU instead of 100%?

Theoretical peak FLOPs assume every compute unit is busy 100% of the time. In practice, three things kill utilization:

1. **Communication stalls**: AllReduce for data-parallel gradient sync, and point-to-point sends for tensor-parallel activation exchange, force compute units to sit idle waiting for network transfers.
2. **Pipeline bubbles**: 1F1B pipeline scheduling in pipeline-parallel training always has idle stages at the edges of each micro-batch cycle.
3. **I/O stalls**: data loading, checkpoint writes, and optimizer-state serialization all block compute.

The key efficiency technique is *overlap*: start the next AllReduce before the current backward pass finishes. In tensor parallelism, the two AllReduces (one after forward, one after backward) can be interleaved with the adjacent pipeline stage's compute if the schedule is rearranged carefully. Similarly, data loading is pipelined so the CPU is pre-fetching the next batch while the GPU is running the current one.

### Reliability engineering at scale

**The checkpoint optimization problem**: every T_ckpt units of time, training stops and writes the full model state to storage. Each checkpoint write takes some fixed time R. If a failure occurs uniformly at random, the expected wasted work is half the inter-checkpoint interval, so wasted work ≈ λ × c / 2, where c is the checkpoint interval and λ is the failure rate. The overhead of checkpointing itself is proportional to R/c per unit time. Total cost per unit time:

```
cost(c) = λ·c/2 + R/c
```

Differentiating and setting to zero:

```
dc cost = λ/2 - R/c² = 0
c* = √(2R/λ)
```

This is **Young's formula** (1974), and it is exactly the Economic Order Quantity formula: √(2DS/h). Here D is the failure rate (demand for restarts), S is the per-restart fixed cost (re-reading the last checkpoint), and h is the holding cost (wasted compute time per unit of checkpoint interval). The same formula appears in:
- Disk I/O scheduling: how many writes to batch before flushing
- TCP Nagle batching: how many bytes to accumulate before sending
- Kafka producer batching: how long to wait before flushing a batch

At the numbers from MegaScale — a large model's checkpoint takes roughly 20 minutes to write, and the cluster MTBF is roughly 5 hours — the optimal interval works out to about 2 hours. Checkpointing every 15 minutes (as many production jobs do) wastes too much compute time; checkpointing every 10 hours risks losing hours of progress.

**Straggler vs failure disambiguation**: a node that is 20% slower than its peers looks, from the outside, identical to a node that is about to fail. Both manifest as a slow AllReduce. The mitigation strategies are different: for a straggler, you may want to migrate its work to a spare node; for a hardware failure, you want to trigger a checkpoint-and-restart. MegaScale builds per-GPU telemetry (GPU utilization, NVLink bandwidth, PCIe bandwidth, NIC counters, power draw) into a continuous monitoring system to classify these events before they stall training.

**Failure taxonomy and mitigations**: hardware failures fall into classes with different response playbooks:
- **NIC/network failures**: often recoverable with a process restart without touching model state
- **GPU hardware errors** (ECC uncorrectable): require node replacement
- **Power or thermal events**: often transient; a brief pause and resume may suffice
- **Straggler divergence** (node slows below a threshold): exclude the node, re-shard, continue

Knowing which class a failure belongs to before the job operator wakes up saves hours of investigation and re-run time.

**Diagnosis tooling**: the paper introduces Phoenix, a continuous training monitoring system that records per-step timing breakdowns across all nodes and surfaces anomalies — a node whose AllReduce contribution is consistently late, an optimizer step that suddenly takes 2× longer, a data-loading pipeline that starved compute for three consecutive steps. The key insight is that *most efficiency regressions have a detectable signature in per-step telemetry* before they cause a visibly bad MFU number. Good observability converts reliability from a reactive firefighting activity into a proactive engineering task.

### Algorithm-system co-design

A subtler theme: the right model *architecture* is shaped by hardware constraints, not only by modeling quality. Specifically:

- **Activation checkpointing inside transformer layers**: re-computing certain activations during the backward pass trades compute for memory, allowing a larger micro-batch size. The tradeoff is worthwhile only when the memory savings allow a micro-batch increase that more than compensates for the extra compute.
- **Sequence length bucketing**: packing variable-length sequences into fixed-length buckets reduces padding waste. The right bucket sizes are empirically derived from the data distribution and must account for how they interact with the pipeline schedule.

Neither of these is specific to ByteDance's architecture; both are general principles that become important at scale.

## Where it breaks

- The reliability analysis assumes failures are independent (Poisson process). In practice, power events, firmware bugs, and network storms cause *correlated* failures — multiple nodes failing simultaneously. Young's formula does not account for this, and correlated failures mean the actual optimal checkpoint interval is shorter than the formula suggests.
- The 55.2% MFU number is on specific hardware (NVIDIA A100 or similar) with specific interconnect (high-bandwidth NVLink + InfiniBand). On commodity networks where AllReduce bandwidth is 10× lower, computation-communication overlap breaks down: the communication dominates and can't be fully hidden.
- Pipeline parallelism introduces the **pipeline bubble** (the 1/(1 + 4m/p) bubble fraction in 1F1B scheduling, where m is micro-batches and p is pipeline stages). With more pipeline stages (deeper models), the bubble grows. MegaScale mitigates this with interleaved 1F1B, but it doesn't eliminate it.
- Straggler detection thresholds are empirically set. Too aggressive, and you're constantly excluding healthy nodes; too loose, and a straggler drags down the entire job. Getting this right requires significant operational experience that isn't transferable as-is to a new cluster.

## Why it works

The paper's deepest structural insight is that **10,000-GPU training is a distributed systems problem**, not just a parallel-compute problem.

A 100-GPU job can tolerate a "run it once and retry manually if something breaks" operational model — failures are rare enough to be human-managed. A 12,288-GPU job cannot. The system must automatically detect, classify, and recover from failures during the run, with no human in the loop. This is the same threshold effect that causes large-scale web services to invest heavily in chaos engineering: past some scale of operation, human-reactive reliability is simply not achievable.

The checkpoint optimization formula makes the same point mathematically: c* grows as 1/√λ. At 100 GPUs (failure rate 100× lower), c* is 10× longer, so you can checkpoint every 20 hours without much penalty. At 12,288 GPUs, c* is about 2 hours. The *same* operation policy that works at small scale becomes harmful at large scale — a classic instance of **scale-induced design discontinuity**.

The computation-communication overlap story is the same pattern that appears in CPU pipelines (instruction-level parallelism hides memory latency), LMAX Disruptor (batch processing hides ring-buffer overhead), and DMA engines (I/O proceeds while the CPU computes). It's the universal "overlap independent operations" principle, applied to the two independent operations of gradient communication and next-layer forward computation.

## Going deeper

1. **Young's formula and its extensions**: J.W. Young, "A First Order Approximation to the Optimum Checkpoint Interval" (CACM 1974) is the original derivation. Daly (2006), "A Higher Order Estimate of the Optimum Checkpoint Interval for Restart Dumps," extends it to account for checkpoint write overhead that is not negligible relative to inter-checkpoint time.
2. **Megatron-LM** (the baseline this paper improves upon): Shoeybi et al., 2019, covers 3D parallelism and the specific column→row split of transformer layers that enables tensor parallelism with two AllReduces per block.
3. **Decoupled DiLoCo** (also in this archive): extends the batching-synchronization insight to geo-distributed training, where the "checkpoint frequency" for outer-loop synchronization is set by bandwidth cost rather than failure rate.
