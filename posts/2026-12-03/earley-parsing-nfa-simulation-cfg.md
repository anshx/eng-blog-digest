---
title: "Earley Parsing Explained"
source: https://loup-vaillant.fr/tutorials/earley-parsing/
author: Loup Vaillant
company: independent
date_posted: 2014-12
date_digested: 2026-12-03
---

# Earley Parsing Explained

## What's new to learn

1. **Earley item**: A grammar rule with a progress marker (•) and a start position — `(A → α•βγ, j)` — representing the hypothesis "I'm trying to match rule A, I've matched α, and this instance started at input position j." These items are the fundamental unit of Earley parsing.
2. **State sets as powerset states**: The algorithm maintains one state set S(k) per input position, holding *all simultaneously plausible* Earley items at that position. It tracks every possible parse path in parallel rather than committing to one.
3. **Predict / Scan / Complete**: The three closure operations that build each state set, mapping directly onto ε-closure, BFS step, and completion handling in NFA simulation.

## Prerequisites

- Context-free grammars (CFG) and BNF notation: productions like `A → B C`, nonterminals vs. terminals, derivations.
- Finite automata at a conceptual level: NFA states, ε-transitions, the idea of simulating all reachable states simultaneously (the Thompson/NFA post in this archive is enough).
- Basic dynamic programming intuition: a table where each entry is computed once and reused.

## The core idea

Every production rule in a CFG is secretly a little NFA. Consider `Expr → Term '+' Term`. It has four states, one per position of the dot:

```
Expr → •Term '+' Term      (not started)
Expr → Term•'+' Term       (matched first Term)
Expr → Term '+'•Term       (matched the plus)
Expr → Term '+' Term•      (complete)
```

Earley's insight: run *all* of these mini-NFAs for *all* grammar rules simultaneously, across *all* plausible start positions. Each running instance is an **Earley item** — a triple of (rule, dot position, start position in input). The key invariant is that item `(A → α•β, j)` is in state set S(k) if and only if there exists some parse where:
- Rule A started matching at position j, and
- It has matched α over the span j..k, and
- It still needs to match β to complete.

This is exactly the NFA powerset state: "the set of all automaton states the input could have led to." The difference from a regular NFA is that each rule-instance also carries the *start position* j, because pushing that onto the stack is what a pushdown automaton (PDA) does. Earley items are (NFA state, stack frame) pairs tracked simultaneously across all possible stacks.

The algorithm builds state sets S(0), S(1), ..., S(n) left to right. If the start symbol's completed item appears in S(n), the input is in the language.

## Mechanics

**Initialization.** For each production `Start → γ`, add item `(Start → •γ, 0)` to S(0).

**Three operations** (applied exhaustively until no new items are added):

**1. Predict** — When an item in S(k) is waiting for a nonterminal, spawn new hypotheses:

```
If (A → α•Bβ, j) ∈ S(k)
  For each production  B → γ
    Add (B → •γ, k) to S(k)
```

This is ε-closure: when you reach a state that expects nonterminal B, you simultaneously start every possible way of parsing B from the current position.

**2. Scan** — Advance items that expect a terminal matching the current input character:

```
If (A → α•aβ, j) ∈ S(k)  and  input[k] == a
  Add (A → αa•β, j) to S(k+1)
```

This is the BFS step: consuming one input character advances the dot past the matched terminal.

**3. Complete** — When a rule finishes, advance all items that were waiting for it:

```
If (B → γ•, j) ∈ S(k)                     (B completely matched from j to k)
  For each (A → α•Bβ, i) ∈ S(j)           (items in S(j) that were waiting for B)
    Add (A → αB•β, i) to S(k)
```

This is the PDA pop: completing B from j to k means every caller that pushed "wait for B at j" can now advance. The critical efficiency trick is looking in S(j), not S(k) — the start position of the completed item directly points to the state set where the callers live.

**Worked example.** Parse `1 + 2` with the grammar:

```
Sum  → Sum '+' Num  |  Num
Num  → '0' | '1' | '2' | ...
```

*S(0)*: `(Sum → •Sum '+' Num, 0)`, `(Sum → •Num, 0)`, `(Num → •'1', 0)` (via Predict)

*Scan '1'*: `(Num → '1'•, 0)` advances to S(1).

*S(1)*: Scan gives `(Num → '1'•, 0)`. Complete: `(Num → '1'•, 0)` closes rule Num started at 0 → find callers in S(0): `(Sum → •Num, 0)` → advance to `(Sum → Num•, 0)`. Complete again: `(Sum → Num•, 0)` closes Sum started at 0 → find callers in S(0): `(Sum → •Sum '+' Num, 0)` → advance to `(Sum → Sum•'+' Num, 0)`.

*Scan '+'*: `(Sum → Sum '+'•Num, 0)` advances to S(2). Predict: `(Num → •'2', 2)`.

*Scan '2'*: `(Num → '2'•, 2)` advances to S(3).

*S(3)*: Complete `Num` from 2..3 → advance `(Sum → Sum '+' Num•, 0)`. This is a completed `Sum` from 0..3 → success.

No backtracking. Every path explored exactly once.

## Where it breaks

**Cubic worst case.** For highly ambiguous grammars (like natural-language grammars), S(k) can hold O(n) items, each requiring O(n) completions, giving O(n³) total. This is unavoidable for some grammars — CYK has the same bound.

**Slower than specialized parsers for clean grammars.** Recursive descent and LALR parsers have smaller constants for the grammars they handle. If you know your grammar is LL(1) or LALR(1), use a specialized tool. Earley shines for grammars that are hard to put into those classes.

**Nullable symbols require special handling.** A rule like `A → ε` causes prediction to loop without consuming input. Aycock and Horspool's 2002 paper "Practical Earley Parsing" fixes this cleanly by preprocessing nullable nonterminals before parsing and inserting "predicted completion" items.

**Right-recursion can quadratic-ize simple things.** A grammar like `A → x A | x` can produce many redundant items. Leo (1991) proved that adding a single memo per right-recursive chain recovers O(n) for right-recursive grammars, making Earley O(n) for the full class of unambiguous right-linear grammars.

**Ambiguous parses produce a forest, not a tree.** Earley's algorithm naturally produces a Shared Packed Parse Forest (SPPF) for ambiguous inputs, which is what you want for NLP but surprising if you expected a unique tree.

## Why it works

The deeper principle is **"track the whole reachable set instead of one path."**

Earley's insight sits on a spectrum:

| Problem | Naive approach | Complexity | Tracking insight |
|---|---|---|---|
| Regex matching | Backtracking NFA | O(2^n) | Thompson: track all NFA states → O(n×m) |
| CFG parsing | Backtracking recursive descent | O(k^n) for k ambiguous | Earley: track all (state, start) pairs → O(n³) |
| Reachability in a graph | BFS from one source | O(n) per source = O(n²) | Dijkstra / multi-source BFS |

Earley items are **NFA states augmented with one extra integer**: the stack pointer (the start position j). A pure NFA state is `(rule, dot)`. An Earley item is `(rule, dot, start)`. This one integer converts an NFA into a PDA simulation: start-position j is the implicit stack, and the Complete step is the pop. The algorithm is exactly Thompson's NFA simulation generalized to PDAs. The "tracking all simultaneously active states" insight is identical — only the state space grows from O(states) to O(states × input positions) = O(r × n²) where r is the number of grammar rules.

The DP flavor: the state set S(k) is computed by exhaustive closure (Predict + Complete) followed by one Scan step. Each item `(A → α•β, j)` is added at most once per state set, and state sets are processed left-to-right without backtracking. This guarantees that the total work over all state sets is bounded: O(r × n²) items × O(n) completions per item in the worst case = O(n³). For practical grammars the state sets are small and constant-bounded, giving O(n) or O(n²).

The connection to the archive: the regex NFA post shows "track all active NFA states." Earley's algorithm is the same principle applied to the strictly more powerful class of pushdown automata — a PDA is an NFA with a stack, and an Earley item is an NFA state plus one integer encoding the top of that stack.

## Going deeper

1. **"Practical Earley Parsing" (Aycock & Horspool, 2002)** — Fixes the nullable-symbol bug in the original algorithm and benchmarks Earley against LALR; their modifications are what production implementations (Marpa, nearley.js) actually use. Available at [webhome.cs.uvic.ca](https://webhome.cs.uvic.ca/~nigelh/Publications/PracticalEarleyParsing.pdf).

2. **Marpa parser** — An industrial Earley implementation in C (Perl binding: Marpa::R2) that incorporates Leo's right-recursion optimization and Aycock-Horspool, achieving O(n) for a large class of unambiguous grammars. The [Marpa documentation](https://jeffreykegler.github.io/Marpa-web-site/) explains the algorithm lineage and trade-offs.

3. **CYK (Cocke-Younger-Kasami) algorithm** — An alternative O(n³) CFG recognizer using bottom-up DP on substrings. Where Earley works top-down (predict then scan), CYK fills a triangular DP table bottom-up. CYK requires grammars in Chomsky Normal Form (at most two symbols per right-hand side), making it cleaner to analyze but awkward to use directly. Understanding both gives a full picture of chart parsing.
