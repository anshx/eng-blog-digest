---
title: "Sagas"
source: https://dl.acm.org/doi/10.1145/38713.38742
author: Hector Garcia-Molina, Kenneth Salem
company: Princeton University / ACM SIGMOD
date_posted: 1987-05-01
date_digested: 2026-12-14
---

# Sagas

## What's new to learn

1. **The Saga decomposition**: a long-lived transaction can be broken into a sequence of independent short transactions each paired with a *compensating transaction* — atomicity is restored not by preventing interleaving but by making every step *reversible at the semantic level*.

2. **Compensation ≠ undo**: a compensating transaction is a *new forward-committed transaction* whose business effect cancels the prior step; unlike a database rollback, it cannot pretend the original step never happened — the trace is permanent and visible.

3. **Atomicity is a spectrum**: full ACID (isolation + atomicity via 2PL) sits at one end; sagas sit in between — they guarantee that the system reaches *some* consistent endpoint (all-committed or all-compensated) while sacrificing isolation during execution, trading lock-hold time for eventual consistency.

## Prerequisites

- Basic ACID properties: Atomicity, Consistency, Isolation, Durability
- Two-phase locking (2PL): why strict 2PL holds locks until commit
- 2PC (two-phase commit): how distributed transactions achieve atomicity
- Transaction isolation anomalies: dirty reads, write skew, phantom reads

## The core idea

Traditional database transactions give full ACID guarantees. The price for isolation under two-phase locking is that every row touched by a transaction is locked until it commits. For short transactions (milliseconds) this is fine. But many real business processes — book a flight, then a hotel, then a rental car, then charge a credit card — take seconds or minutes if external services are involved. Holding row-level locks on four independent systems for that entire window serializes nearly every other concurrent user of those systems.

The 1987 paper by Garcia-Molina and Salem proposes a different model: a *saga*. Rather than treating the entire multi-step process as a single atomic unit with a single commit point, a saga is an explicitly ordered sequence of independent sub-transactions:

```
T1 → T2 → T3 → … → Tn
```

Each Ti commits the moment it succeeds. The key insight that makes this workable: each Ti comes pre-paired with a compensating transaction Ci such that *executing Ti followed by Ci leaves the database in a state observationally equivalent to having never executed Ti at all* — from the perspective of subsequent operations, not of concurrent ones.

If the saga reaches Ti and Ti fails, the system executes the compensating transactions for all previously committed sub-transactions in reverse order:

```
C(i−1) → C(i−2) → … → C1
```

The result is that the database ends in a state consistent with "none of T1 … T(i−1) ever happened," even though each of those transactions was individually committed and potentially observed by other concurrent transactions.

## Mechanics

### The two recovery modes

The paper defines two execution strategies when a sub-transaction fails:

**Backward recovery (BBR)**: Roll the saga backward via compensating transactions. Used when the failed step cannot plausibly succeed on retry (e.g., the flight is sold out permanently).

```
T1 T2 T3 [fail] → C2 C1   (T3 never committed, so no C3 needed)
```

**Forward recovery (BFR)**: Retry the failed step until it succeeds, then continue. Used when the step is expected to succeed eventually (e.g., a service temporarily unavailable). The saga may retry with a different version T'3 that handles the error case.

```
T1 T2 T3[fail] T3[retry] T3[succeed] T4 … Tn
```

A real saga execution plan specifies which recovery mode to apply at each step.

### Properties of a valid compensating transaction

The paper is precise about what Ci must satisfy. Given Ti leaves the database in state s', Ci must map s' (or any state reachable from s' by other concurrent transactions) back to a state equivalent to s. Three constraints follow:

1. **Ci must be guaranteed to succeed** — if Ci can itself fail, the saga loses its atomicity guarantee. Compensation must therefore be idempotent and retry-safe by design.

2. **Ci is a new committed transaction** — it is NOT a database ROLLBACK. It inserts a new log record, produces a new state, and may leave audit artifacts (e.g., a cancelled-booking record rather than an erased booking record).

3. **Ci is a semantic undo, not a physical undo** — if Ti deducted $100 from account A, Ci credits $100 back. If another concurrent transaction read the intermediate balance between T1 and C1, that read happened and cannot be unread. Compensation heals the database state going forward; it cannot retroactively remove observations.

### The lack of isolation

The critical sacrifice is isolation. Because each Ti commits independently, concurrent transactions can observe partial saga state. In the paper's notation, a saga's execution history is *not SR (serializable)*; it may allow dirty reads between sub-transactions by design.

This is the precise tradeoff: sagas buy higher concurrency (no long-held cross-service locks) at the cost of temporarily exposing intermediate states. The paper identifies this explicitly and argues that for many business applications — where the intermediate states are semantically meaningful (a pending booking is real, not hidden) — this is acceptable.

### Parallel sagas

Sub-transactions that touch disjoint data can run concurrently. The paper defines a *parallel saga* as a partial order over sub-transactions where independent steps form concurrent threads. Compensation still undoes each step individually in reverse topological order.

### The relationship to serial schedules

The paper proves a key safety result: a saga T consisting of T1, T2, ..., Tn and their compensating transactions C1, C2, ..., Cn produces a final database state equivalent to some serial schedule of *completed* sub-transactions — provided the compensating transactions behave correctly. What you lose is the *illusion* of serialization during the saga's execution; what you keep is the *outcome* being equivalent to some serial execution.

## Where it breaks

**Isolation anomalies are real**: Any service that reads saga-intermediate state makes decisions based on a potentially-to-be-compensated value. Classic example: T1 marks an account balance as $0 (insufficient funds check), T2 fails, C1 restores the balance — but a concurrent T' read $0 and rejected a purchase that was valid at the time.

**Compensation must always succeed**: If a compensating transaction Ci fails, the saga enters an unrecoverable partial state. The paper acknowledges this and says Ci must be designed to be unconditionally retry-safe, which is a non-trivial engineering constraint. In practice, it means compensating transactions must be idempotent AND designed to work even if the original Ti's effects have been partially overwritten by others.

**Compensation is not always meaningful**: Some operations have no clean semantic inverse. A sent email cannot be unsent. A shipped physical package cannot be "un-shipped" — only a return can be initiated, which is a different operation. The paper calls these "pivot transactions" in some formulations: once you cross a pivot, backward recovery is unavailable.

**No cross-saga isolation**: Two concurrent sagas can interleave their sub-transactions freely. If T1_A and T1_B both start and both access the same resource, the saga model provides no mechanism to prevent this; each saga's sub-transactions are individually isolated, but the sagas themselves are not isolated from each other.

**Ordering is load-bearing**: The backward recovery algorithm assumes compensations can be run in strict reverse order. If T1's compensation depends on T2's effects having been compensated first, the developer must ensure that ordering. This is an implicit contract that is easy to get wrong.

## Why it works

The deeper principle is that **atomicity and isolation are orthogonal properties that the ACID acronym bundles together**. Standard 2PL provides both by preventing interleaving entirely (using locks). Sagas provide atomicity *without* isolation by making every interleaved state reachable from a canonical compensated endpoint.

This is an algebraic structure: the saga's sub-transactions form a *group-like* composition where each element Ti has an inverse Ci. The forward-and-compensate pair (Ti · Ci) is equivalent to the identity. Any partial execution T1 · T2 · ... · Tk can be "walked back" to the identity by composing C(k) · C(k-1) · ... · C(1). This is the same algebraic reasoning as:

- **Event sourcing**: events are appended, never mutated; "undo" means appending a compensating event
- **CRDTs**: each state has a merge function that combines any reachable states; sagas add the dual of a merge (a split/compensation)
- **Reversible computing**: programs that can run forward and backward share exactly this structure
- **Blue-green deployments**: a deployment is a Ti; rollback is Ci; the production environment is the shared database that sees intermediate states

The paper also contains a subtler insight about *when* 2PC is necessary: only when the sub-transactions are genuinely non-decomposable into compensatable steps. If you can design compensating transactions, 2PC is not required for atomicity. This reframes distributed transaction design from a protocol question ("what consensus protocol do I use?") into a domain-modeling question ("can I define a semantic undo for each step?").

The connection to the broader literature:
- **ARIES** (covered in this archive): handles physical crash recovery within a single node using redo/undo log records. Sagas handle *logical* recovery across distributed services using business-level compensations. ARIES is the undo principle applied to byte-level page changes; Sagas apply the same principle to service-level operations.
- **Durable execution (Temporal/Restate)** (covered in this archive): provides the runtime mechanism to persist saga state and replay on crash. The saga pattern is *what* to build; durable execution is *how* to build it reliably.
- **FLP impossibility** (covered in this archive): 2PC can block indefinitely if the coordinator crashes; Sagas sidestep this by having no cross-step commit coordinator at all.

## Going deeper

1. **Richardson, Chris. "Microservices Patterns" (2018), Chapter 4: Managing Transactions with Sagas.** The practical modern treatment: orchestration vs. choreography, the outbox pattern for making saga steps idempotent, and how to handle pivot transactions. The book's saga material connects the 1987 theory to real production systems.

2. **Tornow, Dominik. "Paper Summary: Sagas." Temporal Engineering Blog (dev.to/temporalio/paper-summary-sagas-4bb6).** A concise modern re-read of the original paper with commentary on how the concerns have shifted from composing database transactions to composing service invocations.

3. **The Outbox Pattern (microservices.io/patterns/data/transactional-outbox.html).** The key enabling primitive for saga sub-transaction idempotency: write your intent to an outbox table in the *same* local ACID transaction as your state change, then emit the event from the outbox asynchronously. This makes Ti retry-safe, which is the prerequisite for saga compensations to work.
