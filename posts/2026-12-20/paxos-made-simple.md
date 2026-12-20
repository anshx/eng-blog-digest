---
title: Paxos Made Simple
source: https://lamport.azurewebsites.net/pubs/paxos-simple.pdf
author: Leslie Lamport
company: Microsoft Research (academic paper)
date_posted: 2001-11-01
date_digested: 2026-12-20
---

# Paxos Made Simple

> Note: the sandbox could not reach the paper host today, so this write-up is from the well-known paper content (the P1/P2 constraint derivation), not a fresh read of the PDF.

## What's new to learn
1. **Derive the protocol from invariants, not from a mechanism.** Paxos falls out of strengthening one safety requirement (P2) step by step until it is implementable by local actions.
2. **Quorum intersection as the carrier of knowledge.** Any two majorities share an acceptor, so a new proposer can *learn* what might have been chosen by asking a majority.
3. **Safety is separated from liveness.** Safety holds under any message loss, delay, or crash; progress needs only an (unreliable) leader election.

## Prerequisites
- Asynchronous system model: messages can be lost, duplicated, reordered; nodes crash and restart; no Byzantine faults.
- Stable storage: acceptors must remember promises/accepts across restarts.
- Replicated state machine idea: same ordered log of commands on every replica gives the same state.
- Majority quorum: any two subsets of size > N/2 intersect.

## The core idea
Goal: a set of processes agree on **one** value (consensus). Once a value is *chosen* it must never change, and only a proposed value may be chosen.

The trick: acceptors can accept many proposals, so proposals are numbered `(n, v)`. A value is **chosen** when a majority of acceptors have accepted a proposal with that value. Safety demands all chosen proposals carry the same value. Lamport enforces that by a chain of requirements:

- **P1.** An acceptor must accept the first proposal it receives (so progress is possible with one proposer).
- **P2.** If a proposal with value v is chosen, every *higher-numbered* proposal that is chosen has value v.
- **P2a.** ...every higher-numbered proposal *accepted by any acceptor* has value v.
- **P2b.** ...every higher-numbered proposal *issued by any proposer* has value v.
- **P2c.** For any `(n, v)` issued, there is a majority set S such that either (a) no acceptor in S has accepted any proposal numbered < n, or (b) v is the value of the highest-numbered proposal < n accepted by acceptors in S.

P2c is the first requirement a proposer can satisfy by *asking* acceptors. Each step is implied by the next, so a protocol meeting P2c is safe.

At a whiteboard: "Before proposing, ask a majority what they've already accepted and promise not to accept anything older. If any of them accepted something, you are *obliged* to re-propose the highest-numbered such value. Otherwise you're free."

## Mechanics
**Phase 1 (prepare).** Proposer picks a unique number n (e.g., `(counter, node_id)`), sends `prepare(n)` to a majority.
- Acceptor, if n > any prepare it has answered, **promises** not to accept proposals numbered < n, and replies with the highest-numbered proposal it has accepted (if any). Otherwise ignores/nacks.

**Phase 2 (accept).** If the proposer gets promises from a majority, it sends `accept(n, v)` where v = value of the highest-numbered proposal reported in the replies, or any value of its own if none reported.
- Acceptor accepts unless it has promised a number > n.

**Acceptor state (persisted):** highest promised n, highest accepted `(n, v)`. Acceptors only ever need these two items; the invariant is "accepting n implies having promised ≥ n".

**Learning.** Options: each acceptor tells all learners on accept (fast, many messages); tell a distinguished learner who then fans out; or learners ask. Because messages are lossy, a learner may need a fresh round to discover the chosen value (a proposer re-running Phase 1 will rediscover it).

**Progress.** Two proposers can duel forever (each prepare invalidates the other's accept). Fix: elect a **distinguished proposer** (leader). FLP says election cannot be perfectly reliable, but safety doesn't depend on it — only liveness.

**State machine (Multi-Paxos).** Run one Paxos instance per log slot i. A stable leader runs Phase 1 once for *all* future slots, then each command costs only one Phase 2 round trip. New leaders fill gaps with no-ops. Reconfiguration: the set of acceptors for slot i+α is determined by the state after slot i.

## Where it breaks
- Dueling proposers ⇒ livelock without a leader; real systems need leader leases, timeouts, backoff.
- The paper leaves out almost everything needed in practice: log compaction/snapshots, membership change, disk-failure handling, read paths (linearizable reads need a round or a lease), batching. See *Paxos Made Live* (already in this archive) for what the gap cost Google.
- Majority quorums mean 2f+1 nodes for f failures and latency set by the slowest node in the fastest majority; WAN deployments suffer.
- Non-Byzantine only. Disk corruption or lying nodes break the invariants.
- Famously hard to implement correctly despite the "simple" title; Raft re-packages the same ideas with a strong leader and more prescriptive structure.

## Why it works
- **Quorum intersection:** if v was chosen at number n, a majority accepted it; any later Phase 1 majority overlaps in at least one acceptor that accepted it, and that acceptor's report forces the new proposer to carry v forward. Induction on proposal numbers gives P2.
- **Promises as a fence:** the promise "I'll never accept < n" freezes the past. What the proposer learns can't be invalidated afterwards — this is the same shape as a fencing token or a logical-time cut.
- **Invariant-first design:** instead of designing messages then proving them, strengthen the invariant until it's locally checkable. The same method appears in TLA+ proofs and in inductive-invariant verification.
- It's an instance of a general pattern: *read-then-write with a monotonic ballot*, like compare-and-swap on a distributed register (single-decree Paxos is essentially a write-once register). Raft terms, Viewstamped Replication views, and Zab epochs are the same ballot idea.

## Going deeper
- Lamport, *The Part-Time Parliament* (1998) — the original, with the same algorithm in allegory.
- Howard & Mortier, *Paxos vs Raft: Have we reached consensus on distributed consensus?* (2020) — precise mapping between the two.
- Van Renesse & Altinbuken, *Paxos Made Moderately Complex* — implementable pseudocode for multi-decree Paxos.
