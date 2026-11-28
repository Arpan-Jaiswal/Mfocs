# CS 208 – Practice Questions: How to Solve (Quick Points)

---

## Set A — Induction & Well-Ordering

**A1. G(n) = F(n−1) + F(n+1), where G(0)=2, G(1)=1, G(n)=G(n−1)+G(n−2)**
- Base cases: check n=1 directly — compute G(1)=1 and F(0)+F(2)=0+1=1.
- Inductive step: assume G(k)=F(k−1)+F(k+1) for all k ≤ n; write G(n+1)=G(n)+G(n−1).
- Substitute the inductive hypothesis for both G(n) and G(n−1), then regroup terms using the Fibonacci recurrence F(k+1)=F(k)+F(k−1) to show it equals F(n)+F(n+2).
- Conclude the identity holds for n+1, completing (strong) induction.

**A2. Making n cents with 3¢ and 5¢ coins, n ≥ 8**
- **Strong induction:** base cases n=8,9,10 (show directly: 8=3+5, 9=3+3+3, 10=5+5); step: for n≥11, assume true for all 8≤k<n, write n=(n−3)+3 where n−3≥8, apply hypothesis.
- **Ordinary induction:** needs multiple seeded base cases (8,9,10) since n→n+1 alone can't peel off a 3 or 5; step assumes only n true and shows n+1 reduces to (n+1−3) which must also be covered by a nearby base case or prior step.
- Compare: strong induction is more natural here since you reduce by 3 (not 1), so you need access to "any smaller already-proven case," which ordinary induction alone doesn't directly give without extra base cases.

**A3. Every integer n ≥ 2 is a product of primes**
- Base case: n=2 is prime, so it's trivially "a product of one prime."
- Strong induction step: assume every integer k with 2 ≤ k < n is a product of primes.
- Case split: if n is prime, done; if n is composite, write n = a·b with 1 < a,b < n, apply the hypothesis to both a and b, and combine their prime factorizations.
- Conclude n is a product of primes either way.

**A4. No positive integer solution to x² = 2y² (irrationality of √2)**
- Assume for contradiction a solution exists; by WOP, pick the solution (x,y) with the smallest y.
- Show x must be even (since x²=2y² is even), write x=2x′, substitute to get 4x′²=2y² → 2x′²=y².
- This shows y is also even, y=2y′, giving a new solution (y, x′) with x′ < y — but this means x′² = 2y'^2 is a smaller solution than (x,y), contradicting minimality.
- Conclude no positive integer solution exists.

**A5. Division algorithm: n = 2q + r, 0 ≤ r < 2**
- **WOP proof:** Consider the set S = {n − 2k : k ∈ ℤ, n − 2k ≥ 0}; by WOP, S has a least element r. Show r < 2 (otherwise r−2 would be smaller and still in S, contradiction). Set q accordingly.
- **Induction version:** Base case n=0 (q=0, r=0) and n=1 (q=0, r=1).
- Inductive step: assume n = 2q + r holds for some n; show n+1 = 2q + (r+1) if r=0, or n+1 = 2(q+1) + 0 if r=1 — covering both parities.
- Conclude by induction that every nonnegative integer admits such a representation.

---

## Set B — Recurrences, Master Theorem & Generating Functions

**B1. Solve three recurrences via Plug-and-Chug, Master Theorem, Akra–Bazzi**

(a) T(n) = 3T(⌊n/2⌋) + n log n
- Plug-and-Chug: unroll to get T(n) = 3ᵏT(n/2ᵏ) + Σ 3ⁱ(n/2ⁱ)log(n/2ⁱ), sum the series (dominated by the smallest level terms growing as (3/2)ⁱ).
- Master Theorem: a=3, b=2, f(n)=n log n; compare to n^(log₂3) ≈ n^1.58 — since f(n) = O(n^(log₂3 − ε)), this is Case 1 → Θ(n^(log₂3)).
- Akra–Bazzi: solve 3·(1/2)^p = 1 for p = log₂3; integrate f(u)/u^(p+1) to confirm same Θ(n^(log₂3)).

(b) T(n) = 2T(⌊n/2⌋) + 2T(⌊n/4⌋) + n²
- Plug-and-Chug: unroll noting two different branching factors/sizes; track total work per level.
- Master Theorem doesn't directly apply (multiple subproblem sizes) — use Akra–Bazzi instead: solve 2(1/2)^p + 2(1/4)^p = 1 for p, then Θ(n^p(1+∫n²/u^(p+1)du)) — since f(n)=n² likely dominates, result is Θ(n²).

(c) T(n) = T(⌈2n/3⌉) + T(⌊n/3⌋) + 1
- Plug-and-Chug: note subproblem sizes sum to full n each level (like a "balanced split" without overlap), work per level is O(number of leaves).
- Akra–Bazzi: solve (2/3)^p + (1/3)^p = 1 → p=1; compute Θ(n^1(1+∫1/u²du)) = Θ(n).

**B2. C(x) = (x+x²)/(1−x)⁴**
- (a) Use the known expansion 1/(1−x)⁴ = Σ C(n+3,3)xⁿ; multiply by (x+x²) and shift indices to get coefficient of xⁿ as C(n+2,3)+C(n+1,3).
- (b) Recall multiplying by 1/(1−x) convolves with the all-ones sequence, producing partial sums — so C(x)/(1−x) generates Σₖ₌₀ⁿ (coefficient of xᵏ in C(x)).
- (c) Take the coefficient of xⁿ in C(x)/(1−x) using the same expansion technique as (a) (now with 1/(1−x)⁵), equate to the sum Σk(k+1)/2, and simplify the binomial expression to the closed form.

**B3. Robot steps of size 1, 2, or 3 — Wₙ**
- (a) Each step contributes a factor (x + x² + x³) to the generating function per "move," and since moves can repeat indefinitely, W(x) = 1/(1 − (x+x²+x³)) — a geometric series over the move generating function.
- (b) Factor the denominator 1−x−x²−x³ into linear (and possibly irreducible quadratic) factors, then write W(x) as a sum of terms A/(1−rx) over each real root r.
- (c) Read off Wₙ = Σ Aᵢrᵢⁿ from the partial fraction decomposition (tribonacci-like closed form).

**B4. sₙ = 5sₙ₋₁ − 6sₙ₋₂, s₀=1, s₁=4**
- Multiply the recurrence by xⁿ and sum for n≥2; express Σsₙxⁿ, Σsₙ₋₁xⁿ, Σsₙ₋₂xⁿ in terms of S(x) with appropriate shifts.
- Solve the resulting equation S(x)(1−5x+6x²) = (known initial terms) for S(x) as a ratio of polynomials.
- Factor 1−5x+6x² = (1−2x)(1−3x), decompose into partial fractions A/(1−2x)+B/(1−3x), solve for A,B using s₀,s₁.
- Closed form: sₙ = A·2ⁿ + B·3ⁿ.

---

## Set C — Combinatorial Identities & Floor/Ceiling

**C1. Streak points recurrence pₙ = 5pₙ₋₁ + 2pₙ₋₂ + n, p₀=p₁=0**
- Write the recurrence explicitly for n≥2 and verify it against the problem's description.
- Multiply by xⁿ, sum over n≥2, express each piece (pₙ₋₁ sum, pₙ₋₂ sum, Σn·xⁿ term) using shifted/known generating functions.
- Solve algebraically for P(x) in terms of x and the known series Σnxⁿ = x/(1−x)², expressing the final answer as a single ratio/product of polynomials.

**C2. Σᵣ C(n,r)² = C(2n,n)**
- Rewrite C(n,r)² = C(n,r)·C(n,n−r) (since C(n,r)=C(n,n−r)).
- Interpret combinatorially: choosing r items from a set of n and (n−r) items from another disjoint set of n is the same as choosing n items total from 2n items, summed over all splits r.
- Conclude both sides count the number of ways to choose n items from 2n total, proving the identity.

**C3. Vₙ = Σₖ₌₀ⁿ k·2ᵏ (perturbation method)**
- Write Vₙ₊₁ two ways: once as Vₙ + (n+1)2ⁿ⁺¹, and once by shifting the index of the original sum (factor out 2 and re-index k→k+1).
- Equate the two expressions for Vₙ₊₁, expand, and collect terms involving Vₙ.
- Solve the resulting equation for Vₙ to get the closed form (should resemble (n−1)2ⁿ⁺¹+2).

**C4. Σₖ₌₁ⁿ 1/((2k−1)(2k+1))**
- Decompose 1/((2k−1)(2k+1)) into partial fractions: (1/2)[1/(2k−1) − 1/(2k+1)].
- Write out the sum and observe telescoping cancellation between consecutive terms.
- Simplify to the closed form (1/2)[1 − 1/(2n+1)] = n/(2n+1).

**C5. Pigeonhole: some box ≤ ⌊n/m⌋, some box ≥ ⌈n/m⌉**
- For the upper bound: assume all boxes have < ⌈n/m⌉ objects (i.e., ≤ ⌈n/m⌉−1); sum over m boxes and show total < n — contradiction, so some box must have ≥ ⌈n/m⌉.
- For the lower bound: assume all boxes have > ⌊n/m⌋ objects (i.e., ≥ ⌊n/m⌋+1); sum over m boxes and show total > n — contradiction, so some box must have ≤ ⌊n/m⌋.
- State both as proof-by-contradiction arguments using the definitions of floor/ceiling directly.

**C6. ⌊3x⌋ − ⌊x⌋ − ⌊2x⌋ is 0 or 1**
- Write x = n + f with n=⌊x⌋, 0≤f<1; express 2x=2n+2f and 3x=3n+3f.
- Case split on f: for f<1/3, 1/3≤f<2/3, and 2/3≤f<1 — in each range compute ⌊2f⌋ and ⌊3f⌋ explicitly.
- Show the expression simplifies to ⌊3f⌋−⌊2f⌋, which evaluates to 0 or 1 in each case; state the exact f-ranges for each outcome.

**C7. ⌈x⌉+⌈y⌉ ≥ ⌈x+y⌉**
- Write x=⌊x⌋+f₁, y=⌊y⌋+f₂ (0≤f₁,f₂<1); note ⌈x⌉=⌊x⌋+1 if f₁>0 else ⌊x⌋ (similarly for y).
- Compute ⌈x+y⌉ in terms of ⌊x⌋+⌊y⌋ and whether f₁+f₂ crosses an integer boundary.
- Compare both sides case by case (f₁,f₂ both zero; one zero; neither zero) to confirm the inequality always holds — conclude "proved true," noting equality cases.

---

## Set D — Graph Theory

**D1. Intern/mentor scheduling, minimum time slots**
- Build a conflict graph: vertices = mentors, edge between two mentors if some intern needs both (can't be scheduled in the same slot).
- Minimum slots = chromatic number of this graph; find a lower bound via the largest clique, then find a valid coloring achieving that bound.
- For the modified scenario (Intern III no longer needs F), remove the corresponding edge(s) from the conflict graph and recompute the chromatic number — check if it decreases.

**D2. Tree properties**
- (a) Suppose G is connected with n−1 edges but has a cycle; removing one edge from the cycle keeps it connected but leaves n−2 edges — contradicts the minimum-edge-for-connectivity result (n−1 edges needed), so no cycle can exist.
- (b) Use induction on n: removing a leaf (degree-1 vertex) from a tree gives a smaller tree; track how many leaves must exist using the handshake lemma (sum of degrees = 2(n−1)) and the fact that internal vertices have degree ≥2.
- (c) If a graph has n vertices and n edges, assume no cycle (i.e., it's a forest); a forest with n vertices has at most n−1 edges — contradiction since it has n edges — so at least one cycle must exist.

**D3. Hamiltonian paths/cycles in K_{m,n}**
- (a) Since the graph is bipartite, any Hamiltonian path must alternate between the two sides; count arrangements by choosing an ordering of each side's vertices and interleaving them (use permutations m! and n!, adjusting for which side starts).
- (b) A Hamiltonian cycle requires alternating sides perfectly around a cycle, which is only possible when m = n (equal parts), since the cycle must return to start after an even number of steps.
- (c) Compute the number of Hamiltonian cycles for K_{10,10} using the formula from (b), multiply by 0.00001 seconds, and convert to a practical time unit.

**D4. Existence/non-existence of specific graphs**
- i. 5 vertices, 11 edges: max possible is C(5,2)=10, so 11 edges is impossible — no such simple graph exists.
- ii. Degree sequence (2,2,2,3,3): check handshake lemma (sum=12, even — passes) then attempt construction or apply Erdős–Gallai to confirm feasibility; if feasible, draw an example.
- iii. Tree with 7 vertices, total degree 12: a tree has n−1=6 edges, so total degree must be 2×6=12 — this matches, so such a tree exists; construct one (e.g., a path or star variant) and draw it.
- iv. Connected, acyclic, 8 vertices, 8 edges: acyclic + connected means it's a tree, which requires exactly n−1=7 edges — 8 edges contradicts this, so no such graph exists.
- v. Bipartite graph with an odd cycle: by definition, bipartite graphs contain no odd cycles (two-coloring argument) — no such graph exists.

**D5. n vertices, n edges ⇒ exactly one cycle?**
- Recall a forest (acyclic graph) with n vertices has at most n−1 edges; having n edges (one more than a tree) means at least one cycle must exist.
- To check "exactly one": construct a counterexample with two disjoint cycles sharing no structure requirement — e.g., two separate triangles (6 vertices, 6 edges) shows more than one cycle is possible with n vertices and n edges only if structured as multiple small cycles.
- Conclude: disprove the "exactly one" claim using the counterexample, but note a connected graph with n vertices and n edges does always have exactly one independent cycle (cyclomatic number = edges − vertices + components = 1) — clarify which version of the claim is being addressed.
