---
title: Controlling Queue Delay (CoDel)
source: https://queue.acm.org/detail.cfm?id=2209336
author: Kathleen Nichols, Van Jacobson
company: ACM Queue (Pollere / Packet Design)
date_posted: 2012-05
date_digested: 2026-12-31
---

# Controlling Queue Delay (CoDel)

> Sourcing note: queue.acm.org was blocked by this session's network policy. This write-up is grounded in the Linux kernel implementation (`include/net/codel_impl.h`, which cites the article) plus my background knowledge of the paper. Code quotes below are from the kernel. Numbers from the paper are from memory, not re-checked.

## What's new to learn
1. **Standing queue vs. good queue**: a queue that drains within about one RTT is healthy burst absorption. A queue that never empties is pure added latency ("bufferbloat"). The two need different treatment.
2. **Sojourn time as the control signal**: measure how long each item sat in the queue, not how many items are in it. Queue length in packets or bytes is meaningless without the link rate. Time in queue is unit-free.
3. **Minimum-over-a-window as a "standing queue" detector**: if even the *best* packet in the last interval waited too long, the queue is persistent. Only then start shedding load, and shed at a rate that accelerates as 1/√count.

## Prerequisites
- TCP congestion control in outline. Senders grow their window until they see a loss or mark, then back off.
- Drop-tail queue: a FIFO that drops only when full. Large buffers make it hold seconds of data.
- RTT and bandwidth-delay product (BDP). The right buffer size is about one BDP, but the BDP varies per flow and over time.
- Optional: ECN (Explicit Congestion Notification), where a router sets a bit in the packet instead of dropping it.

## The core idea
Cheap memory led to large router and modem buffers. A drop-tail FIFO with a big buffer gives senders no loss signal until the buffer is full. TCP therefore keeps inflating its window and fills the buffer, so every packet sits behind hundreds of milliseconds to seconds of backlog. Throughput looks fine while latency is terrible.

Earlier fixes, RED and its variants, tried to drop based on average queue length. They needed tuning that depended on link rate and RTT, and in practice people left them off.

CoDel's insight is that you need two things:
1. **Measure the right quantity.** Use the delay each packet actually experienced, stamped at enqueue and read at dequeue.
2. **Distinguish bursts from persistent queues using the *minimum*.** A burst makes some packets wait, but the queue still empties, so the minimum delay over a window is small. A standing queue means the minimum stays above the target for the whole window.

The rule: if the sojourn time has stayed above **target (5 ms)** continuously for at least **interval (100 ms, roughly a worst-case RTT)**, enter a dropping state. In that state, drop (or ECN-mark) one packet, then drop again after `interval/√count`, then `interval/√(count+1)`, and so on. Stop as soon as one packet's sojourn time falls below target.

You can explain it at a whiteboard as: "wait a full RTT to see whether the queue is really stuck, then nudge senders with drops that speed up until the queue drains."

## Mechanics
Key state, from the kernel's `codel_vars`:
- `first_above_time`: 0 means "currently good". Otherwise it is the deadline by which the delay must drop below target, or we start dropping.
- `dropping`: boolean state.
- `count`: drops in the current dropping episode. `lastcount` is the value at the previous episode.
- `drop_next`: when to drop next.

Defaults (`codel_params_init`): `target = 5ms`, `interval = 100ms`.

**Per-dequeue logic** (`codel_should_drop`). This all happens at dequeue time, where the packet's sojourn is known (`now - enqueue_timestamp`):
```c
if (ldelay < target || backlog <= mtu) {   // good, or queue < 1 MTU
    first_above_time = 0; return false;
}
if (first_above_time == 0)  first_above_time = now + interval;  // start the clock
else if (now > first_above_time) ok_to_drop = true;             // stayed above a full interval
```
The `backlog <= mtu` clause matters. If less than one packet is queued, the delay can't be reduced by dropping, so CoDel never drops the last packet. That avoids needless loss on slow links where one packet's serialization time exceeds 5 ms.

**State machine** (`codel_dequeue`):
- **Not dropping, `ok_to_drop`**: drop or mark this packet and enter dropping state. Set `count` to 1, or reuse a recent count (see below). Schedule `drop_next = now + interval/√count`.
- **Dropping, now ≥ `drop_next`**: drop another packet and `count++`. `drop_next += interval/√count`. A `while` loop catches up if dequeues were sparse.
- **Dropping, the next dequeued packet has delay < target**: leave dropping state. The queue is under control.

**Control law.** Each drop shortens the gap to the next one: gaps of `interval/√1`, `/√2`, `/√3`, and so on. The drop rate therefore rises roughly linearly in time. This matches TCP throughput scaling as 1/√(drop rate). A linear rise in drop rate gives a roughly linear reduction in sending rate, which is what you need to cancel a standing queue.

**No sqrt or divide in the hot path.** The kernel stores `rec_inv_sqrt` (a Q0.32 fixed-point reciprocal) and updates it with one Newton step per drop:
```c
new_invsqrt = (invsqrt / 2) * (3 - count * invsqrt^2)
```
`control_law = t + interval * rec_inv_sqrt`. This is a good example of a control law shaped by what fits in a packet-rate fast path.

**Re-entry heuristic.** If dropping resumes within `16 × interval` of the last episode, start `count` at `count − lastcount` rather than 1. The drop rate that worked last time is a good prior, so the algorithm doesn't re-ramp from scratch. This is the only "memory" in the algorithm.

**ECN.** With `ecn` enabled, `INET_ECN_set_ce(skb)` marks instead of dropping when the flow supports it. The schedule is the same, so senders get the signal without losing data.

## Where it breaks
- **A single queue mixes flows.** CoDel on one FIFO makes the whole queue low-latency, but a greedy flow still gets dropped in proportion to everyone else's traffic. In practice it is paired with flow queueing as **FQ-CoDel**, which hashes flows into queues, runs CoDel per queue, and uses deficit round robin. That is what Linux ships as a default qdisc.
- **Fixed constants are not truly "no-knobs".** 100 ms interval assumes RTTs of that order. Datacenter paths (sub-ms RTT) or satellite links (600 ms+) want different values. The paper's claim is that the parameters are robust, not that they are universal.
- **The target is a floor.** On very slow links (e.g. 1 Mbps, where one 1500-byte packet takes 12 ms) 5 ms is below one packet's serialization time. The `backlog <= mtu` guard exists for this case.
- **It only helps if the bottleneck is where CoDel runs.** Bufferbloat in a cable modem or Wi-Fi driver is invisible to a qdisc upstream of it, because the queue is somewhere else. Fixing it required pushing CoDel into drivers, with the ath9k Wi-Fi work as an example.
- **It assumes senders react to drops or marks.** UDP flows that ignore loss are not controlled, and flow queueing is what contains them.

## Why it works
- **Control theory on the right variable.** Queue length is an *actuator* output, since it depends on link rate and cross traffic. Sojourn time is the *plant's* real error signal: it is what users feel. Controlling the quantity you care about, in units that don't depend on bandwidth, is what removes the tuning knobs.
- **Minimum as a robust filter.** A moving average is polluted by bursts. A minimum over an interval answers "is there *ever* a moment when the queue is empty enough?" It separates persistent state from transient noise, much like using a trailing minimum RTT as the propagation-delay estimate. BBR does the same thing from the sender's side, so the two are mirror images: BBR estimates min RTT to avoid building a queue, and CoDel at the router removes queues that were built anyway.
- **Same shape as other overload controls.** Admission control and load shedding in services follow this pattern. Don't act on a momentary spike. Act when *minimum* latency in a window exceeds target, then shed gradually at an increasing rate until it clears. Adaptive LIFO and CoDel-style queues in RPC servers (e.g. Facebook's Thrift queue timeouts) are direct transplants. Applied to a request queue, "drop the oldest" is the same decision as "drop at dequeue".
- **Deciding at dequeue is a pattern.** Waiting until a packet leaves means you know its true wait. Admission-time decisions have to guess.

## Going deeper
- Nichols & Jacobson, "Controlling Queue Delay", ACM Queue 10(5), 2012. This is the source post, and the follow-up RFC 8289 gives the pseudocode.
- RFC 8290 (FQ-CoDel) and the Linux `net/sched/sch_fq_codel.c`, and RFC 8033 (PIE) for the contrasting rate-based approach.
- Jim Gettys, "Bufferbloat: Dark Buffers in the Internet" (ACM Queue 2011), for the problem statement. Also the Facebook "Fail at Scale" article for CoDel and adaptive LIFO used in request queues.
