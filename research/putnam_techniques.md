# What the easier Putnam problems actually need

A count of the techniques and background facts behind every A1, A2, B1 and B2 from two stretches of the Putnam: 1985 to 2000 and 2006 to 2025. That is 144 problems.

## How this was counted

- Each problem was read against its first official solution and given one **main move** (the idea that cracks it) and up to two **supporting moves**.
- Sources: the Kedlaya, Poonen and Vakil book for 1985 to 2000, and Kiran Kedlaya's archive for 2006 to 2025.
- The per-problem tables are in [`data/`](data/). They contain spoilers.

**Limits.** Each problem was classified once, by judgement, with no second check. About 15 of the 2006 to 2025 rows rest partly on memory of the problem, because the solution text extracted badly. 2001 to 2005 is not covered. Treat the counts as a guide to the order of things, not as exact figures.

## Main findings

1. **Contradiction, induction and construction are scaffolding.** They are rarely the idea that cracks a problem, but they hold up a large share of proofs. Induction is the main move in 3 problems and is used in 21. They have to be automatic.
2. **The ideas that crack problems are school-level.** Substitution and symmetry, factoring identities, and rough estimates lead the count.
3. **Modular arithmetic matters now.** It was never the main move in 1985 to 2000. In 2006 to 2025 it is the main move in 10 of 80 problems, 8 of them an A1 or B1.
4. **Named inequalities are rare.** Cauchy-Schwarz appears in about 3 of the 144 problems. AM-GM appears a few more times.
5. **Recent papers ask for more proof and less calculation.** Direct computation fell from 12 of 64 problems to 6 of 80.
6. **Pigeonhole, extremal arguments and linear algebra are uncommon** at this level: main move in 5, 3 and 2 problems.

## Counts

"Main" is the number of problems where the technique is the main move. "Used" also counts the problems where it supports.

| Technique | Main, 1985–2000 | Main, 2006–2025 | Main, total | Used, total |
|---|---|---|---|---|
| Symmetry and substitution | 8 | 10 | 18 | 36 |
| Explicit construction | 5 | 5 | 10 | 33 |
| Bounding and limits | 6 | 10 | 16 | 29 |
| Direct computation | 12 | 6 | 18 | 27 |
| Factoring and identities | 8 | 6 | 14 | 25 |
| Modular arithmetic and parity | 0 | 10 | 10 | 22 |
| Induction | 1 | 2 | 3 | 21 |
| Small cases | 4 | 2 | 6 | 16 |
| Contradiction | 2 | 5 | 7 | 15 |
| Inequalities | 2 | 5 | 7 | 13 |
| Telescoping and recursion | 1 | 5 | 6 | 11 |
| Invariants | 3 | 3 | 6 | 8 |
| Extremal principle | 1 | 2 | 3 | 8 |
| Polynomial roots | 1 | 3 | 4 | 7 |
| Pigeonhole | 4 | 1 | 5 | 6 |
| Bijection and double counting | 1 | 2 | 3 | 6 |
| Linear algebra | 0 | 2 | 2 | 6 |
| Other one-off labels | 5 | 1 | 6 | |

### A1 and B1 against A2 and B2, 2006 to 2025

| Main move | A1 + B1 | A2 + B2 |
|---|---|---|
| Modular arithmetic | 8 | 2 |
| Explicit construction | 5 | 0 |
| Direct computation | 5 | 1 |
| Symmetry and substitution | 4 | 6 |
| Bounding and limits | 3 | 7 |
| Factoring | 3 | 3 |
| Contradiction | 2 | 3 |
| Telescoping | 1 | 4 |
| Inequalities | 1 | 4 |

A1 and B1 lean on modular arithmetic, construction and computation. A2 and B2 shift to estimates, telescoping and inequalities.

### Topics

| Topic | 1985–2000 | 2006–2025 |
|---|---|---|
| Number theory | 9 | 18 |
| Calculus and real analysis | 11 | 16 |
| Geometry | 13 | 10 |
| Algebra and polynomials | 11 | 10 |
| Combinatorics | 7 | 10 |
| Sequences and series | 6 | 6 |
| Everything else | 7 | 10 |

## Background facts worth relearning

From 2006 to 2025, by number of problems that need each group:

| Facts | Problems |
|---|---|
| Derivative rules; sign of the derivative gives monotone | 12 |
| Triangle and circle geometry: circumcentre, centroid, similar triangles | 10 |
| Classic factorizations: difference of squares, $x^n - y^n$, $(x+1)(y+1)$, $x^3+y^3+z^3-3xyz$ | 9 |
| Prime factorization and divisors | 9 |
| Basic integrals and the fundamental theorem of calculus | 8 |
| Polynomial facts: factor theorem, degree, conjugate roots | 8 |
| Parity and squares mod 3, 4, 5, 8 | 7 |
| Coordinate geometry; factorial and binomial facts; well-ordering and descent | 6 each |
| Determinants; squeeze and Riemann sums; standard limits; sum formulas; recurrences | 5 each |
| AM-GM; IVT, MVT and Rolle; Cauchy-Schwarz and the triangle inequality; Euler, CRT and orders | 4 each |

The 1985 to 2000 list agrees: difference of squares, the product and chain rules, geometric series and basic area formulas come first. No single theorem dominates. Fluency in calculus basics and algebraic identities matters more than any named result.

## Study order

Built from the counts, weighted toward the recent papers.

**Tier 1: proof scaffolding.** Needed in most proofs, whatever the topic.
1. Contradiction
2. Induction, including strong induction and "guess the pattern, then induct"
3. Construction, and the two-part proof: show a bound, then show it is attained
4. Small cases

**Tier 2: the ideas that crack problems.**

5. Factoring and identities
6. Symmetry and substitution
7. Modular arithmetic and parity
8. Bounding and limits, with the calculus basics it rests on

**Tier 3: regular but less frequent.**

9. Telescoping and recursion
10. Inequalities, mostly AM-GM
11. Invariants
12. Polynomial roots

**Tier 4: uncommon at this level.**

13. Extremal principle
14. Pigeonhole
15. Bijection and double counting
16. Linear algebra

The technique folders keep their old numbers for now. Those numbers were a guess made before this count.
