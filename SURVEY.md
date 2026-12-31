# Novelty survey: CL-P-ADIC (working name)

Date: 2026-12-31 · Written with the on-demand pitch, [PITCH.md](PITCH.md)
Author: Claude (generated on request) · Orchestrator: "the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com>

## Summary

This is a **metadata survey**: it searched names, descriptions, exported symbols, the dists' system indexes and code-search hits, then read the closest candidates. Name and description matching can miss a feature buried inside a larger library.

**Verdict: novel as a Common Lisp library,** as far as such a survey can tell. No p-adic number type was found in the Quicklisp dist (2026-12-26), in Ultralisp (20261231012000) or in Common Lisp code on GitHub that can be loaded as a library.

- **Closest in features:** FriCAS, a computer algebra system built on Lisp, with lazy p-adic integers and rationals in its own language.
- **Closest as a Common Lisp library:** OlafMerkert/math-utils, on GitHub only. It has p-adic valuations and ultrametric estimates, and no p-adic numbers.
- **Outside Lisp** the field is well served, by SageMath, FLINT, PARI/GP and Magma above all.

The power series survey of the same day missed math-utils. It is corrected there too.

## What was searched

- **Quickdocs and Ultralisp:** padic, p-adic, adic, hensel, teichmuller, valuation, witt, ultrametric, number theory, finite field, galois, rational reconstruction, lifting, local field, modular, residue, pari, flint, nfield, algebraic number. Quickdocs had no relevant hit. Ultralisp's were cl-polynomial (Hensel lifting, for factoring), ratmath (rational approximation) and hyperlattices (valuations of words).
- **Dist indexes:** the system lists of both dists, searched for the same names: none.
- **GitHub code search:** "p-adic" in Common Lisp (27 hits: copies of CLISP's PARI module, and theorem statements in ACL2 and similar files); padic in `.lisp` files (36); hensel in `.lisp` files (302, mostly Maxima); teichmuller in `.lisp` files (1, unrelated); rational-reconstruction (0); "cl-p-adic" (0). Only the first 20 to 40 hits of each were looked at.
- **Web:** one search for a Common Lisp library, and searches for the systems and papers below. No Common Lisp result.
- **GitHub repository search failed** (HTTP 502). This lowers confidence: a repository of this kind with no code-search hit isn't ruled out.

## Closest candidates read

| Candidate | Where and licence | What it has | Overlap |
|---|---|---|---|
| FriCAS, `padic.spad` | github.com/fricas/fricas; modified BSD | ℤ_p and ℚ_p as lazy streams of digits, also with balanced digits; roots of polynomials lifted from simple residues; square roots with a note that there are none yet for p = 2; continued fractions | Large with the relaxed numbers. No tracked precision was found in that file. Used through FriCAS, not ASDF |
| OlafMerkert/math-utils | GitHub, ASDF; no licence file seen; most work in 2016, last commit March 2026; in neither dist | Valuations of rationals at a prime, and of polynomials and series; estimates by the ultrametric inequality; prime fields; Laurent series in 1/X with terms that may refer to earlier ones; elliptic curves | Valuations only |
| CLISP's PARI module | CLISP | Access to PARI's p-adic type | CLISP only, and needs PARI. Seen, not loaded |
| cl-polynomial | Ultralisp; BSD | Factors integer polynomials through finite fields and Hensel lifting | One algorithm, internal to factoring |
| josanvallejo/padics | GitHub; Maxima language | p-adic arithmetic with finite segments (Hensel codes); described by its README as slow | Finite precision only, for Maxima |
| ACL2 files | GitHub | Statements and proofs about p-adic facts | Not a number library. Not read closely |

## Other-language prior art

| System | What it has | How it treats precision | Read |
|---|---|---|---|
| SageMath (GPL) | ℤ_p, ℚ_p, unramified and Eisenstein extensions | Capped relative, capped absolute, fixed modulus, floating point, lattice, relaxed | Factory, tutorial and relaxed sources, in part |
| FLINT (LGPL 3) | `padic`, `qadic`, `padic_radix`, polynomials and matrices | Fixed for each variable with inputs taken as exact, or an error term for each element | Documentation on precision, lifting, exp and log, unramified extensions |
| PARI/GP (GPL) | p-adic type, exp, log, sqrt, `teichmuller`, roots of polynomials, `newtonpoly` | Relative precision carried by each number | Documentation, in part |
| Magma, with Doris's ExactpAdics | Exact numbers refined on demand; polygons, roots, factoring | An approximation and a way to improve it | The paper, as a summary |
| Haskell `padic` 0.1.0.0 (MIT) | Integers modulo p^k, rational reconstruction, square roots | Fixed | Package page |
| Rust `adic` 0.5.2 (MIT or Apache 2.0) | Exact and approximate adic numbers, Hensel roots, roots of unity | Certain digits | Package page |
| Python `pyadic` | Finite fields and p-adic numbers, square roots, log, rational reconstruction, interpolation | Relative digits | README and names of functions |

Caruso's lecture notes sort the ways of following precision into the same families: interval, lazy or relaxed, floating point, and lattices.

## Feasibility check

Six scripts in SBCL 2.7.0; the pitch has the results. In short: the precision rules gave the smallest honest ball in 306 of 306 cases; Hensel's lemma held at 2030 of 2030 starting points; ball arithmetic lost all 20 digits of the Somos 4 sequence after 38 terms, though the inputs determine them; the Hilbert matrix of size 30 kept 46 of 53 2-adic digits where double floats kept none; and the expansion of √3 over ℚ₂ in powers of 2 never gets past the exponent 1.

## Naming check

No system or code named cl-p-adic was found in either dist or by code search. Repository search failed, so a repository of that name isn't ruled out.

## What this changes in the pitch

- Numbers of stated precision come first and relaxed numbers second.
- Precision is tested as well as followed.
- Extensions of ℚ_p, and not fractional exponents, are the way to roots outside ℚ_p.

## Refused sites and failed searches

- **Failed:** GitHub repository search.
- **Refused or stopped by a bot check earlier the same day, left alone:** listed in the survey of [cl-power-series](https://github.com/thephoeron/cl-power-series). FLINT's documentation was read from its repository instead of its site.

## Sources

The papers and systems are listed with their addresses in the pitch. Packages: https://hackage.haskell.org/package/padic, https://docs.rs/crate/adic/latest, https://github.com/GDeLaurentis/pyadic, https://github.com/OlafMerkert/math-utils.
