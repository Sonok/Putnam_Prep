> **Spoilers.** This table says how each problem is solved. Do not read it before attempting the problems.

# Putnam 2006-2025, problems A1 A2 B1 B2: technique classification

Source: Kedlaya archive official solutions (first solution of each problem). 80 problems.

| problem | topic | primary technique | secondary | background facts | how the technique is used |
|---|---|---|---|---|---|
| 2006 A1 | geometry | symmetry and substitution | direct computation | cylindrical coordinates; completing the square; volume of revolution / Pappus | Cylindrical coordinates turn the region into a solid torus; Pappus gives the volume. |
| 2006 A2 | games | contradiction | explicit construction | winning/losing positions; arbitrarily long runs of composites (n!+2..n!+n) | Assume finitely many losing positions; a long composite gap gives a position with no move to them. |
| 2006 B1 | algebra/polynomials | factoring and algebraic identities | direct computation | x^3+y^3+z^3-3xyz factorization; sum of squares >= 0; equilateral triangle area | Cubic factors into a line plus one point; the triangle is then forced. |
| 2006 B2 | combinatorics | pigeonhole | - | pigeonhole; fractional parts; partial sums trick | Fractional parts of n+1 partial sums: two lie within 1/(n+1); subtract them. |
| 2007 A1 | geometry | symmetry and substitution | direct computation, polynomial roots (factor theorem, Vieta, degree) | reflection symmetry in y=x; tangency = equal value and slope; quadratic formula; root counting with multiplicity | Curves are mirror images in y=x, so tangency happens on that line; solve resulting quadratics. |
| 2007 A2 | geometry | inequalities (AM-GM, Cauchy-Schwarz, convexity) | explicit construction | AM-GM; shoelace/determinant area formula | Pick one point per branch; quadrilateral area is a sum of ratios, bounded below by AM-GM. |
| 2007 B1 | number theory | modular arithmetic | - | a=b mod m implies f(a)=f(b) mod m for integer polynomials | f(f(n)+1) = f(1) mod f(n), and 0<f(1)<f(n) unless n=1. |
| 2007 B2 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | extremal principle, symmetry and substitution | fundamental theorem of calculus; interior extremum has zero derivative; MVT (derivative bound gives linear bound) | Take max of antiderivative to locate a zero of f, then bound f linearly by max|f'|. |
| 2008 A1 | functional equations | symmetry and substitution | - | none | Plug in zeros for variables to get f(x,y)=g(x)-g(y) with g(x)=f(x,0). |
| 2008 A2 | games | symmetry and substitution | linear algebra (rank, determinant, eigenvalues) | pairing/mirror strategy; det = 0 if two rows equal | Second player copies each move into a paired row, forcing two equal rows. |
| 2008 B1 | geometry | direct computation | linear algebra (rank, determinant, eigenvalues), explicit construction | perpendicular bisectors meet at circumcenter; Cramer's rule / rational linear system has rational solution | Three rational points force a rational centre via two rational linear equations. |
| 2008 B2 | calculus/real analysis | small cases/pattern spotting | induction, bounding and limits (squeeze, estimates, IVT/MVT) | integration by parts; fundamental theorem of calculus; harmonic sum ~ ln n (integral comparison); squeeze theorem | Compute first few F_n, guess closed form, prove by induction, then H_n ~ ln n. |
| 2009 A1 | functional equations | explicit construction | symmetry and substitution | none | Apply the condition to a well-chosen family of squares and add the equations to isolate f(P). |
| 2009 A2 | calculus/real analysis | symmetry and substitution | direct computation | product rule; separable ODE; arctan integral; integrals of tan and cot | Combine the three equations into an ODE for the product fgh, solve, back-substitute. |
| 2009 B1 | number theory | induction | extremal principle | unique prime factorization; p! = p(p-1)! | Strong induction on the largest prime in the fraction, peeling off p!/(p-1)!. |
| 2009 B2 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | explicit construction | Riemann sum vs integral for monotone function; IVT | Cost is an upper Riemann sum of t^2 so exceeds 1/3; continuity fills the interval. |
| 2010 A1 | combinatorics | extremal principle | explicit construction, pigeonhole | sum 1+...+n = n(n+1)/2; pigeonhole | The box containing n has sum >= n, bounding k; pairing construction attains it. |
| 2010 A2 | functional equations | symmetry and substitution | telescoping and recursion | zero derivative implies constant | Compare n=1 and n=2 conditions to get f'(x+1)=f'(x), hence f' constant. |
| 2010 B1 | algebra/polynomials | inequalities (AM-GM, Cauchy-Schwarz, convexity) | contradiction | Cauchy-Schwarz | Cauchy-Schwarz on (a^2)(a^4) >= (a^3)^2 gives 8 >= 9, impossible. |
| 2010 B2 | number theory | modular arithmetic | contradiction, small cases/pattern spotting | triangle inequality; parity of squares; 3-4-5 Pythagorean triple | Rule out side 1 and 2 by triangle inequality plus parity; 3-4-5 achieves 3. |
| 2011 A1 | combinatorics | explicit construction | small cases/pattern spotting | none | Characterise reachable points by explicit short spirals; rule out the rest by alternating-sum bounds. |
| 2011 A2 | sequences/series | telescoping and recursion | induction, bounding and limits (squeeze, estimates, IVT/MVT) | telescoping; limit of partial sums | Guess closed form of partial sums so differences telescope; tail tends to zero. |
| 2011 B1 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | explicit construction | density of rationals; conjugate trick sqrt(x)-sqrt(y)=(x-y)/(sqrt(x)+sqrt(y)) | Rationalise the difference of square roots and pick a rational in a small interval. |
| 2011 B2 | number theory | factoring and algebraic identities | modular arithmetic, small cases/pattern spotting | discriminant is a perfect square for rational roots; odd squares = 1 mod 8; difference of squares; one of n-2,n,n+2 divisible by 3 | Discriminant square forces p or r = 2; factor 8p=(q+a)(q-a) to list cases. |
| 2012 A1 | combinatorics | contradiction | induction, extremal principle | acute triangle iff a^2+b^2>c^2; Fibonacci numbers | Sort lengths; if no acute triple, squares grow like Fibonacci, exceeding the range. |
| 2012 A2 | algebra/polynomials | axiom chasing (direct manipulation of given laws) | - | associativity and commutativity | Chain the given solvability and associativity to cancel c. |
| 2012 B1 | other | explicit construction | - | exp and ln are inverse; (f+1)(g+1)-1 expansion | Build fg step by step from the three closure rules via ln and exp. |
| 2012 B2 | geometry | inequalities (AM-GM, Cauchy-Schwarz, convexity) | bounding and limits (squeeze, estimates, IVT/MVT) | Holder / power mean inequality; ball volume and disc area formulas | Each ball covers at most pi r^2 of a face; Holder links sum r^2 to sum r^3. |
| 2013 A1 | combinatorics | bijection/double counting | contradiction | icosahedron: 12 vertices, 5 faces per vertex; averaging/pigeonhole | Sum labels over vertices (each face counted 3 times) and compare with the distinct-label minimum. |
| 2013 A2 | number theory | extremal principle | contradiction | product of squares is a square; cancel repeated factors | Multiply two minimal representations, cancel repeats, get a smaller one: contradicts minimality. |
| 2013 B1 | sequences/series | symmetry and substitution | telescoping and recursion | none | Pair consecutive terms using the defining recursion so they cancel. |
| 2013 B2 | calculus/real analysis | symmetry and substitution | explicit construction, bounding and limits (squeeze, estimates, IVT/MVT) | cos(2pi/3) = -1/2; double-angle formula | Evaluate at x=1/3 to bound the coefficient sum; exhibit a perfect-square example. |
| 2014 A1 | calculus/real analysis | direct computation | factoring and algebraic identities | Taylor series of e^x; multiplying power series; primes dividing factorials | Compute coefficient (n-1)/(n(n-2)!) and inspect its lowest-terms numerator. |
| 2014 A2 | linear algebra | linear algebra (rank, determinant, eigenvalues) | telescoping and recursion | row operations preserve determinant; triangular determinant = product of diagonal | Subtract consecutive rows to make the matrix triangular. |
| 2014 B1 | number theory | induction | modular arithmetic, explicit construction | base-10 representation | Last digit is forced mod 10 when N has no zero digit; induct on number of digits. |
| 2014 B2 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | explicit construction | integral of 1/x = ln x; comparison of integrals with monotone weight | Compare f with the extremal step function; the difference integrates non-positively against 1/x. |
| 2015 A1 | calculus/real analysis | direct computation | inequalities (AM-GM, Cauchy-Schwarz, convexity) | AM-GM; determinant area formula; integral of 1/x = ln x | Maximise triangle area by AM-GM (t = geometric mean), then compute both areas. |
| 2015 A2 | number theory | factoring and algebraic identities | telescoping and recursion, induction | characteristic equation of linear recurrence; x^k+y^k divisible by x+y for odd k; conjugate surds | Closed form alpha^n+beta^n shows a_n divides a_kn for odd k; so a_5 divides a_2015. |
| 2015 B1 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | symmetry and substitution | Rolle's theorem; product rule; integrating factor e^(x/2) | Multiply by e^(x/2) so the target is a third derivative; apply Rolle three times. |
| 2015 B2 | number theory | small cases/pattern spotting | induction, modular arithmetic | solving linear congruences | Tabulate first sums, spot period-3 pattern mod 30, prove by induction, solve a congruence. |
| 2016 A1 | algebra/polynomials | modular arithmetic | small cases/pattern spotting | k-th derivative of x^m; product of k consecutive integers divisible by k!; prime factorization | Test p=x^j to get 2016 | j!; conversely 8th derivative coefficients are multiples of 8!. |
| 2016 A2 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | direct computation | ratio of binomial coefficients; quadratic formula; squeeze theorem | Inequality becomes a quadratic in m; M(n) is within 1 of its root; squeeze. |
| 2016 B1 | sequences/series | telescoping and recursion | bounding and limits (squeeze, estimates, IVT/MVT), induction | monotone bounded sequence converges; e^x >= 1+x; telescoping | Rewrite recursion as x_n = e^(x_n) - e^(x_(n+1)); sum telescopes once x_n -> 0. |
| 2016 B2 | sequences/series | bounding and limits (squeeze, estimates, IVT/MVT) | small cases/pattern spotting | Riemann sum vs integral for monotone function; floor bounds x-1 < floor(x) <= x; squeeze theorem | Count squarish numbers near each n^2, then sandwich the sum of 2 sqrt(n) between integrals. |
| 2017 A1 | number theory | modular arithmetic | explicit construction | squares mod 5 | Explicit chain of implications reaches every residue except multiples of 5 and 1. |
| 2017 A2 | algebra/polynomials | telescoping and recursion | induction, linear algebra (rank, determinant, eigenvalues) | det(AB)=det(A)det(B); linear recurrence | Guess linear recurrence P_n = xP_(n-1) - P_(n-2) and show it satisfies the nonlinear one. |
| 2017 B1 | geometry | explicit construction | - | homothety maps a line to a parallel line | If lines meet, a dilation about P produces the points; if parallel, P between them with lambda=1 fails. |
| 2017 B2 | number theory | factoring and algebraic identities | modular arithmetic | arithmetic series sum; trial division primality check; odd divisors vs powers of 2 | 2N = k(2a+k-1): representations correspond to opposite-parity factorizations. |
| 2018 A1 | number theory | factoring and algebraic identities | modular arithmetic | Simon's favorite factoring trick; listing divisors from prime factorization | Clear denominators to (3a-2018)(3b-2018)=2018^2 and filter divisors mod 3. |
| 2018 A2 | linear algebra | linear algebra (rank, determinant, eigenvalues) | induction | row/column operations on determinants; block triangular determinant | Order subsets recursively, row-reduce blocks to get det M_n = -(det M_(n-1))^2. |
| 2018 B1 | combinatorics | modular arithmetic | explicit construction, symmetry and substitution | none | Parity of the total sum forces v=(1,even); pair points symmetric about the centre to construct. |
| 2018 B2 | algebra/polynomials | inequalities (AM-GM, Cauchy-Schwarz, convexity) | factoring and algebraic identities | complex triangle inequality with equality case; multiply by (z-1) to collapse sum | (z-1)f(z) = z^n+...+z-n, and |z^n+...+z| <= n inside the unit disc. |
| 2019 A1 | number theory | factoring and algebraic identities | modular arithmetic, explicit construction | x^3+y^3+z^3-3xyz factorization; AM-GM | Factor, then substitute B=A+b, C=A+c; check values mod 9. |
| 2019 A2 | geometry | direct computation | - | centroid is 1/3 of the way up a median; area = rs; tangent lengths s-a; half-angle tangent | Equal heights of I and G give c=(a+b)/2; then half-angle tangents multiply to 1/3. |
| 2019 B1 | number theory | modular arithmetic | induction, small cases/pattern spotting | squares mod 4 | x^2+y^2=2^k forces both even for k>=2; descend to list points, then count squares. |
| 2019 B2 | sequences/series | telescoping and recursion | bounding and limits (squeeze, estimates, IVT/MVT) | product-to-sum and double-angle identities; lim sin x / x = 1 | Trig identity turns the summand into a difference of 1/cos^2 terms; then a limit. |
| 2020 A1 | number theory | modular arithmetic | direct computation | repunit formula (10^a-10^b)/9; order of 10 mod 101; prime factorization | Divisibility by 4*5 needs two trailing zeros; by 101 needs block length divisible by 4. |
| 2020 A2 | combinatorics | telescoping and recursion | induction, small cases/pattern spotting | Pascal's identity | Pascal's rule gives S_k = 4 S_(k-1); induct. |
| 2020 B1 | algebra/polynomials | polynomial roots (factor theorem, Vieta, degree) | modular arithmetic, factoring and algebraic identities | generating function prod(1-x^(2^i)); multiple root at 1 kills low derivatives | Signed sum is a generating function divisible by (1-x)^4, so cubic-weighted sums over blocks vanish. |
| 2020 B2 | games | symmetry and substitution | small cases/pattern spotting | pairing/mirror strategy | Pair adjacent holes; second player restores pairing; first player reduces by parity otherwise. |
| 2021 A1 | combinatorics | explicit construction | invariants/monovariants | 3-4-5 Pythagorean triple | x+y rises by at most 7 per hop, giving a lower bound; explicit hop list meets it. |
| 2021 A2 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | direct computation | L'Hopital's rule; lim (1+1/x)^x = e | Compute inner limit by L'Hopital on the log, then outer limit via e. |
| 2021 B1 | probability | direct computation | symmetry and substitution | geometric probability = area ratio; basic trig integrals | Fix angle, find region of allowed centres (a smaller square), integrate over the angle. |
| 2021 B2 | sequences/series | inequalities (AM-GM, Cauchy-Schwarz, convexity) | symmetry and substitution | AM-GM; geometric series; interchange order of double sum | Weight terms by 4^k before AM-GM, swap summation order, sum geometric series. |
| 2022 A1 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | symmetry and substitution | IVT; derivative sign implies monotone; tangent lines | Study g(x)=f(x)-ax-b via its derivative; count zeros by monotonicity and IVT. |
| 2022 A2 | algebra/polynomials | contradiction | induction, explicit construction | coefficients of a product (convolution) | If all middle coefficients negative, induction forces a_i<0, making b_(2n-1)>0. |
| 2022 B1 | number theory | modular arithmetic | direct computation | Taylor series of e^x; ratios of factorials are integers | Show k! b_k is an odd integer by checking each term of the expansion mod 2. |
| 2022 B2 | geometry | contradiction | explicit construction | |v x w| = |v||w| sin(theta); v x w orthogonal to v and w | A non-unit vector generates infinitely many norms; so all are orthonormal, giving 7. |
| 2023 A1 | calculus/real analysis | direct computation | - | product rule; sum of squares 1^2+...+n^2 | Second derivative at 0 is minus the sum of m^2; find the threshold n. |
| 2023 A2 | algebra/polynomials | polynomial roots (factor theorem, Vieta, degree) | symmetry and substitution | factor theorem; Vieta / comparing coefficients | Clear denominators to a degree 2n+2 polynomial with 2n known roots; Vieta gives the other two. |
| 2023 B1 | combinatorics | invariants/monovariants | bijection/double counting, induction | lattice path count C(m+n-2,m-1) | Empty squares always form a monotone lattice path; every path is reachable by undoing moves. |
| 2023 B2 | number theory | modular arithmetic | explicit construction, small cases/pattern spotting | Euler's theorem; Chinese remainder theorem; powers of 2 mod 7 | Rule out 1 and 2 ones mod 7; build 3 ones via CRT on exponents. |
| 2024 A1 | number theory | modular arithmetic | extremal principle, contradiction | squares mod 3; infinite descent (assume gcd = 1) | Assume gcd 1; mod 3 (n=2) or powers of 2 (n>=3) force a common factor. |
| 2024 A2 | algebra/polynomials | polynomial roots (factor theorem, Vieta, degree) | symmetry and substitution | Taylor expansion of a polynomial p(x+h); degree of derivative is deg-1 | Expand p(x+r) mod r^2 to get r | 1+p'; compare degrees. |
| 2024 B1 | combinatorics | bijection/double counting | explicit construction | sum 1+...+n = n(n+1)/2 | Sum the selected entries two ways to force k; then give an explicit selection. |
| 2024 B2 | geometry | invariants/monovariants | - | Bretschneider's formula; SSS congruence | Area and side multiset are preserved, and only finitely many quadrilaterals share them. |
| 2025 A1 | number theory | invariants/monovariants | modular arithmetic | gcd properties; nonincreasing positive integer sequence stabilizes (well-ordering) | Odd part of m_k-n_k never increases and drops whenever the gcd exceeds 1. |
| 2025 A2 | calculus/real analysis | bounding and limits (squeeze, estimates, IVT/MVT) | symmetry and substitution | derivative sign implies monotone; quotient rule; lim sin x / x = 1 | Show sin x/(x(pi-x)) is increasing on (0,pi/2] by differentiating twice. |
| 2025 B1 | geometry | contradiction | explicit construction | circumcenter is equidistant from the three points; equilateral triangle; reflection preserves distance | Assume both colours occur; build 8 points by equilateral triangles and reflections until colours clash. |
| 2025 B2 | calculus/real analysis | symmetry and substitution | inequalities (AM-GM, Cauchy-Schwarz, convexity) | centroid formulas; disk method volume; Fubini (double integral) | Write both sides as double integrals, swap x and y, get integrand (y-x)(f(y)-f(x)) >= 0. |

## 2025 B1

Statement: Suppose that each point in the plane is colored either red or green, subject to the following condition: For every three noncollinear points A, B, C of the same color, the center of the circle passing through A, B and C is also this color. Prove that all points of the plane are the same color.

Official first solution: Argue by contradiction: take a red point P1 and a green point P2, and let P3, P4 be the two points forming equilateral triangles with them; they cannot both be red (P2 would be the centre of the circle through P1, P3, P4) or both green, so say P3 is red and P4 green. Then reflect known points across lines through known points to build P5, ..., P8, each time forcing the colour of the new point because some existing point is equidistant from three points (hence their circumcentre), until red P1 is the circumcentre of three green points P6, P7, P8, a contradiction.

## (1) Primary technique counts

| primary technique | count |
|---|---|
| bounding and limits (squeeze, estimates, IVT/MVT) | 10 |
| modular arithmetic | 10 |
| symmetry and substitution | 10 |
| direct computation | 6 |
| factoring and algebraic identities | 6 |
| contradiction | 5 |
| explicit construction | 5 |
| inequalities (AM-GM, Cauchy-Schwarz, convexity) | 5 |
| telescoping and recursion | 5 |
| invariants/monovariants | 3 |
| polynomial roots (factor theorem, Vieta, degree) | 3 |
| bijection/double counting | 2 |
| extremal principle | 2 |
| induction | 2 |
| linear algebra (rank, determinant, eigenvalues) | 2 |
| small cases/pattern spotting | 2 |
| axiom chasing (direct manipulation of given laws) | 1 |
| pigeonhole | 1 |

## (2) Primary + secondary combined

| technique | count |
|---|---|
| explicit construction | 22 |
| symmetry and substitution | 20 |
| modular arithmetic | 18 |
| bounding and limits (squeeze, estimates, IVT/MVT) | 16 |
| direct computation | 14 |
| induction | 14 |
| small cases/pattern spotting | 11 |
| contradiction | 10 |
| factoring and algebraic identities | 9 |
| telescoping and recursion | 9 |
| inequalities (AM-GM, Cauchy-Schwarz, convexity) | 7 |
| extremal principle | 6 |
| linear algebra (rank, determinant, eigenvalues) | 5 |
| invariants/monovariants | 4 |
| polynomial roots (factor theorem, Vieta, degree) | 4 |
| bijection/double counting | 3 |
| pigeonhole | 2 |
| axiom chasing (direct manipulation of given laws) | 1 |

## (3) Topic area counts

| topic | count |
|---|---|
| number theory | 18 |
| calculus/real analysis | 16 |
| algebra/polynomials | 10 |
| combinatorics | 10 |
| geometry | 10 |
| sequences/series | 6 |
| functional equations | 3 |
| games | 3 |
| linear algebra | 2 |
| other | 1 |
| probability | 1 |

## (4) Background facts, merged (number of problems using each group)

| fact group | count |
|---|---|
| derivative rules and monotonicity (product/quotient rule, sign of derivative, zero derivative => constant, extremum => f'=0) | 11 |
| triangle and circle geometry (circumcenter, centroid, area=rs, acute test, Bretschneider, SSS, 3-4-5) | 10 |
| classic factorizations (x^3+y^3+z^3-3xyz, SFFT, difference of squares, x^k+y^k, sum of squares >= 0) | 9 |
| prime factorization / divisors / primality facts | 9 |
| basic integrals / FTC / integration by parts | 8 |
| coordinate geometry / transformations (shoelace area, reflections, homothety, cylindrical coords) | 7 |
| polynomial facts (factor theorem, Vieta, multiplicity, Taylor expansion, discriminant, convolution of coefficients) | 7 |
| squares mod small numbers / parity | 7 |
| factorial and binomial facts (Pascal, k! | k consecutive, binomial ratios, lattice paths) | 6 |
| pigeonhole / averaging / well-ordering / descent | 6 |
| determinant facts (row ops, equal rows, triangular, det(AB), Cramer) | 5 |
| integral comparison / Riemann sums / squeeze | 5 |
| linear recurrences / Fibonacci / telescoping | 5 |
| standard limits (sin x/x, (1+1/x)^x, L'Hopital, monotone convergence) | 5 |
| sum formulas (1+..+n, sum of squares, arithmetic/geometric series) | 5 |
| AM-GM | 4 |
| Cauchy-Schwarz / Holder / triangle inequality | 4 |
| IVT / MVT / Rolle | 4 |
| congruence basics (f(a)=f(b) mod m, linear congruences, orders, Euler, CRT) | 4 |
| game theory basics (winning/losing positions, pairing strategy) | 3 |
| power series of e^x, exp/ln | 3 |
| gcd / unique factorization | 2 |
| trig identities (double angle, product-to-sum, special values) | 2 |
| associativity/commutativity (abstract algebra basics) | 1 |
| density of rationals | 1 |
| vector / cross product facts | 1 |

## (5) Primary technique: A1+B1 (40 problems) versus A2+B2 (40 problems)

| primary technique | A1+B1 | A2+B2 |
|---|---|---|
| symmetry and substitution | 4 | 6 |
| bounding and limits (squeeze, estimates, IVT/MVT) | 3 | 7 |
| modular arithmetic | 8 | 2 |
| direct computation | 5 | 1 |
| factoring and algebraic identities | 3 | 3 |
| explicit construction | 5 | 0 |
| telescoping and recursion | 1 | 4 |
| inequalities (AM-GM, Cauchy-Schwarz, convexity) | 1 | 4 |
| contradiction | 2 | 3 |
| invariants/monovariants | 2 | 1 |
| polynomial roots (factor theorem, Vieta, degree) | 1 | 2 |
| small cases/pattern spotting | 0 | 2 |
| linear algebra (rank, determinant, eigenvalues) | 0 | 2 |
| bijection/double counting | 2 | 0 |
| induction | 2 | 0 |
| extremal principle | 1 | 1 |
| axiom chasing (direct manipulation of given laws) | 0 | 1 |
| pigeonhole | 0 | 1 |
