---
title: "Floating-Point Printing and Parsing Can Be Simple And Fast"
source: https://research.swtch.com/fp
author: Russ Cox
company: Google / independent
date_posted: 2026-01-19
date_digested: 2026-12-01
---

# Floating-Point Printing and Parsing Can Be Simple And Fast

## What's new to learn

- **Shortest decimal = interval search**: printing a float's round-trip decimal means finding the decimal string with the fewest significant digits whose value lies in the half-open interval between two adjacent IEEE 754 floats — a minimum-description-length problem, not a formatting problem.
- **Fast unrounded scaling**: most float-to-decimal conversions reduce to a single 64-bit multiply using a precomputed table of *truncated* (not rounded) 128-bit approximations of powers of ten; the truncation is provably safe because its error is smaller than the spacing between adjacent integer decimals at any precision up to 17 digits.
- **Fixed-width printing, shortest-width printing, and decimal parsing all share one core primitive**: `floor(f × 10^p / 2^−e)`, where f is the integer mantissa, e is the binary exponent, and p is the target decimal precision — implemented as a 64-bit multiply by a precomputed table entry.

## Prerequisites

- **IEEE 754 double layout**: 1 sign bit, 11 exponent bits (bias 1023), 52 explicit fraction bits; a normal value is `(1.fraction) × 2^(exponent − 1023)`, making the integer mantissa f a 53-bit number.
- **Unit in the last place (ulp)**: the gap between a float v and its nearest neighbor; for a 53-bit mantissa `ulp(v) = 2^e` where e is v's binary exponent.
- **Why decimal fractions don't terminate in binary**: 0.1 in decimal is `1/10 = 1/(2×5)`, and the factor of 5 means its binary expansion is infinite — so `0.1` in a double is actually `0.1000000000000000055511151231257827...`.

## The core idea

An IEEE 754 double v is a rational number f × 2^e, where f is a 53-bit integer mantissa. Its two neighbors are v− = (f−1) × 2^e and v+ = (f+1) × 2^e. The **interval (v−, v+) contains infinitely many decimal fractions**; we want the one with the fewest significant digits.

This reframes the problem: forget about floating-point, forget about rounding modes. We have an interval of real numbers, and we want the shortest decimal in it. For printing 0.1, the interval contains `0.09999999999999999`, `0.1`, `0.100000000000000006`, and so on. The answer is `"0.1"` because it has just one significant digit and no shorter decimal lies in the interval.

To check whether a P-digit decimal d × 10^−P lands in [v−, v+], we cross-multiply: compare integers. Everything comes down to computing `floor(f × 10^p / 2^−e)`, the scaled integer mantissa. That expression is the workhorse for all three operations:

- **Fixed-width printing** (P decimal places): compute the scaled mantissa, divide off the fractional part, round.
- **Shortest-width printing**: increment P from 1 until the rounded result is uniquely in [v−, v+].
- **Decimal → float parsing**: compute which float's interval contains the given decimal, using the same scaled mantissa in reverse.

## Mechanics

### The precomputed table

The challenge is that f can be up to 2^53 ≈ 9 × 10^15, and 10^p can reach 10^22 for the largest doubles. Their product overflows 64 bits. Naïve implementations use arbitrary-precision integers (Dragon4, 1990), which is correct but slow.

The key observation: we do not need the exact product. We need only `floor(f × 10^p / 2^−e)`, which is a 64-bit integer (the scaled P-digit mantissa). Cox precomputes a table where each entry stores the *top 64 bits* of the 128-bit representation of `10^p / 2^−e`:

```
table[p] = floor(10^p × 2^e / 2^64)   // the high 64 bits of 10^p × 2^e
```

Then the computation is a single 64-bit multiply:

```go
hi, lo := bits.Mul64(f, table[p])
// hi is floor(f × table[p] / 2^64) ≈ floor(f × 10^p × 2^e / 2^64)
// = floor(f × 10^p / 2^-e)  — the scaled mantissa
```

### Why truncation is safe ("fast unrounded scaling")

The name "unrounded" refers to how the table entries are computed: `table[p]` is the *floor* (truncation toward zero) of the true value, not the nearest 64-bit integer. This is deliberate.

Truncating introduces an error of at most 1 in the last bit (ε < 1). When we multiply by f (at most 2^53), the total error in the product is at most f × ε < 2^53. But we divide by 2^64, so the error in the final result is at most 2^53 / 2^64 = 2^−11 — far less than 0.5, meaning the floor operation gives the same result as it would on the exact product.

This is the entire proof. The error from using truncated table entries is smaller than 0.5, so `floor(approximate)` = `floor(exact)` always. No fallback path needed for normal doubles.

For comparison:
- **Dragon4** (1990, Steele & White): arbitrary-precision arithmetic; always correct, ~10× slower.
- **Grisu2/3** (2010, Loitsch): 64-bit table but rounded to nearest; falls back to Dragon4 for 0.6% of values where the rounding creates ambiguity.
- **Ryu** (2018, Adams): 128-bit table (two 64-bit words per entry) with exact arithmetic; no fallback, ~2–3× faster than Dragon4.
- **Cox (2026)**: 64-bit truncated table (half the memory of Ryu); single multiply; no fallback; reportedly faster than Ryu for all three operations.

The unrounded (truncated) approach is what allows the table to be half the size: rounding to nearest would require a correction term to stay within ±0.5, but truncation with proof-of-small-error eliminates that need.

### Shortest-width algorithm

For shortest printing, Cox walks P from 1 upward. At each P:

1. Compute the scaled mantissa `m = floor(f × 10^p / 2^−e)` — one 64-bit multiply.
2. Compute the same for the lower boundary f−: `m_lo = floor((f−1) × 10^p / 2^−e)`.
3. If `m != m_lo` (the decimal boundaries round to different values at precision P), then `m` is unique and we stop.

The maximum P needed is 17 digits for IEEE 754 doubles (Steele & White proved this). In practice, over 95% of doubles are unique at ≤ 15 digits, and the median is around 2–4 significant digits.

### Parsing (decimal → float)

Given the decimal string `"0.1"`, parsing is the inverse: find f and e such that `f × 2^e` is the nearest double to 0.1. The same scaled-mantissa primitive applies: compute `d × 2^e / 10^p` using the same precomputed table inverted, compare against the two nearest doubles, and pick the closer one. Rounding ties go to even (the IEEE 754 default).

### Implementation size

The entire implementation — fixed-width printing, shortest-width printing, and parsing, each with its own specialization — is about 400 lines of Go. The table itself is 326 entries × 8 bytes = 2.6 KB. For comparison, Ryu's C implementation is ~600 lines plus a 5.2 KB table.

## Where it breaks

**Subnormal doubles** (exponent = 0, the leading 1 is 0): the mantissa is not normalized, the ulp is not uniform, and the proof requires special-casing. Cox handles these separately with a small additional code path.

**Decimal precision > 17 digits**: IEEE 754 guarantees that every double has a unique 17-digit decimal representation. If a caller requests P > 17, the algorithm still works but provides digits beyond the float's precision — they are correct arithmetic digits of the value, not meaningful precision.

**Non-default rounding modes**: the IEEE 754 standard allows round-toward-zero, round-toward-+∞, round-toward-−∞. The "shortest round-trip" guarantee only holds under round-to-even (the default). An implementation in an environment with a non-default rounding mode must either reset the mode or use a wider interval.

**Binary-to-decimal ≠ decimal-to-binary uniqueness** at all widths: for some P, `sprint(f × 2^e)` at P digits might not round-trip, but that is by design — fixed-width printing is not intended to be shortest. The shortest algorithm guarantees round-trip; fixed-width does not and need not.

**Extended-precision floats (long double, f128)**: the 64-bit table only covers 64-bit and 32-bit IEEE 754 types. A 128-bit float needs a larger precomputed table and 128-bit multiplications throughout.

## Why it works

### Float printing is a base-conversion problem in disguise

The expression `floor(f × 10^p / 2^−e)` is exactly the classic "multiply-and-shift" technique for dividing by a constant — the same trick every compiler uses when you write `x / 10`: replace it with `x × (2^k / 10) >> k` using a precomputed reciprocal.

Cox's insight is that the same reciprocal-multiplication trick extends to arbitrary powers of 10, stored in a 326-entry table covering all doubles. The 64-bit multiply is the base-conversion in one instruction.

### Shortest decimal = minimum description length

The "shortest round-trip representation" problem is a minimum description length (MDL) problem restricted to decimal codes. The double v sits in an interval (v−, v+), and we want the decimal with the fewest significant digits (smallest "code length" in base 10) that falls in that interval.

This is a constrained version of the **Stern-Brocot tree**: finding the fraction with the smallest denominator in a given rational interval. Here the denominators are restricted to powers of 10, making the search linear (try P = 1, 2, ...) rather than logarithmic, but the structure is the same.

The archive's post on ANS entropy coding (Finite State Entropy, 2026-09-06) uses the same MDL framing for lossless compression: shorter codes for more probable symbols. Here, "most doubles" have short decimal representations because IEEE 754's binary spacing concentrates most doubles in ranges where few decimal digits are needed to uniquely identify them.

### The correctness proof is interval arithmetic

The error-bound argument (`f × ε / 2^64 < 0.5`) is a one-line instance of **interval arithmetic**: the computed result is in [true_value − 0.5, true_value + 0.5], so its floor equals the true floor. This is the same style of reasoning used to certify that Ryu's 128-bit tables give correct results, that FlashAttention's online softmax accumulates correctly, and that the ARIES WAL protocol's LSN ordering gives consistent recovery.

The simplicity of Cox's proof — compared to Ryu's lengthy case analysis across different exponent ranges — comes from using truncation rather than rounding: the error is always non-negative (≤ 0, in absolute terms ≤ 1), so the floor is never wrong in the negative direction.

### Impact: adopted everywhere

Within two months of publication, SQLite adopted the core technique in version 3.52.0 (March 2026). Go itself plans to ship a version in Go 1.27. The CPython community began evaluating it for replacement of `dtoa.c` (a 30-year-old file derived from David Gay's implementation of Dragon4). This rapid adoption is unusual for a numerical algorithm and signals both correctness confidence (the proof is verifiable) and the simplicity of the implementation (400 lines vs. hand-rolled C with 1990s workarounds).

## Going deeper

1. **"Printing Floating-Point Numbers Quickly and Accurately" (Steele & White, 1990)** — the Dragon4 paper; introduces the "free format output" framing and proves that 17 significant digits suffice for IEEE 754 doubles. Available as a PDF in most ACM library access.

2. **"Ryū: Fast Float-to-String Conversion" (Adams, PLDI 2018)** — the first published algorithm to match Dragon4's correctness with no fallback using precomputed 128-bit tables; the predecessor Cox's algorithm directly improves on. https://dl.acm.org/doi/10.1145/3192366.3192369

3. **"Fast Unrounded Scaling: Proof by Ivy" (Cox, 2026)** — the companion post proving Cox's algorithm correct using the Ivy proof assistant; research.swtch.com/fp-proof. Useful if you want to understand how formal verification integrates with numerical algorithms.
