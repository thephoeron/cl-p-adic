# CL-P-ADIC build plan

This is the implementation plan for [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after Colin approves it, and is built on a draft
pull request opened at its start. The novelty survey is done; see
[SURVEY.md](SURVEY.md). This plan covers 0.1.0. "After 0.1" lists what comes
later.

## Order

The work starts after
[cl-power-series](https://github.com/thephoeron/cl-power-series) 0.2.0 is
released. Each milestone waits for the one before it, and each is one version
and one pull request.

| Milestone | Version |
|---|---|
| M1, fields and balls | 0.0.1 |
| M2, lifting | 0.0.2 |
| M3, exp and log | 0.0.3 |
| M4, relaxed numbers | 0.0.4 |
| M5, benchmark and documentation | 0.0.5 |
| M6, release | 0.1.0 |

## Settled at the approval

- **The start** waits for cl-power-series 0.2.0, so that the shared names are
  settled.
- **The everyday number** is a ball of stated precision. Relaxed numbers are for
  recursion.
- **Lattice precision** comes in 0.5.
- **log p** is an error unless the caller names a value.
- **Extensions** come in the order polygon, unramified, ramified.
- **The name** is `cl-p-adic`, for the system and the package.

No decision is open.

## What would stop the plan

- **In M1:** precision rules that can't be kept inside generic arithmetic
  without a large cost. Balls would then become a layer over plain integers
  modulo p^N.
- **In M4:** a `relaxed-expansion` that needs changes only p-adic numbers want.
  They would be made in cl-power-series, or relaxed numbers would wait.

## M1. Fields and balls

### F1.1 System, packages and conditions

- Add `cl-p-adic.asd`, with Claude as `:author`, Colin as `:maintainer`, the
  MIT licence, the version, and cl-power-series pinned to its 0.2 releases.
- Define the package and the conditions `indistinguishable-from-zero` and
  `outside-domain-of-convergence`.

### F1.2 Tests and continuous integration

- Set up the test system on cl-falsify, and the sb-cover script.
- Add a GitHub Actions workflow on Linux for SBCL, CCL, ECL, ABCL, Clasp, CLISP
  and CMUCL, with only SBCL required to pass and every result visible.

### F1.3 The field

- `p-adic-field`, with its prime, default precision and way of printing.
- Choose the test for primes: a library in Quicklisp if one fits, or our own.
- Make the field and its ring of integers coefficient rings for
  cl-power-series.

### F1.4 Balls

- `p-adic-number` and `p-adic-ball`, built from rationals and from digits.
- Sum, difference, product, quotient and integer powers, with the precision of
  each as the pitch's table states, and Lisp rationals taken as exact.
- Valuation with a second value that says whether it is certain, norm, unit
  part and digits.

### F1.5 Comparison and printing

- `equal-to-precision-p`, and three answers for a comparison: different, equal
  as far as known, equal.
- Printing as digits, as a sum of powers of p, and as unit and valuation.

### F1.6 The precision test

- For random balls and random members of them, the result on the members lies in
  the result on the balls, and no smaller ball holds them all.

## M2. Lifting

### F2.1 Hensel lifting

- `lift-root` for a polynomial and a starting point a with
  v(f(a)) > 2v(f′(a)), by Newton iteration.
- An error that says so when the condition doesn't hold.

### F2.2 Square roots

- Odd p, with the root whose first digit is at most (p − 1)/2.
- p = 2, for units that are 1 modulo 8, with the root that is 1 modulo 4 and one
  digit less than the input has.

### F2.3 Teichmüller representatives

- By Newton iteration, tested as roots of unity that multiply like residues.

### F2.4 Rational reconstruction

- By the extended Euclidean algorithm, with the bound stated.
- Exhaustive tests for small moduli.
- An example that solves a linear system over the rationals by lifting.

## M3. exp and log

### F3.1 exp

- For v(x) > 1/(p − 1), with an error outside it.
- The number of terms and guard digits, with a proof for each in the
  documentation.

### F3.2 log

- For 1 modulo p by the series, and for every unit through its (p − 1)-th
  power.
- For other numbers only when the caller names the value of log p.

### F3.3 Laws

- exp(x + y) = exp x · exp y, and log(exp x) = x.
- exp(log 3) = −3 in ℚ₂, as an example in the documentation.

## M4. Relaxed numbers

### F4.1 Digits that compute themselves

- `relaxed-p-adic` on `relaxed-expansion`, with the carry operator.
- Sum, product and quotient, the product through `relaxed-product` of
  cl-power-series.
- A stated limit on the search for the first nonzero digit.

### F4.2 Recursive definitions

- Numbers defined by an equation in themselves, through `solve-expansion`.
- The causality test from cl-power-series on every operation.

### F4.3 Conversion

- To a ball of any precision and back, with digit by digit tests of agreement.
- Measure where relaxed products pay off, and against Newton iteration.

## M5. Benchmark and documentation

### F5.1 Benchmark

- Products, inverses, square roots, exp and log at 10², 10³ and 10⁴ digits, for
  three primes, and the Hilbert matrix, in Lisp only.
- Reference figures from FLINT, PARI/GP and SageMath, measured outside the
  repository, with links to their sources and instructions in prose.

### F5.2 Documentation

- Quick start, and experiments that a reader can repeat.
- A page on precision, with the Somos 4 example of what following it step by
  step can lose.
- A page on the order of balls, with its Hasse diagram and the chain of ideals.

### F5.3 Coverage

- Branch coverage with sb-cover, and deliberate breaks that the suite must
  catch.

## M6. Release

### F6.1 Release 0.1.0

- Ask for a LispWorks run, and record its result in the README.
- Review the whole library.
- Write the change log and the release notes. Colin makes the tag.

## After 0.1

- **0.2, polygons and roots.** Needs cl-power-series 0.3.
- **0.3, unramified extensions.**
- **0.4, ramified extensions.**
- **0.5, linear algebra and lattice precision.**
- **0.6, factoring over ℚ_p.**
- **Before 1.0.0:** a full code review of the whole library.

[PITCH.md](PITCH.md) has the details. Each release gets its own milestones here
before work on it starts.
