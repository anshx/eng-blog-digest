---
title: "Elle: Inferring Isolation Anomalies from Experimental Observations"
source: https://arxiv.org/abs/2003.10554
author: Kyle Kingsbury, Peter Alvaro
company: Jepsen / UC Santa Cruz
date_posted: 2020 (VLDB 2020)
date_digested: 2026-12-27
---

# Elle: Inferring Isolation Anomalies from Experimental Observations

> Note: arxiv.org was unreachable from the scheduled session's network allowlist, so this is written from prior knowledge of the paper, not a fresh read. Verify exact numbers against the paper.

## What's new to learn
1. **Traceability + recoverability**: design the *workload* so that every observed value tells you which writes preceded it. Then a black-box database leaks its own serialization order.
2. **Version-order inference from data types**: use append-only lists (or registers/sets with structure) so the version order of each key is *directly readable*, rather than guessed.
3. **Anomalies as cycles in a dependency graph** (Adya): any isolation violation is a cycle with specific edge types (ww, wr, rw, plus realtime/process). Finding a cycle is a sound, polynomial proof of a bug.

## Prerequisites
- Isolation levels (read committed, snapshot isolation, serializability) and anomalies (G0, G1a/b/c, G-single, G2). See the archive's "Snapshot Isolation vs Serializability" and "Highly Available Transactions".
- Adya's direct serialization graph (DSG): nodes are transactions; edges are write-write (ww), write-read (wr), read-write anti-dependencies (rw).
- Checking serializability of an arbitrary history is NP-complete (Papadimitriou), which is why earlier checkers (Knossos-style) blow up.

## The core idea
Black-box testing a database for isolation bugs is hard because you only see client-observed reads and writes. To decide "is this history serializable?" you'd need the *version order* of each object, which the database doesn't reveal, so checkers search over all possible orders: exponential.

Elle's trick: pick a workload where the order isn't hidden. If each transaction does `append(k, v)` with a **unique v** and reads return the **whole list**, then a read of `[1,3,4]` proves that 1 was appended before 3 before 4, and that the reader saw exactly that prefix. Lists make the version order *recoverable* (the observed state encodes all prior writes) and *traceable* (each element names the transaction that wrote it). From that you can build the dependency graph almost directly, with no search, and any cycle is a real anomaly that exists in every possible interpretation.

## Mechanics
1. **Generate** concurrent transactions of micro-ops: `[:append k v]`, `[:r k nil]`; values unique per key. Run against the DB with many clients, injecting faults (partitions, kills, clock skew).
2. **Record** each op's invoke/complete (ok, fail, info = indeterminate) with timestamps.
3. **Infer version order per key**: the longest observed list for a key is the canonical order; every other read of that key must be a *prefix* of it (a non-prefix read is itself an anomaly: e.g. a divergent/lost update). Elements are appended in a unique-value order, so ww edges follow: txn writing v_i → txn writing v_{i+1}.
4. **Derive edges**:
   - ww: T1 appended v_i, T2 appended v_{i+1}.
   - wr: T2 read a list whose last element was written by T1.
   - rw (anti-dependency): T2 read a list ending at v_i; T3 wrote v_{i+1} → T2 →rw T3.
   - Optional: process order and real-time order edges (for strong-session / strict serializability).
5. **Find cycles** (Tarjan SCC, then shortest cycle per SCC) and classify by edge types: only ww → G0 (dirty write); ww/wr → G1c; exactly one rw → G-single (violates SI/PL-2+); ≥2 rw → G2 (violates serializability only).
6. **Non-cyclic anomalies** are checked directly: G1a (aborted read: a read contains a value written by a txn known to have failed), G1b (intermediate read: a read sees a txn's non-final write), internal inconsistency, duplicate/garbage elements.
7. Output a minimal human-readable cycle explanation; this is why Elle's reports are famously useful for bug reports.

Other datatypes: for read/write registers, version order isn't recoverable, so Elle infers from weaker sources (initial state, per-key write-follows-read within a txn, real-time order) with less power; sets and counters give partial info. Complexity is roughly linear in history size for list-append, so it scales to millions of ops, where Knossos/Porcupine-style search struggles at thousands.

## Where it breaks
- **Soundness vs completeness**: a cycle found is a true violation (given a correct history), but absence of cycles proves nothing: only that *this* run didn't expose one. It's testing, not verification.
- Indeterminate (`info`) ops (timeouts) create uncertainty: a txn may or may not have committed; Elle must treat their writes as possibly visible, which weakens inference.
- Registers give far weaker inference; the approach needs you to model your workload on lists/sets, which may not match the production access pattern or exercise the same code paths (e.g. big list values hit different storage paths).
- Real-time edges depend on trustworthy client clocks/orderings; the checker can only be as good as the recorded history.
- It tests isolation of the *client-visible* semantics; internal anomalies that never surface in reads stay hidden.

## Why it works
This is an instance of **making the verifier's job easy by making the system's state self-describing** — like adding a sequence number or a trace ID, or like a log (the archive's "The Log") where the order *is* the data. The general pattern: don't search for a hidden order; pick an encoding in which the output carries its own witness. It also reflects the NP-complete → P move: serializability checking is NP-complete in general, but with known version orders the dependency graph is determined and acyclicity is a linear-time check (Adya's theorem: serializable iff DSG acyclic). Elle effectively transforms "unknown version order" into "known version order" by workload design, the same move as picking unique keys in property-based tests, or deterministic simulation (see FoundationDB's simulation entry) making failure reproducible.

## Going deeper
- Adya, *Weak Consistency: A Generalized Theory and Optimistic Implementations for Distributed Transactions* (PhD thesis, MIT 1999) — source of the G-anomaly taxonomy.
- Jepsen.io analyses and the Elle repo (github.com/jepsen-io/elle) — see how reports are produced on real databases.
- Biswas & Enea, *On the Complexity of Checking Transactional Consistency* (OOPSLA 2019) and the Cobra/PolySI papers for contrasting approaches to the same problem.
