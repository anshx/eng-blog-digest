---
title: "The Chubby Lock Service for Loosely-Coupled Distributed Systems"
source: https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/
author: Mike Burrows
company: Google
date_posted: 2006-11-06
date_digested: 2026-12-17
---

# The Chubby Lock Service for Loosely-Coupled Distributed Systems

## What's new to learn

1. **Advisory locks + sequencers**: a lock that doesn't physically prevent access, paired with a monotonically-increasing generation token that resource servers check on each request — the combination gives the correctness guarantees of mandatory locking without the brittleness.

2. **Jeopardy**: a client whose session lease may have expired doesn't fail immediately — it blocks for a bounded grace period, giving the system a chance to recover connectivity before releasing locks. "Fail slow with a deadline" is the right choice for distributed coordination.

3. **Locks as naming**: distributed locking and distributed naming are the same problem. 90% of Chubby's real-world usage was as a name service (storing "current primary host:port"), not mutual exclusion. Any question of the form "who is currently the authority for X?" requires consensus-backed storage, regardless of whether you call it a lock service or a name service.

## Prerequisites

- **Paxos or Raft** (see this archive, 2026-06-12 / 2026-09-19): how a quorum of replicas agrees on a sequence of operations — Chubby wraps a production Paxos implementation for all state changes.
- **ZooKeeper** (2026-08-12): ZooKeeper was directly inspired by Chubby and shares its philosophy; comparing the two sharpens the design decisions.
- **Reader-writer locks**: shared vs exclusive locking, and why starvation and priority inversion matter.
- **Leases in distributed systems**: a time-bounded authority grant that the holder can renew — the primitive underlying both Chubby sessions and DNS TTLs.

## The core idea

Google's distributed systems (BigTable, GFS, Borg) all needed coarse-grained coordination: elect a leader, advertise current state, check group membership. The obvious solution is "implement Paxos in each service." Burrows argues this is wrong for two reasons.

First, Paxos is hard to implement correctly and hard to reason about. Developers consistently underestimate how much engineering a production consensus implementation requires (see the Paxos Made Live post for the evidence).

Second, what distributed services actually need is not raw consensus — it's a *programmable interface* to consensus. Consensus is an implementation detail.

Chubby's answer: build one correct Paxos-backed service, expose it as a **distributed file system + lock service**, and let every application use it. The file system metaphor is universally understood. Locks are universally understood. The fact that both are replicated via Paxos under the hood is invisible to callers.

A **Chubby cell** is a 5-node Paxos group. One node is the master; the others are standbys that participate in Paxos but redirect clients to the master. Files and directories live in the namespace (`/ls/<cell-name>/path/...`). Every node can be locked. Clients cache state with leases and get one-shot notifications when anything changes.

## Mechanics

### Cell and leader election

The 5 replicas run Paxos to elect a master. The master holds a **master lease** (typically 10 seconds), renewed by running Paxos to get quorum acknowledgment. Clients discover the master via DNS, then communicate only with it. If the master dies:

1. Remaining replicas elect a new master via Paxos.
2. The new master runs a recovery protocol: it reads the state from replicas, waits for the previous master lease to expire, then starts serving a new epoch.
3. Clients that were connected to the old master re-establish sessions with the new one. During this window, their sessions are in **jeopardy** (see below).

### Namespace and node types

Every node in the namespace (`/ls/cell/...`) carries:
- **Content**: a small byte payload (up to ~256 KB). Typically a serialized hostname, port, or JSON blob.
- **Metadata**: access control lists, modification timestamps, checksums.
- **A lock state**: unlocked, shared (multiple readers), or exclusive (one writer).
- **Instance number**: incremented each time the node is created or destroyed, combined with the generation counter to form a sequencer.

Nodes are **permanent** (survive client disconnection) or **ephemeral** (deleted when no client holds them). Ephemeral nodes enable lightweight presence detection: register `/ls/cell/services/worker-id` ephemerally; workers that crash disappear from the namespace automatically.

### Acquiring a lock and the sequencer

```
// Pseudo-API
handle = Open("/ls/cell/primary-lock", O_RDWR)
lock = AcquireLock(handle, LOCK_EXCLUSIVE)
sequencer = GetSequencer(handle)  // Returns opaque string with lock name + mode + generation
// Now go do your work, passing sequencer to the resource server on each RPC
DoWork(resource_server, sequencer, ...)
ReleaseLock(handle)
```

The **sequencer** is the key primitive. It is an opaque byte string that encodes:
- The lock name
- The lock mode (shared or exclusive)
- The **generation number** — a monotonically increasing integer incremented each time the lock is acquired

The *resource server* (BigTable, GFS, etc.) calls `CheckSequencer(sequencer)` on the Chubby master before processing any mutating request. If the generation number is stale — meaning the lock was released and re-acquired by someone else — the check fails and the request is rejected.

This solves the fundamental problem with distributed locks: **what if the lock holder is slow?** A process can hold a lock, stall for 60 seconds (GC pause, page fault, network hiccup), then resume and try to modify shared state — after the lock has been granted to someone else. Without sequencers, the stale holder will silently corrupt state. With sequencers, it gets a "generation mismatch" rejection.

This is equivalent to MVCC's read timestamp check: the resource server checks that the writer's lock epoch matches the current epoch, just as MVCC checks that a writer's snapshot timestamp isn't stale.

### Sessions and jeopardy

A **session** is the ongoing relationship between a client and a Chubby cell. It is maintained via periodic `KeepAlive` RPCs that clients send to the master, each carrying the current lease epoch. The master replies by extending the lease timestamp.

When the master dies and is replaced:
1. The new master does *not* immediately know which clients have live sessions.
2. Each client's session enters **jeopardy**: the client *might* have a valid session on the new master, or the session might have expired.
3. The client library blocks any operations that require session validity.
4. If the client re-establishes contact before its **grace period** expires (~45 seconds by default), it is told whether the session survived. If yes, operations resume normally. If no, the session has been closed, all locks are lost, and the application gets a session-expired event.

Jeopardy is the "fail slow" strategy: rather than immediately declaring failure (which would force applications to re-acquire locks and potentially race with new primary elections), the client waits for a bounded time. A brief connectivity blip does not cause a disruption in a correctly coded application.

### Events and caching

Clients register for **events** on file system nodes:
- File content modified
- Child node added or removed
- Master failover (Chubby cell re-elected a new master)
- Handle invalidated

Events are delivered to a client callback, one at a time, in order. They are **one-shot**: the client must re-register after receiving an event. This is intentionally simpler than persistent subscriptions; Chubby expects clients to tolerate occasional spurious callbacks and to re-read state when they receive one.

For performance, clients **cache** file contents, metadata, and lock states. The master tracks which clients have cached what. When a file is modified:

1. The master marks the file's cached copies as invalid.
2. It sends invalidation events to all caching clients.
3. It waits for all clients to acknowledge (or time out).
4. Only then does it apply the write.

This makes reads cheap (almost all served from cache) and writes slightly heavier (need to drain caches). It is the same pattern as the MESI "invalidate" protocol in CPU cache coherency: a write must invalidate all shared copies before it becomes globally visible.

## Where it breaks

**Coarse-grained only.** Chubby is explicitly designed for locks held for seconds to hours, not microseconds. Using it for per-operation locking would saturate the Paxos layer. Fine-grained locking belongs in application-specific servers (BigTable uses its own row-level locks internally, coordinated via Chubby for tablet server leadership only).

**Single-cell availability.** A cell is typically 5 nodes in one data center. If the cell is unavailable, all services that depend on it stall until it recovers. Google deploys "global Chubby" with replicas across data centers for critical uses, but this adds significant latency.

**Cache draining serializes writes.** Because every write must wait for all caching clients to acknowledge invalidation, a single slow client can delay an entire category of writes. In practice, Chubby uses short timeout windows (a few seconds) and falls back to invalidating the client's session on timeout, but it remains a potential bottleneck.

**Advisory locks require buy-in.** The sequencer mechanism only works if every resource server checks every sequencer. A resource server that doesn't check sequencers silently loses the correctness guarantee. The contract is opt-in, not enforced by the infrastructure.

**No watch persistency.** Events are one-shot. If a client misses an event (crash, reconnect), it must re-read all cached state to discover what changed. This is correct but means clients must defensively re-read on reconnect, which requires careful application design.

## Why it works

**Advisory locks + sequencers is the right decomposition.** Mandatory distributed locks (where the infrastructure physically prevents access from anyone not holding the lock) would require the lock service to be in the critical path of every resource access. Advisory locks + sequencers split this into two concerns: the lock service tracks *who currently holds the lock*, and resource servers enforce it via *out-of-band token validation*. This follows the End-to-End Argument: correctness validation happens at the endpoint (the resource server), not in the middle (the lock infrastructure).

**Locks are naming in disguise.** This is the deepest lesson from Chubby's deployment. When you ask "is this service the current primary?", "what is the current BigTable master for this tablet range?", or "does this worker have an active session?", you are asking a consensus question: "what is the current agreed value of this name?". All three reduce to: write the current state to a consensus-backed key-value store, then read it. A lock is just an exclusive write claim on that key. By unifying locking and naming into one service, Chubby turned N different "how do we coordinate X?" problems into one "read and write this Chubby file" pattern.

**The session lease as a first-class distributed primitive.** A Chubby session lease is the same mechanism as:
- A Raft leader lease (leader acts without committing for lease duration)
- A DNS TTL (resolver trusts a record for TTL seconds)
- A Kubernetes lease object (a controller claims ownership for a duration)
- A database row lock with a timeout

All of these are "bounded authority grants": a node can act as the authority for some resource for a limited time, after which it must renew or yield. The common pattern is *grant → act → renew or expire*. Chubby makes this pattern explicit and correct by default.

**The cell model scales blast radius.** A 5-node cell that serves a few hundred clients is a tightly scoped blast radius. If one Chubby cell's master crashes, only the services using that cell are affected. This was later formalized in Physalia (AWS EBS, see this archive, 2026-06-17), which took the "many small consensus groups" insight to its extreme: millions of 7-node cells, each serving a handful of clients.

## Going deeper

1. **ZooKeeper: Wait-free Coordination for Internet-Scale Systems** (this archive, 2026-08-12) — ZooKeeper was built as an open-source Chubby alternative, and its design diverges in instructive ways: watches are persistent (not one-shot), reads are served from any replica (not just the master), and the primitives are more explicit (znodes, ephemeral nodes, sequence nodes). Comparing the two sharpens both.

2. **"Paxos Made Live: An Engineering Perspective"** (this archive, 2026-09-19) — Chubby wraps a production Paxos implementation internally. This post documents the gap between the textbook algorithm and what actually ships, covering disk corruption, leader lease fencing, and configuration changes — the same challenges Chubby's Paxos layer had to solve.

3. **"How to Do Distributed Locking"** (Martin Kleppmann, 2016, this archive, 2026-11-05) — Kleppmann's post on why TTL-based distributed locks (including Redlock) are unsafe for correctness, and why fencing tokens (which are Chubby sequencers under another name) are the only safe design. Reading it after Chubby makes the sequencer design feel inevitable.
