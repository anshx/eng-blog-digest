---
title: "Chord: A Scalable Peer-to-peer Lookup Service for Internet Applications"
source: https://pdos.csail.mit.edu/papers/chord:sigcomm01/chord_sigcomm.pdf
author: Ion Stoica, Robert Morris, David Karger, Frans Kaashoek, Hari Balakrishnan
company: MIT (CSAIL)
date_posted: 2001-08-27
date_digested: 2026-12-16
---

# Chord: A Scalable Peer-to-peer Lookup Service for Internet Applications

## What's new to learn

1. **Finger table**: A routing table where entry `i` points to the first node at ring position `(n + 2^(i-1)) mod 2^m` — O(log N) state that enables O(log N)-hop lookup by halving the remaining ring distance with each forward message.

2. **Ring-based DHT with consistent hashing**: Mapping both keys *and* nodes to the same 160-bit hash space and assigning each key to its "successor" (the nearest clockwise node) gives a purely decentralized ownership model — no directory server, no central authority.

3. **Stabilization protocol**: A lightweight background heartbeat where every node periodically checks its successor's predecessor to detect and repair broken or stale finger pointers, keeping the ring correct through concurrent joins and departures without global coordination.

## Prerequisites

- Consistent hashing: how to partition a key space across N servers such that only K/N keys move when the fleet changes by one server.  Skip this if you've read the bounded-loads or Maglev posts in this archive — both use it.
- SHA-1 or similar hash functions: treat them as black boxes that produce uniformly distributed fixed-width integers.
- Basic graph reachability: a "routing hop" is just forwarding a lookup request to another node that is strictly closer to the target.

## The core idea

Chord answers exactly one question: **given a key, which node owns it?**

Every node and every key gets a 160-bit ID.  Node IDs come from SHA-1 of the node's IP address; key IDs come from SHA-1 of the key content.  These IDs are arranged as points on a circle of size 2^160, like a 160-bit clock face.

Ownership rule: **key k belongs to its successor** — the first node clockwise from k's position.  When nodes join or leave, only the keys that fall between the departing node and its predecessor need to move.  This is exactly the consistent hashing guarantee: O(K/N) keys migrate per membership change.

The hard part is *finding* the successor of an arbitrary key from an arbitrary starting node.  With only a pointer to your immediate clockwise neighbour, you would walk hop-by-hop around the ring — O(N) messages in the worst case.  Chord solves this with the **finger table**: a routing table of m entries where entry i stores the successor of position `(n + 2^(i-1)) mod 2^m`.  The first entry is your immediate successor; the last entry is the node roughly halfway around the ring.  With these m = O(log N) shortcuts, each lookup hop can jump at least to the midpoint of the remaining ring arc, giving O(log N) messages total.

## Mechanics

**Per-node data structures:**
- `predecessor`: the node immediately counter-clockwise
- `successor`: the node immediately clockwise (= `finger[1]`)
- `finger[1..m]`: the routing table; `finger[i] = successor((n + 2^(i-1)) mod 2^m)`
- In practice, also a **successor list** of k successors to survive node failures

**Lookup algorithm:**

```python
def find_successor(id):
    # Base case: id falls in our interval
    if id in (n, n.successor]:
        return n.successor
    # Recursive case: forward to the closest preceding finger
    n_prime = closest_preceding_finger(id)
    return n_prime.find_successor(id)

def closest_preceding_finger(id):
    for i in range(m, 0, -1):
        if finger[i].id in (n, id):   # finger[i] is between us and id
            return finger[i]
    return self
```

The inner loop scans from the farthest finger down to the nearest, returning the finger that is as far ahead as possible without overshooting the target.

**Why O(log N)?**  Suppose the remaining arc from our current node to the target is of length D.  `closest_preceding_finger` finds a finger entry that sits in the interval `(n, id)`, meaning we forward to a node at distance at most D from the target.  But it also finds the *closest-preceding* finger, so by the finger table structure, the new node is at most D/2 from the target — each hop cuts the remaining distance by at least half.  After log N hops, the remaining distance is less than 1, so we have arrived.

**Node join (m = log N steps):**

1. The joining node `n'` contacts any existing node `seed` and calls `seed.find_successor(n')` to find its successor `s`.
2. `n'` copies keys `(predecessor(s), n']` from `s` (these now belong to `n'`).
3. `n'` initialises each finger: `finger[i] = find_successor(n' + 2^(i-1))`.  This costs O(log N) messages per finger, O(log² N) total.
4. `n'` notifies `s` and `s.predecessor` of its existence so they update their predecessor/successor pointers.

**Stabilization (background, runs every T seconds):**

```python
def stabilize():
    x = successor.predecessor
    if x in (n, successor):
        successor = x           # someone joined between us and our successor
    successor.notify(n)         # let successor know we might be its predecessor

def notify(n_prime):
    if predecessor is None or n_prime in (predecessor, n):
        predecessor = n_prime

def fix_fingers():
    i = random integer in [1, m]
    finger[i] = find_successor(n + 2^(i-1))

def check_predecessor():
    if predecessor does not respond:
        predecessor = None
```

Stabilization is *not* a one-shot initialisation step — it runs continuously.  During a burst of concurrent joins the ring may be transiently inconsistent (lookups might return wrong results), but Chord proves that if joins pause, `stabilize` converges to a correct ring in O(log² N) rounds.

**Worked example (m = 3, N = 8):**

Nodes at IDs 0, 1, 3, 6.  Finger table for node 1:

| i | start (1 + 2^(i-1)) | successor |
|---|----------------------|-----------|
| 1 | 2                   | 3         |
| 2 | 3                   | 3         |
| 3 | 5                   | 6         |

Lookup of key k=6 starting from node 0:
- Node 0's finger table has finger[3] = 6 (closest preceding finger to 6).
- Forward to node 6.  Node 6 owns interval (3, 6], so key 6 is at node 6.
- 1 hop (vs. 3 hops walking the ring).

## Where it breaks

**High churn.** The O(log N) guarantee assumes O(log N) concurrent joins/departures.  In real P2P networks with millions of short-lived nodes (BitTorrent swarms), churn far exceeds this.  Stale finger entries cause lookup failures or routing cycles.  This was the main practical reason Kademlia eventually displaced Chord in deployed systems.

**No worst-case guarantee.** The O(log N) hop bound holds *with high probability*, but not in the worst case.  An adversary who controls node placement can arrange nodes so that your finger table skips over all usefully close nodes, forcing O(N) hops.

**Security.** Chord assumes honest nodes.  A single malicious node can claim any ID, eclipse legitimate successors, or return wrong lookup results.  Later work (SFS-based Chord, SKIPNET) added cryptographic node IDs, but no clean secure Chord exists.

**Expensive join.** O(log² N) messages to initialise finger tables.  For a 10M-node ring (log N ≈ 23), that is ~530 messages per join — fine for stable systems, expensive under heavy churn.

**Successor list omission.** The original paper mentions needing a successor list for fault tolerance but leaves it as future work.  Without it, a single successor failure breaks the ring permanently.  Every production implementation adds this.

## Why it works

The deeper principle: **geometric spacing of routing shortcuts is distributed binary search**.

Compare Chord's finger table to a skip list:

| Structure | "shortcuts" | spacing | state per node | lookup cost |
|-----------|-------------|---------|----------------|-------------|
| Chord finger table | m pointers | 2^0, 2^1, …, 2^(m-1) positions ahead | O(log N) | O(log N) hops |
| Skip list tower | h pointers | 2^0, 2^1, …, 2^(h-1) positions ahead | O(log N) expected | O(log N) steps |

They are structurally identical.  Both exploit the fact that the powers of two sum to N — so O(log N) geometrically-spaced pointers span the entire space — and that you can greedily advance to the nearest pointer without overshooting.  Chord is a skip list whose elements are live network nodes, with consistent hashing providing uniform spacing in expectation.

The same geometric-spacing insight appears throughout systems:

- **B-trees**: branching factor B means each tree level covers B× more keys; O(log_B N) levels.
- **van Emde Boas trees**: each layer divides the universe by √(universe size), which is 2^(m/2) — geometric compression at each level.
- **Binary search**: each comparison halves the remaining search interval.
- **Kademlia k-buckets** (this archive): O(log N) buckets, each covering half the XOR distance of the previous — same geometric coverage, different metric.

Chord adds one wrinkle: its "skip list" is *distributed*, so the nodes at each level are live machines that can fail or move.  The stabilization protocol is what keeps the skip-list structure valid in the presence of this dynamism — it is essentially a distributed invariant-maintenance algorithm, the network analog of a balanced-tree rebalancing routine.

The separation between consistent hashing (which guarantees load balance) and the finger table (which guarantees efficient routing) is the design decision that keeps both proofs clean.  You could use a finger table with a less uniform hash function and still get O(log N) hops; the lookup correctness only requires that each node's successor is accurately known.  You could use consistent hashing without a finger table and get a correct but slow O(N) lookup.  The two concerns are orthogonal.

## Going deeper

1. **"Chord: A Scalable Peer-to-peer Lookup Protocol for Internet Applications"** (Stoica et al., IEEE/ACM Transactions on Networking, 2003) — the extended version of the paper with full formal proofs of correctness and convergence of the stabilization protocol; worth reading after the SIGCOMM paper.

2. **"Kademlia: A Peer-to-peer Information System Based on the XOR Metric"** (Maymounkov & Mazieres, IPTPS 2002) — the alternative DHT that replaced Chord in production (BitTorrent, IPFS); already in this archive.  Comparing the two concretely illustrates how choosing a different metric (ring distance vs. XOR) changes the routing structure from a linear skip list to a binary trie.

3. **"Pastry: Scalable, Decentralized Object Location, and Routing for Large-Scale Peer-to-Peer Systems"** (Rowstron & Druschel, Middleware 2001) — a contemporary DHT that uses *prefix routing* (like a trie) rather than a ring, achieving the same O(log N) complexity from a completely different topological invariant; influenced the design of FreePastry and Microsoft's PAST storage system.
