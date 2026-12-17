> **Spoilers.** This table says how each problem is solved. Do not read it before attempting the problems.

# Putnam 1985-2000, A1/A2/B1/B2: technique classification

Source: Kedlaya, Poonen, Vakil, *The William Lowell Putnam Mathematical Competition 1985-2000*. Each row classifies the FIRST solution printed in the book. "(new)" marks a label outside the fixed technique list; "direct computation" means set-up-and-calculate with no real trick.

| Problem | Topic | Primary technique | Secondary | Background facts | How the technique is used |
|---|---|---|---|---|---|
| 1985 A1 | combinatorics | bijection/double counting | - | multiplication principle (independent choices); Venn-diagram regions | Each of 10 elements independently lands in one of 6 allowed Venn regions: 6^10. |
| 1985 A2 | geometry | inequalities | direct computation | similar triangles: area scales as square of ratio; Cauchy-Schwarz / QM-AM (sum of squares minimal when equal) | Leftover triangles have areas a_i^2; minimise sum of squares with fixed sum. |
| 1985 B1 | algebra/polynomials | explicit construction | polynomial roots; case analysis (new) | roots of x^5+ax^r (binomials have repeated or nonreal roots); expanding x(x^2-1)(x^2-4) | Rule out 1 or 2 terms by root structure, then exhibit -2..2 with 3 terms. |
| 1985 B2 | algebra/polynomials | small cases/pattern spotting | induction | product rule; a polynomial is fixed by its derivative and one value | Compute first few f_n, guess x(x+n)^(n-1), verify by induction. |
| 1986 A1 | calculus/real analysis | direct computation | factoring and algebraic identities | factor quadratic in x^2; sign of derivative gives monotonicity; max on closed interval at endpoints | Factor constraint to get two intervals; f increasing there, so check endpoints. |
| 1986 A2 | number theory | factoring and algebraic identities | modular arithmetic; bounding and limits | x^n - y^n divisible by x - y; floor definition; powers of 3 mod 10 cycle with period 4 | Subtract 3^200 to make the quotient an exact integer, then reduce mod 10. |
| 1986 B1 | geometry | direct computation | - | area of rectangle and triangle; radius to apex | Write triangle altitude as 1 - h/2, equate areas, solve linear equation. |
| 1986 B2 | algebra/polynomials | factoring and algebraic identities | case analysis (new); symmetry and substitution | difference of squares; zero-product property | Subtract equations pairwise; each difference factors; cases on which factors vanish. |
| 1987 A1 | algebra/polynomials | symmetry and substitution | - | complex numbers: real and imaginary parts, 1/z = conj(z)/|z|^2, expansions of z^2, z^3 | Set z = x+iy; A,B and C,D are real/imaginary parts of equivalent equations. |
| 1987 A2 | number theory | bounding and limits | - | there are 9*10^(r-1) integers with r digits; crude power-of-10 estimates | Count total digits g(m) and sandwich 10^1987 between g(1983) and g(1984). |
| 1987 B1 | calculus/real analysis | symmetry and substitution | - | reflection substitution x -> a+b-x in a definite integral | Substitute x = 6-y, add the two forms, integrand becomes 1. |
| 1987 B2 | combinatorics | induction | telescoping and recursion; factoring and algebraic identities | Pascal's rule; factorial formula for binomial coefficients | Induct on s using Pascal's rule to split into two smaller sums. |
| 1988 A1 | geometry | direct computation | symmetry and substitution | graphing regions with absolute values; area of polygons | Sketch the region using symmetry in both axes and add up areas. |
| 1988 A2 | calculus/real analysis | reduce to a first-order ODE (new) | - | product rule; first-order linear ODE has a solution (separation of variables / existence theorem) | Wrong rule becomes g'/g = f'/(f'-f); solvable away from x=1/2. |
| 1988 B1 | number theory | factoring and algebraic identities | explicit construction | xy+x+y+1 = (x+1)(y+1) | Set z=1; expression factors as (x+1)(y+1), so take x=a-1, y=b-1. |
| 1988 B2 | algebra/polynomials | inequalities | case analysis (new) | completing the square; squaring nonnegative inequalities | Split on y<=1 and on x versus y-1/2; each case is a one-line estimate. |
| 1989 A1 | number theory | factoring and algebraic identities | contradiction | geometric series sum; difference of squares; Euclid's lemma (prime dividing a product) | 99N = (10^k+1)(10^k-1); a prime N must divide one factor, impossible for k>2. |
| 1989 A2 | calculus/real analysis | direct computation | symmetry and substitution | iterated integrals over a split region; u-substitution | Split rectangle along ay=bx where the max switches; each half integrates by u-sub. |
| 1989 B1 | probability | direct computation | symmetry and substitution | distance formula; parabola = equidistant from point and line; area by integration | Region is eight symmetric pieces under a parabola; integrate one piece. |
| 1989 B2 | other (abstract algebra) | pigeonhole | explicit construction | group axioms; cancellation laws | Finitely many powers force a^m = a^n; cancel to build identity and inverses. |
| 1990 A1 | sequences/series | small cases/pattern spotting | induction | factorials and powers of 2; strong induction on a recurrence | Guess n! + 2^n from the listed terms, then verify the recurrence by induction. |
| 1990 A2 | calculus/real analysis | bounding and limits | explicit construction | cube-root differences tend to 0 (MVT or a^3-b^3 factorisation or binomial expansion); density/mesh argument | Consecutive cube-root gaps shrink to 0, so differences form an arbitrarily fine mesh. |
| 1990 B1 | calculus/real analysis | differentiate the given relation (new) | factoring and algebraic identities | Fundamental Theorem of Calculus; f' = f implies f = Ce^x; perfect square | Differentiate both sides; get (f - f')^2 = 0, so f = Ce^x. |
| 1990 B2 | sequences/series | small cases/pattern spotting | induction; bounding and limits | ratio test; x^n -> 0 for |x|<1 | Compute S_1, S_2, guess closed product for S_n, induct, show product tends to 0. |
| 1991 A1 | geometry | direct computation | - | rotation about a point; quarter-circle area; Pythagoras | Track the point through four rotations; add triangles and quarter circles. |
| 1991 A2 | linear algebra | factoring and algebraic identities | linear algebra | matrices do not commute; invertible M and MX=0 force X=0 | (A^2+B^2)(A-B) = 0 with A-B nonzero, so A^2+B^2 is singular. |
| 1991 B1 | number theory | invariants/monovariants | modular arithmetic; bounding and limits | consecutive squares differ by 2r+1; parity | Non-square stays non-square: next term lies between r^2 and (r+2)^2, wrong parity for (r+1)^2. |
| 1991 B2 | functional equations | differentiate the given relation (new) | symmetry and substitution; invariants/monovariants | chain rule; zero derivative implies constant; sin/cos addition formulas as the model | Differentiate in y, set y=0; then f^2+g^2 has zero derivative. |
| 1992 A1 | functional equations | symmetry and substitution | induction | involution is a bijection; induction in both directions on integers | Apply f to (ii) and use (i): f(n+2) = f(n) - 2; induct both ways. |
| 1992 A2 | calculus/real analysis | recognise an exact derivative (new) | factoring and algebraic identities | generalised binomial coefficient; derivative of a product (logarithmic derivative); FTC | Integrand is exactly the derivative of (y+1)...(y+1992)/1992!. |
| 1992 B1 | combinatorics | extremal principle | explicit construction | ordering real numbers; lower bound plus matching example | Sort S; chain x1+x2 < ... < x1+xn < ... < x(n-1)+xn gives 2n-3; {1..n} attains it. |
| 1992 B2 | algebra/polynomials | factoring and algebraic identities | - | 1+x+x^2+x^3 = (1+x)(1+x^2); binomial theorem; coefficient of a product | Factor the base, expand both binomials, read off coefficient of x^k. |
| 1993 A1 | calculus/real analysis | direct computation | - | integral as signed area; solving a polynomial equation | Equal areas means integral of (curve - c) from 0 to b is zero; solve. |
| 1993 A2 | sequences/series | invariants/monovariants | factoring and algebraic identities; induction | none beyond algebra | Show a_n = (x(n+1)+x(n-1))/x_n is constant by equating consecutive relations. |
| 1993 B1 | number theory | explicit construction | extremal principle; bounding and limits | mediant inequality a/b < (a+c)/(b+d) < c/d | Mediant gives n=3987; the extreme case m=1992 forces n>=3987. |
| 1993 B2 | games | pigeonhole | modular arithmetic | 1+2+...+2n = n(2n+1); "safe move" strategy argument | B holds one more card than A; each A card spoils at most one B card. |
| 1994 A1 | sequences/series | bounding and limits | contradiction | positive series diverges iff partial sums unbounded; dyadic-block proof of harmonic divergence | Group terms into blocks 2^(m-1)..2^m-1; block sums are nondecreasing. |
| 1994 A2 | geometry | symmetry and substitution | - | linear maps scale all areas by the same factor; ellipse is a stretched circle | Stretch the ellipse to a circle, then use symmetry about y=x. |
| 1994 B1 | number theory | bounding and limits | case analysis (new) | gaps between consecutive squares | 15 consecutive squares m^2..(m+14)^2; inequalities pin m to 9 or 10. |
| 1994 B2 | algebra/polynomials | symmetry and substitution | bounding and limits | shift x -> x - a/4 kills the cubic term; convex function meets a line at most twice | Translate to x^4 + ax^2 form; four intersections exist iff a<0 (W shape). |
| 1995 A1 | other (abstract algebra) | contradiction | - | associativity and commutativity of multiplication | Assume both fail; t1*t2*u1*u2 lands in both T and U by regrouping. |
| 1995 A2 | calculus/real analysis | bounding and limits | - | sqrt(1+t) = 1 + t/2 + O(t^2); p-test for improper integrals; comparison test | Expand to leading order x^(-1/4); converges only if that coefficient vanishes. |
| 1995 B1 | combinatorics | pigeonhole | contradiction | 1+2+3+4 > 9; elements in parts of size s number a multiple of s | At most 3 part sizes per partition, so 9 pairs for 9 elements; divisibility breaks the tie. |
| 1995 B2 | geometry | direct computation | symmetry and substitution | arc length formula; parametrisation of an ellipse; rolling without slipping = equal arc lengths | Equate ellipse perimeter and sine arc length integrals; substitute and compare integrands. |
| 1996 A1 | geometry | symmetry and substitution | inequalities | double-angle formulas; a cos t + b sin t = R cos(t - phi) | Maximise x(x+y) on x^2+y^2=1 by x=cos, y=sin and double angles. |
| 1996 A2 | geometry | symmetry and substitution | inequalities; explicit construction | vector addition; triangle inequality | |u| - |v| | <= |u+v| <= |u|+|v| | Write OM as half the sum of two radius vectors; lengths range over [1,2]. |
| 1996 B1 | combinatorics | telescoping and recursion | bijection/double counting; small cases/pattern spotting | Fibonacci recurrence | Split on whether n is in the set; bijection gives f_n = f_(n-1) + f_(n-2). |
| 1996 B2 | calculus/real analysis | bounding and limits | - | integral of ln x = x ln x - x (integration by parts); Riemann-sum bounds for monotone functions; 1<e<3 | Take logs; sandwich sum of ln(odd) between integrals of ln x. |
| 1997 A1 | geometry | direct computation | - | coordinates; perpendicular slopes multiply to -1; definitions of orthocentre and circumcentre | Place coordinates, write altitude-perpendicular and equal-circumradius conditions, solve. |
| 1997 A2 | combinatorics | small cases/pattern spotting | induction | none; strengthened induction hypothesis | Play small cases, find the state that halves the player count, induct. |
| 1997 B1 | sequences/series | direct computation | case analysis (new) | arithmetic series sum; piecewise form of distance to nearest integer | Decide which term is the min on four ranges; sum four arithmetic progressions. |
| 1997 B2 | calculus/real analysis | invariants/monovariants | - | derivative of f^2 + f'^2; sign of derivative gives monotonicity | Multiply by 2f'; f^2+f'^2 rises until x=0 then falls, so bounded. |
| 1998 A1 | geometry | direct computation | - | similar triangles; diagonal of a square is s*sqrt(2) | Take the cross-section through a cube diagonal; similar triangles give a linear equation. |
| 1998 A2 | geometry | area dissection (new) | - | triangle area = half base times height; sector area = theta/2 | Cut A+B into pieces that reassemble into twice the sector area. |
| 1998 B1 | algebra/polynomials | factoring and algebraic identities | inequalities | difference of squares; expansion of (x+1/x)^3; AM-GM x+1/x >= 2 | Numerator is a^2 - b^2 with denominator a+b; left with 3(x+1/x). |
| 1998 B2 | geometry | symmetry and substitution | inequalities; explicit construction | reflection preserves distance; straight line is shortest path (triangle inequality) | Reflect the point in both lines; perimeter is a broken path, at least the straight segment. |
| 1999 A1 | algebra/polynomials | explicit construction | factoring and algebraic identities | max{r,s} = (r+s+|r-s|)/2; piecewise-linear functions from absolute values | Write the function as max{-1,3x+2} - max{0,5x} and convert to absolute values. |
| 1999 A2 | algebra/polynomials | polynomial roots | factoring and algebraic identities | real polynomials factor into linear and irreducible quadratic factors (conjugate root pairs); completing the square; product of sums of two squares is a sum of two squares | Real roots have even multiplicity; quadratics are sums of squares; products stay sums of squares. |
| 1999 B1 | geometry | direct computation | symmetry and substitution; bounding and limits | Law of Sines; similar triangles; isosceles base angles; L'Hopital or sin x ~ x | Angle chase and Law of Sines give EF = sin(t/2)/sin(3t/2); take the limit. |
| 1999 B2 | algebra/polynomials | contradiction | polynomial roots; symmetry and substitution | a root of multiplicity k of P has multiplicity k-2 in P''; comparing coefficients | Assume a repeated root at 0; then Q = Cx^2 and coefficient comparison forces P = a x^n. |
| 2000 A1 | sequences/series | explicit construction | bounding and limits | geometric series sum; (sum x_i)^2 > sum x_i^2 for positive terms | Bound by expanding the square; hit every value with a geometric series of ratio r. |
| 2000 A2 | number theory | explicit construction | factoring and algebraic identities | an odd composite rs equals ((r+s)/2)^2 - ((r-s)/2)^2 | Take n = x^2 - 1; choose x so x^2 - 1 = a^2 + b^2 via factoring a^2+1. |
| 2000 B1 | combinatorics | pigeonhole | bijection/double counting; modular arithmetic | averaging form of pigeonhole; a nonzero linear form mod 2 is odd on exactly half the inputs | Each j is odd for 4 of 7 nonzero (r,s,t) mod 2; average over the 7 triples. |
| 2000 B2 | number theory | factoring and algebraic identities | - | (m/n)C(n,m) = C(n-1,m-1); if b | ac and gcd(a,b)=1 then b | c | Use the absorption identity, then coprimality of m/g and n/g. |

## Summary tallies

### 1. Primary technique (64 problems)
| Technique | Count |
|---|---|
| direct computation | 12 |
| factoring and algebraic identities | 8 |
| symmetry and substitution | 8 |
| bounding and limits | 6 |
| explicit construction | 5 |
| pigeonhole | 4 |
| small cases/pattern spotting | 4 |
| invariants/monovariants | 3 |
| contradiction | 2 |
| differentiate the given relation (new) | 2 |
| inequalities | 2 |
| area dissection (new) | 1 |
| bijection/double counting | 1 |
| extremal principle | 1 |
| induction | 1 |
| polynomial roots | 1 |
| recognise an exact derivative (new) | 1 |
| reduce to a first-order ODE (new) | 1 |
| telescoping and recursion | 1 |

### 2. Primary + secondary combined (a problem counts once per technique it uses)
| Technique | Count |
|---|---|
| factoring and algebraic identities | 16 |
| symmetry and substitution | 16 |
| bounding and limits | 13 |
| direct computation | 13 |
| explicit construction | 11 |
| induction | 7 |
| inequalities | 6 |
| case analysis (new) | 5 |
| contradiction | 5 |
| small cases/pattern spotting | 5 |
| invariants/monovariants | 4 |
| modular arithmetic | 4 |
| pigeonhole | 4 |
| bijection/double counting | 3 |
| polynomial roots | 3 |
| differentiate the given relation (new) | 2 |
| extremal principle | 2 |
| telescoping and recursion | 2 |
| area dissection (new) | 1 |
| linear algebra | 1 |
| recognise an exact derivative (new) | 1 |
| reduce to a first-order ODE (new) | 1 |

### 3. Topic area
| Topic | Count |
|---|---|
| geometry | 13 |
| algebra/polynomials | 11 |
| calculus/real analysis | 11 |
| number theory | 9 |
| combinatorics | 7 |
| sequences/series | 6 |
| functional equations | 2 |
| other (abstract algebra) | 2 |
| games | 1 |
| linear algebra | 1 |
| probability | 1 |

### 4. Background facts, merged (number of problems whose first solution uses each)
| Fact | Count |
|---|---|
| difference of squares | 5 |
| product rule / chain rule | 5 |
| basic area formulas | 4 |
| geometric series | 4 |
| integral substitution (incl. x -> a+b-x) | 3 |
| similar triangles | 3 |
| sum 1+...+n | 3 |
| Cauchy-Schwarz / QM-AM / AM-GM | 2 |
| Euclid's lemma / coprimality | 2 |
| FTC | 2 |
| Pascal's rule / binomial coefficient identities | 2 |
| Pythagoras | 2 |
| area by integration | 2 |
| binomial theorem (incl. generalised) | 2 |
| completing the square | 2 |
| distance formula / coordinates | 2 |
| first-order ODE (y'=ky, separable, existence) | 2 |
| floor function | 2 |
| gaps between consecutive squares | 2 |
| parity | 2 |
| sign of derivative => monotone | 2 |
| triangle inequality | 2 |
| x^n - y^n factorisation | 2 |
| (x+1)(y+1) factoring trick | 1 |
| Brahmagupta two-squares identity | 1 |
| Fibonacci recurrence | 1 |
| L'Hopital / sin x ~ x | 1 |
| Law of Sines | 1 |
| MVT | 1 |
| Taylor/binomial expansion with big-O | 1 |
| absolute value graphs | 1 |
| antiderivative determined up to constant | 1 |
| arc length integral | 1 |
| averaging / pigeonhole | 1 |
| comparing coefficients | 1 |
| complex numbers (real/imag parts) | 1 |
| convexity / second derivative | 1 |
| cyclic powers mod m | 1 |
| depress a polynomial by translation | 1 |
| digit counting | 1 |
| double integrals | 1 |
| dyadic block grouping (harmonic series proof) | 1 |
| factoring a quadratic | 1 |
| group axioms | 1 |
| integral comparison for monotone sums | 1 |
| integration by parts | 1 |
| invertible matrix has trivial kernel | 1 |
| linear map scales area (determinant) | 1 |
| max via absolute value identity | 1 |
| mediant inequality | 1 |
| multiplication principle for counting | 1 |
| order the elements | 1 |
| p-test and comparison for improper integrals | 1 |
| ratio test / geometric decay | 1 |
| real factorisation / conjugate root pairs | 1 |
| reflection trick | 1 |
| root multiplicity and derivatives | 1 |
| roots of unity / nonreal roots of x^n=a | 1 |
| strong induction on a recurrence | 1 |
| triangle centres (orthocentre, circumcentre) | 1 |
| trig identities (double angle, a cos + b sin) | 1 |
| two-sided induction on integers | 1 |
| vectors | 1 |
| zero derivative => constant | 1 |
| zero-product property | 1 |

### 5. Primary technique: A1+B1 (32 problems) versus A2+B2 (32 problems)

| Technique | A1+B1 | A2+B2 |
|---|---|---|
| direct computation | 10 | 2 |
| factoring and algebraic identities | 3 | 5 |
| symmetry and substitution | 4 | 4 |
| bounding and limits | 2 | 4 |
| explicit construction | 4 | 1 |
| pigeonhole | 2 | 2 |
| small cases/pattern spotting | 1 | 3 |
| invariants/monovariants | 1 | 2 |
| contradiction | 1 | 1 |
| differentiate the given relation (new) | 1 | 1 |
| inequalities | 0 | 2 |
| area dissection (new) | 0 | 1 |
| bijection/double counting | 1 | 0 |
| extremal principle | 1 | 0 |
| induction | 0 | 1 |
| polynomial roots | 0 | 1 |
| recognise an exact derivative (new) | 0 | 1 |
| reduce to a first-order ODE (new) | 0 | 1 |
| telescoping and recursion | 1 | 0 |
