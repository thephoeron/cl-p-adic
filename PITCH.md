# Pitch: CL-P-ADIC (working name) — p-adic numbers that know their own precision, in portable Common Lisp

Date: 2026-12-31 · Status: **approved by Colin on 2026-12-31, with every pick below; pitch only, no code yet; novelty survey done: novel as a Common Lisp library (prior art note: FriCAS has lazy p-adic numbers in its own language, CLISP can reach PARI's through a C library, and math-utils, a Common Lisp library on GitHub only, has p-adic valuations but no p-adic numbers); its own library, not a fold-in**
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## In short

- **What:** ℤ_p and ℚ_p as CLOS types, in two forms: numbers known to a stated precision, and numbers that compute their own digits as far as you ask.
- **Built on:** cl-power-series 0.2, for the self-computing digits and the shared ring protocol. The numbers of stated precision need only Lisp's integers.
- **The point of care:** every result says how many of its digits are right. In a trial, the rule for each operation gave the smallest honest answer in all 306 cases tried.
- **The limit to know:** following precision one operation at a time can still throw digits away. A better method exists and comes later.

## How this idea was chosen

p-adic numbers were a later version of CL-POWER-SERIES, pitched the same day. Colin thinks they deserve a library of their own, as an algebraic data type built on that one, and so do I: what makes p-adic numbers hard is precision, which power series hardly share. No unrelated candidates were generated and the variety rule wasn't applied. The alternatives below are designs within the idea.

Earlier documents: this run searched the earlier pitches and surveys for p-adic, adic, valuation, Hensel, ultrametric, finite field and number theory. Only the power series pitch planned this idea. Nothing else pitched or dropped it.

Open standards: none applies.

## The gap

SageMath, FLINT, PARI/GP, Magma and FriCAS all have p-adic numbers, and Haskell, Rust and Python have packages. In Quicklisp and Ultralisp nothing offers them, as far as a metadata survey can tell. Common Lisp has these pieces:

- **FriCAS** has lazy p-adic integers and rationals, written in its own language and used inside its own system.
- **CLISP's PARI module** reaches PARI's p-adic type, on CLISP only and through a C library.
- **math-utils** (GitHub only, no licence file seen) has valuations of rationals, polynomials and series at a prime, with ultrametric estimates. It has no p-adic numbers.
- **Hensel lifting** exists inside cl-polynomial, for factoring integer polynomials.

## The idea

### 1. A field object and two kinds of number

- **`p-adic-field`:** an instance stands for ℚ_p. It holds the prime, a default precision, and how digits print. It is a coefficient ring in cl-power-series's sense, so polynomials and power series over ℚ_p follow.
- **`p-adic-number`:** the abstract class of its elements, with `valuation`, `unit-part`, `p-adic-norm`, `digit` and `absolute-precision`.
- **`p-adic-ball`:** p^v·u + O(p^N), immutable. It stands for every number that agrees with p^v·u modulo p^N. This is the everyday number.
- **`relaxed-p-adic`:** a number whose digits are computed when asked for and then remembered. Its unit part is a subclass of `relaxed-expansion` from cl-power-series, so it may be defined by an equation in itself.
- **ℤ_p** is the set of numbers with valuation at least 0, tested by `p-adic-integer-p`. It is a ring object too, not another class of number.
- **Exact rationals stay Lisp rationals.** Mixed with a ball, 1/3 counts as exact. So no separate class for exact p-adic numbers is needed, and an exact zero is just 0.

All of these are ordinary CLOS classes, with constructors, predicates, printing and `describe`, and no definer macros. BAPHOMET can add a compatibility layer from outside.

### 2. Precision

A ball has an absolute precision N, and a relative precision N − v, the number of digits known in its unit part. When N ≤ v the ball holds 0, and its valuation is known only to be at least N. So `valuation` also returns whether it is certain.

For x of valuation v known to O(p^N), and y of valuation w known to O(p^M):

| Operation | Precision of the result | What is lost |
|---|---|---|
| x ± y | absolute: min(N, M) | relative digits, when leading digits cancel |
| x·y | absolute: min(N + w, M + v) | nothing beyond the worse of the two relative precisions |
| x / y | absolute: min(N − w, M + v − 2w) | the same; y must not hold 0 |
| xᵉ, e ≥ 1 | relative: N − v + v(e) | nothing; a p-th power gains a digit |
| √x, p odd | relative precision of x | nothing |
| √x, p = 2 | one digit less than x | one digit |
| exp x, log x | absolute: N, where the series converges | nothing |

The power rule has one exception. For p = 2, one known digit and an even exponent, one more digit is gained than the table says.

In the trial I took 306 sums, products and quotients of balls for p = 2, 3 and 5, and compared each result with the set of all values of the operation, to three digits further. Each time the rule gave the smallest ball that holds that set.

**A chain of operations is another matter.** Each step is as good as it can be, and the whole can still be poor, because the errors of one step are treated as unrelated to those of another. The Somos 4 sequence shows it, with uₙ₊₄ = (uₙ₊₁uₙ₊₃ + uₙ₊₂²)/uₙ starting from 1, 1, 1, 3 in ℤ₂ with 20 digits each:

| Term | Absolute precision that ball arithmetic keeps | Absolute precision the inputs determine, at least |
|---|---|---|
| 4 | 20 | 20 |
| 9 | 18 | 20 |
| 19 | 7 | 20 |
| 34 | 3 | 20 |
| 39 | none: the divisor may be 0 | 20 |

The right column holds because every term is a polynomial in the starting values and their inverses, by the Laurent phenomenon. Changing the starting values by seven different multiples of 2²⁰ never moved a digit below the twentieth in 60 terms.

Caruso, Roe and Vaccon's answer is to follow one precision for all the numbers of a computation together, as a lattice in ℚ_pⁿ, moved by the derivative of each step. That needs matrices and costs more, so it is planned for 0.5. Until then the documentation shows this example, and the exact or relaxed way round it.

**Comparison** has three answers: different, equal as far as known, and, for exact values only, equal. `equal-to-precision-p` says up to which digit. Dividing by a ball that holds 0 signals `indistinguishable-from-zero`.

### 3. Relaxed numbers

ℤ_p is ℤ[[z]]/(z − p). So a power series over the integers becomes a p-adic integer through one operator, which turns each coefficient into a digit and carries the rest upward, the way the computation already runs. Equations that define a series by itself carry over:

- In ℤ₇, √2 = 3 + 7w with w = 1 + 7(w + w²). Each digit of w needs only earlier ones.
- On the trial copy of the modernized SERIES, that equation gave the digits 3 1 2 6 1 2 1 2 4 …, right modulo 7²⁰⁰.

What they are for is equations whose needed precision isn't known in advance. They aren't for speed:

| Digits of √2 in ℤ₇ | Relaxed, naive product | Newton iteration on a ball |
|---|---|---|
| 100 | 0.1 ms | 0.002 ms |
| 1000 | 1.6 ms | 0.017 ms |
| 4000 | 24 ms | 0.18 ms |

Newton iteration is about 50 to 130 times faster here, because it works on whole bignums and relaxed numbers on single digits. Faster relaxed products narrow the gap for long expansions. I haven't measured by how much. So balls are the default and relaxed numbers are the choice for recursion.

Zero can't be decided for a relaxed number. Dividing by one searches for a nonzero digit up to a stated limit, then signals an error.

### 4. Lifting: roots, roots of unity, rationals

- **Hensel lifting:** `lift-root` takes a polynomial f and a starting point a with v(f(a)) > 2v(f′(a)), and returns the one root near a. This is wider than simple roots modulo p. In the trial 2030 random starting points met the condition, 126 of them with p dividing f′(a), and Newton iteration always reached a root, at the predicted distance.
- **Square roots, p odd:** the valuation must be even and the unit part a square modulo p.
- **Square roots, p = 2:** the valuation must be even and the unit part 1 modulo 8. That needs three known digits. The result has one digit less: 17 and 17 + 2²⁰ have roots that differ at digit 19.
- **Which root:** for odd p the one whose first digit is at most (p − 1)/2, and for p = 2 the one that is 1 modulo 4. The other is its negative.
- **Teichmüller representatives:** ω(a) is the (p − 1)-th root of unity congruent to a modulo p. In ℤ₇, ω(2) has digits 2 4 6 3 0 2 6 2 …. They multiply like residues and don't add like them: ω(1) + ω(1) isn't ω(2).
- **Rational reconstruction:** from x modulo p^N, the fraction r/s with |r| and s at most √(p^N/2), by the extended Euclidean algorithm. It returns nothing when there is none. In the trial every fraction within the bound came back from its residue modulo 5⁵.

### 5. exp and log

- **exp x** converges exactly when v(x) > 1/(p − 1): v(x) ≥ 1 for odd p, and v(x) ≥ 2 for p = 2. At v(x) = 1 for p = 2 the terms don't tend to 0. The valuations of 2ⁱ/i! come back to 1 at every power of 2.
- **log x** converges by its series when x is 1 modulo p, for every p.
- **They are inverse only where exp converges.** For p = 2, log(−1) = 0, so exp(log 3) is −3.
- **Extending log:** to every unit, through log(x) = log(x^(p−1))/(p − 1). To all of ℚ_p it needs a choice of log p. My pick is to signal an error unless the caller names one, and to offer Iwasawa's choice, log p = 0.

Outside its domain each function signals `outside-domain-of-convergence`. It never returns a partial sum.

### 6. Valuations of roots, from the polygon

The Newton polygon of a polynomial over ℚ_p gives the valuations of all its roots in an algebraic closure, with multiplicities. For x⁴ + 3x³ + 5x² + 75x + 50 over ℚ₅ it gives three roots of valuation 2/3 and one of valuation 0, without computing any of them.

**The polygon is shared with cl-power-series. Its branch solver isn't.** The solver expands a root in fractional powers of x, one exponent after another. That works over K((x)) in characteristic 0. Over ℚ_p it can fail to get anywhere. The root √3 over ℚ₂, expanded in powers of 2, begins

√3 = 1 + 2^(1/2) + 2^(3/4) + 2^(7/8) + 2^(15/16) + …

The exponents are 1 − 2⁻ᵏ, for every k. To see it, let Sₖ be the sum of the terms up to that exponent. Since 2(1 − 2⁻ʲ) = 1 + (1 − 2⁻⁽ʲ⁻¹⁾), squaring gives a number Sₖ² − 3 of valuation 2 − 2⁻ᵏ, and the next exponent is half of that. I also computed the first nine terms exactly. The exponents pile up below 1, so listing them in order never gets past 1, although more terms are needed after that. Wang and Yuan (preprint, October 2026) prove that the exponents of a number algebraic over ℚ_p have order type finite, ω or ω^ω. By that theorem this one is ω^ω. This is why a library for ℚ_p needs extension fields where the power series solver needs only fractional exponents.

So here the polygon does its three useful jobs: valuations of roots, splitting a polynomial by slope before lifting, and Eisenstein's criterion as one straight edge.

**With coefficients known only in part,** a vertex may be uncertain. If the coefficient 75 is known only as O(5²), the polygon above doesn't change, since anything that high lies above it. As O(5) it could change. So the polygon takes lower bounds for uncertain coefficients and signals `undetermined-polygon` when they matter.

### 7. The order on balls

Two balls are nested or disjoint. Under inclusion, with the empty set at the bottom, they form a lattice: the meet of two is their intersection, and the join is the smallest ball that holds both.

```
                 ℤ₂
            /          \
        0+2ℤ₂          1+2ℤ₂
       /     \        /     \
   0+4ℤ₂  2+4ℤ₂    1+4ℤ₂  3+4ℤ₂
     :       :       :       :
      \       \     /       /
                 ∅
```

Knowing one more digit is one step down. This is the order in which precision grows, so it is where a Hasse diagram earns its place in the documentation, beside the chain ℤ_p ⊃ pℤ_p ⊃ p²ℤ_p ⊃ … of ideals. The lattice isn't modular: 0+4ℤ₂ lies inside 0+2ℤ₂, and both have the same join and the same meet with 1+2ℤ₂. The trial confirmed lattice and failure of modularity for ℤ₂ to depth 3 and ℤ₃ to depth 2.

"Lattice precision" in part 2 is the other meaning of the word, a ℤ_p-module in ℚ_pⁿ.

## What it needs from cl-power-series

| Part here | Needs | From version |
|---|---|---|
| Balls, precision, lifting, exp, log, reconstruction | Nothing but integers. It shares the ring protocol, so that names agree | 0.2 for the protocol |
| Relaxed numbers | `relaxed-expansion` and `solve-expansion`, with the check for ill-founded definitions | 0.2, or a slow version on the kernel, 0.1 |
| Relaxed numbers with fast products | The relaxed product over ℤ, giving each coefficient before carries | 0.2 |
| Polygons | `newton-polygon` over the valuation protocol, with lower bounds allowed | 0.3 |

**Could it start on the kernel alone?** Yes. The trial ran that way: carries, a delay and a naive product on the changed SERIES. But the shared names come with cl-power-series 0.2, and starting before that means renaming later. The half with stated precision could start at once, since it depends on nothing.

## Out of scope for 0.1

- Extensions of ℚ_p, and so roots that aren't in ℚ_p.
- Factoring polynomials over ℚ_p.
- Lattice precision.
- Matrices, beyond examples in the documentation.
- p-adic gamma and L-functions, and p-adic integration.

## Who benefits

- **Number theory in Lisp:** local solvability of equations, valuations, roots in ℚ_p. Point counting on curves over finite fields needs the unramified extensions of 0.3.
- **Exact linear algebra:** solve modulo p, lift, and reconstruct the rational answer, so that no huge fractions arise on the way.
- **Factoring over ℚ:** the usual method factors modulo p and lifts.
- **Divisions by p in characteristic p:** lift the problem to ℤ_p, divide there, and reduce.
- **Computations where rounding ruins real numbers.** Inverting the n × n Hilbert matrix, whose inverse has integer entries:

  | n | Correct bits in double floats, worst entry | Correct 2-adic digits of 53, worst entry |
  |---|---|---|
  | 8 | 26.9 | 53 |
  | 12 | 3.9 | 50 |
  | 14 | 0 | 48 |
  | 30 | 0 | 46 |

  The digits kept are 2-adic ones. They recover an integer smaller than 2^k once k digits are known, and say nothing about the size of a real number that isn't rational.

**What I don't claim:** measurements aren't p-adic, so this doesn't replace floats in physics or statistics. I found no concrete use in Colin's quantum libraries. For hyperlattices there is one thing to show, the lattice of balls above, as an example with no dependency.

## Portability

- Portable CL, with cl-power-series as the only dependency beyond what it brings. No C sources, no CFFI and no CL-GNRM.
- CI on the usual seven Lisps, where only SBCL has to pass, and a LispWorks run asked for at 0.1.0.
- Every operation is bignum arithmetic modulo p^N, so speed depends on each Lisp's bignums. That gets measured.
- **Primes:** the field checks that p is prime. The test, and whether a Quicklisp library fits, is decided in M1.
- Strict SemVer 2, MIT licence, a docstring on every definition.

## Tests

In cl-falsify, with seeded trials for the laws:

- **Precision:** for random balls and random members of them, the result of an operation on the members lies in the result on the balls, and no smaller ball holds them all.
- **Ring laws** modulo p^N, against ordinary integer arithmetic.
- **Lifting:** results multiplied or substituted back. For p = 2, every odd residue modulo 1024 checked for having a root.
- **exp and log:** exp(x + y) = exp x · exp y, log(exp x) = x, and errors at the edge of the domain for p = 2 and p = 3.
- **Teichmüller representatives:** ω(ab) = ω(a)ω(b), and ω(a)^(p−1) = 1.
- **Reconstruction:** every fraction within the bound for small p^N.
- **Agreement** of relaxed numbers with balls, digit by digit.
- **Causality** of every relaxed operation, with the test from cl-power-series.
- Branch coverage with sb-cover, and deliberate breaks that the suite must catch.

## Benchmark

In the repository, Lisp only: products, inverses, square roots, exp and log at 10², 10³ and 10⁴ digits, for p = 2, 7 and a prime near 2⁶²; relaxed products at the same sizes; and the Hilbert matrix. Beside our figures stand those of FLINT, PARI/GP and SageMath, measured on the same machine outside the repository, with links to their sources and instructions in prose. FLINT is written in C and will be faster.

## Premises checked

| Premise | From | Result |
|---|---|---|
| p-adic numbers deserve their own library | Colin | Agreed: precision, lifting and extensions are most of the work, and power series need none of them |
| They can be an algebraic data type built on cl-power-series | Colin | Verified for relaxed numbers. Partly for numbers of stated precision, which share the protocol and need no series |
| The polygon solver serves both libraries | Claude, earlier in the chat | Corrected: the polygon does. The expansion of branches doesn't work over ℚ_p |
| Relaxed digits should come first, being nearest to Newton's idea | Claude, in the first design | Corrected: numbers of stated precision are the everyday type, and far faster |
| Nothing in Common Lisp has p-adic valuations | Claude, in the power series survey | Corrected: math-utils does |
| Square roots work the same way for every p | Nobody; checked | False for p = 2 |

## Implementation plan

The implementation plan is in [BUILD-PLAN.md](BUILD-PLAN.md), as milestones, the features in each and the tasks in each feature. It starts after cl-power-series 0.2.0, and each milestone waits for the maintainer's approval.

### Roadmap after 0.1

- **0.2, polygons and roots:** valuations of roots, all roots in ℚ_p of a polynomial, splitting by slope. Needs cl-power-series 0.3.
- **0.3, unramified extensions:** ℚ_q as ℚ_p[X]/(f) with f irreducible modulo p; Frobenius, trace, norm, Teichmüller representatives.
- **0.4, ramified extensions:** Eisenstein polynomials, then an unramified step followed by a ramified one, which reaches every finite extension; fractional valuations.
- **0.5, linear algebra and lattice precision:** solving, determinants and Smith form with pivots of least valuation; one precision followed through a whole computation.
- **0.6, factoring over ℚ_p:** by the Montes algorithm or a later form of it.
- **Later:** move general linear algebra to the EigenLisp standard libraries.
- **Before 1.0.0:** a full code review of the whole library, then the exported interface is frozen.

## Questions, all settled with my picks on 2026-12-31

1. **When to start.** After cl-power-series 0.2.0 (my pick, so the shared names are settled), or start now with M1 to M3, which depend on nothing, and rename where needed later.
2. **The everyday number.** Balls of stated precision, with relaxed numbers for recursion (my pick), or relaxed numbers as the default.
3. **Lattice precision.** Later, in 0.5 (my pick), or from the start. From the start makes the first version much larger.
4. **log p.** An error unless the caller names a choice (my pick), or Iwasawa's log p = 0 as the default, which is what PARI/GP does.
5. **Order of extensions.** Polygon, then unramified, then ramified (my pick), or extensions first.
6. **Name.** `cl-p-adic` (my pick), `cl-padic`, or one of yours.

## Alternatives considered

Ranked by novelty, the gap filled, usefulness and fit:

1. **Balls and relaxed numbers, on cl-power-series:** this pitch.
2. **Balls alone, with no dependency:** the most use for the least work, and available soonest. It loses recursive definitions, and the link that motivates the library.
3. **Refinement on demand,** as Doris's ExactpAdics does in Magma: each number keeps an approximation and a way to improve it, by more digits at a time. It is exact like the relaxed form and may be faster, since it works on whole integers. It can be added later as a third class, and is the strongest rival to M4.
4. **A version of cl-power-series:** the earlier plan, set aside for the reasons above.
5. **Floating-point p-adic numbers,** with a fixed number of digits and no error term: the fastest and simplest, but the results carry no guarantee.
6. **A binding to FLINT or PARI:** the fastest and most complete, but not portable Lisp.

## Prior art

Full list in [SURVEY.md](SURVEY.md). The closest:

- **SageMath** (GPL): the widest choice. Capped relative, capped absolute, fixed modulus, floating point, lattice and relaxed types, each a parent of its own, with extensions. The model for the scope.
- **FLINT** (LGPL): two implementations. `padic` keeps a precision for each variable and treats inputs as exact. `padic_radix` follows an error term, as the balls here do. Unramified extensions, no ramified ones.
- **PARI/GP** (GPL): a p-adic type with exp, log, square roots, Teichmüller representatives, roots of polynomials and Newton polygons.
- **FriCAS** (modified BSD): lazy digits, also balanced ones, with roots lifted from simple residues. Its square root has no case for p = 2.
- **ExactpAdics** (Magma): exact numbers refined on demand.
- **Smaller ones:** Haskell's `padic`, Rust's `adic`, Python's `pyadic`.

**What would be new in Common Lisp:** p-adic numbers in the dists at all; precision that is followed and tested for being the smallest honest one; self-computing p-adic numbers under the same class as power series.

## Fold-in verdict

Its own library. cl-power-series would be the only home for it, and precision, lifting and extensions are better kept apart from it. The seven existing libraries do no algebra. It uses cl-falsify for its tests.

## Uncertainties

- **Prior art was read, not run.** Statements about SageMath, FLINT and FriCAS come from their sources or documentation in part, and those about PARI/GP and the smaller packages from their documentation.
- **arXiv and published versions:** Caruso's lecture notes appeared in *Les cours du CIRM* 5 (2017). I read parts of the arXiv version and didn't compare. The same holds for "Tracking p-adic precision", and for the ZpL paper, whose published version I only know by its venue. Whether Doris's text was published isn't determined. Wang and Yuan's is a preprint from October 2026, read as a tool's summary, and no published version was looked for.
- **The √3 expansion:** the argument for its exponents is mine, checked against nine exact terms. The order type ω^ω rests on Wang and Yuan's theorem, which I know only from a summary.
- **From memory:** the bound for rational reconstruction, beyond the exhaustive check at 5⁵; that two-step towers reach every finite extension; what the Montes algorithm does; Eisenstein's criterion as a polygon; the precision of xᵉ is proved in FLINT's documentation, which I read, and wasn't tried.
- **Timings** are single or triple runs on a shared cloud machine, in SBCL 2.7.0 only. The relaxed times use the naive product on the trial copy of SERIES, which isn't the kernel that would be written.
- **The Hilbert comparison** uses my own elimination in both columns, with pivots of largest size and of least valuation.
- **The name** has no hit in either dist or in code search. GitHub's repository search failed, so a repository of that name isn't ruled out.

## Trial

Six throwaway scripts in SBCL 2.7.0, kept in the run's notes and in no repository: precision, roots, exp, log, Teichmüller representatives and reconstruction; the Hilbert matrix; √3 over ℚ₂; Somos 4; a relaxed square root on the changed SERIES; Hensel's lemma, the lattice of balls and polygons with uncertain coefficients. An earlier script for the power series pitch checked every inverse of a unit below 200 for six primes.

## Sources

Read in the parts used:

- X. Caruso, "Computations with p-adic numbers", Les cours du CIRM 5 (2017), in the arXiv version: https://arxiv.org/abs/1701.06794 and https://doi.org/10.5802/ccirm.25
- X. Caruso, D. Roe and T. Vaccon, "Tracking p-adic precision", LMS J. Computation and Mathematics 17A (2014) 274–294: https://arxiv.org/abs/1402.7142
- X. Caruso, D. Roe and T. Vaccon, "ZpL: a p-adic precision package", ISSAC 2018: https://arxiv.org/abs/1802.08532
- FLINT's documentation on p-adic numbers: precision, Hensel lifting, exp and log, unramified extensions: https://github.com/flintlib/flint
- SageMath's p-adic factory, tutorial and relaxed types: https://github.com/sagemath/sage
- FriCAS's `padic.spad`: https://github.com/fricas/fricas
- K. S. Kedlaya, "Power series and p-adic algebraic closures", J. Number Theory 89 (2001) 324–339, in arXiv version 2, introduction and definitions: https://arxiv.org/abs/math/9906030

Read as a tool's summary:

- S. Wang and Y. Yuan, "The order types of the supports of p-adic algebraic Hahn series", preprint: https://arxiv.org/abs/2610.13014
- C. Doris, "ExactpAdics: an exact representation of p-adic numbers": https://arxiv.org/abs/1805.09794
- J. Berthomieu, J. van der Hoeven and G. Lecerf, "Relaxed algorithms for p-adic numbers", J. Théorie des Nombres de Bordeaux 23 (2011) 541–577

Citation checked, text not read:

- A. Poteaux and M. Weimann, "Local polynomial factorisation: improving the Montes algorithm", ISSAC 2022: https://doi.org/10.1145/3476446.3535487
