# CS 208 – Tutorial Questions: How to Solve (Quick Points)

---

## Tutorial 1 (Oct 12, 2026) — Induction & Well-Ordering

**Q1. Fibonacci identity** F(n−1)·F(n+1) − F(n)² = (−1)ⁿ
- Set up ordinary induction: base case n = 1 (check both sides directly).
- Inductive step: assume true for n, express F(n)·F(n+2) − F(n+1)² using F(n+2) = F(n+1)+F(n).
- Simplify algebraically to reduce it to −(F(n−1)F(n+1) − F(n)²), i.e., the negative of the previous case.
- Conclude by induction the sign flips correctly to give (−1)ⁿ⁺¹.

**Q2. Envelopes / subset-sum assertion P(n)**
- **Ordinary induction:** base case n=1 trivial (k=0 only). In step, assume P(n) holds for all k<2ⁿ; show any k<2ⁿ⁺¹ either falls in old range (use old subset) or k≥2ⁿ (use envelope n plus a subset summing to k−2ⁿ).
- **Strong induction:** same idea, but explicitly invoke the hypothesis for all previous envelope counts, not just n−1.
- Compare: ordinary induction suffices here since each step only needs the immediately preceding case — note which proof feels more natural and say why.

**Q3. Teams of 4 or 7 people, n ≥ 1**
- Find the possible/impossible small values of n by hand (check n=1,2,3; find smallest n that works, e.g. n=4,7,8,...).
- Use strong induction: assume all values below n are expressible (for n beyond a threshold), then show n = (n−4)+4 or n = (n−7)+7 using a smaller valid case.
- Use ordinary induction as alternative: show n and n+1 both reduce correctly, often needing multiple base cases to "seed" the induction (since subtracting 4 or 7 isn't always n−1).
- State clearly which base cases are needed and why ordinary induction needs more of them than strong induction.

**Q4. n < 3^(n/3) for all n ≥ 0**
- Use strong induction; split n into cases based on n mod 3 (or use n−3 directly).
- Base cases: verify for small n (0,1,2).
- Inductive step: assume result for all m < n, apply to n−3, multiply both sides by 3 to get the bound for n.

**Q5. Well-Ordering Principle (WOP) proofs**
- (a) *aⁿ even ⇒ a even*: Assume for contradiction a is odd; use WOP on the set of counterexamples (smallest n) or direct parity argument via prime factorization.
- (b) *No solution to 4a³+2b³=c³* in positive integers: Assume a solution exists, pick the one with minimal c (WOP), derive a smaller solution via infinite descent — contradiction.
- (c) *Any integer ≥8 is a sum of nonnegative multiples of 3 and 5*: Let S be the set of integers ≥8 with no such representation; assume S nonempty, take least element, show it can be reduced by subtracting 3 or 5 to get a contradiction.

**Q6. Convert WOP proofs (Q5) to induction**
- For each WOP proof, restate as strong induction: assume the statement holds for all smaller integers, then prove for n by the same reduction step used in the WOP argument (subtract 3/5, or use minimal counterexample as "n is the first failure").

---

## Tutorial 9 (Nov 12, 2026) — Recurrences, Master Theorem, Generating Functions

**Q1. Divide-and-conquer recurrences — closed form & bounds**
- **Plug-and-Chug:** unroll the recurrence a few levels, spot the pattern, sum the resulting series (geometric/arithmetic) to get a closed form.
- **Master Theorem:** identify a (subproblems), b (division factor), and f(n); compare f(n) to n^(log_b a) to pick Case 1/2/3.
- **Akra–Bazzi:** write recurrence as T(n) = Σ aᵢT(bᵢn) + f(n); solve Σ aᵢ bᵢ^p = 1 for p, then T(n) = Θ(n^p(1 + ∫ f(u)/u^(p+1) du)).
- Do this separately for (a) T(n)=4T(⌊n/3⌋)+n², (b) T(n)=T(⌈n/4⌉)+T(⌊3n/4⌋)+n, (c) T(n)=2T(⌊n/4+√n⌋)+1, reporting p and Θ(n) for each.

**Q2(a). Coefficient of xⁿ in S(x) = (x²+x)/(1−x)³**
- Expand 1/(1−x)³ using the known series Σ C(n+2,2) xⁿ.
- Multiply by (x²+x) and collect the coefficient of xⁿ by shifting indices (coefficient of x^(n−1) and x^(n−2) in 1/(1−x)³).

**Q2(b). Why S(x)/(1−x) generates sums of squares**
- Recall multiplying a generating function by 1/(1−x) gives the sequence of partial sums (Cauchy product with all-1s sequence).
- Since S(x) generates k², dividing/multiplying appropriately gives Σ k² — justify using the convolution definition.

**Q2(c). Prove Σk² = n(n+1)(2n+1)/6 using parts (a),(b)**
- Take the coefficient of xⁿ in S(x)/(1−x) from part (b) and equate it to the closed-form coefficient derived in part (a) (adjusted for the extra 1/(1−x) factor).
- Simplify the resulting binomial/algebraic expression to the standard sum-of-squares formula.

**Q3. Super Sam mishaps, Tₙ**
- (a) **Generating function:** build T(x) as a product of simpler generating functions, one per mishap type (each mishap contributes a factor like (1+x) or 1/(1−x) depending on "may/may not" vs "any number of times").
- (b) **Partial fractions:** factor the denominator of T(x) and decompose into A/(1−rx) type terms.
- (c) **Closed form for Tₙ:** read off coefficients from the partial-fraction form (each term A/(1−rx) contributes A·rⁿ) and sum them.

**Q4. rₙ = 7rₙ₋₁ + n + 1, r₀=1 — find R(x)**
- Write R(x) = Σ rₙxⁿ; use the recurrence to form R(x) − 7xR(x) in terms of known generating functions for "n" and "1".
- Solve for R(x) algebraically, expressing it as a ratio/product of polynomials (use Σxⁿ=1/(1−x) and Σnxⁿ=x/(1−x)²).

---

## Tutorial (undated, from WhatsApp images) — PMC Video Hits & Combinatorial Identities

**Q5. ViralTube hits recurrence rₙ (linear recurrence + generating function)**
- (a) From the problem statement, rₙ = 7rₙ₋₁ + 4rₙ₋₂ + (n+1); verify using the given example (day 2 = 3).
- (b) To find R(x): multiply the recurrence by xⁿ and sum over n≥2, express each term via known generating function identities (shift, Σ(n+1)xⁿ), then solve for R(x) as a ratio/product of polynomials.

**Q10. Vandermonde-style combinatorial identity** Σᵣ C(n,r)C(m,k−r) = C(n+m,k)
- Give a combinatorial (bijective) proof: interpret RHS as choosing k items from a set of n+m objects split into two groups of size n and m.
- Interpret LHS as summing over how many of the k chosen items come from the n-group (r) vs the m-group (k−r).
- Show both sides count the same thing, hence equal.

**Q11. Evaluate Sₙ, Tₙ, Uₙ via the perturbation method**
- Write Sₙ (or Tₙ, Uₙ) and also Sₙ₊₁, express the difference/relation by pulling out the first or last term.
- Re-index the shifted sum to match the original sum's form, then solve the resulting equation for Sₙ.
- Repeat the same pattern for Tₙ (with factor k) and Uₙ (with factor k²), reusing intermediate results where possible.

**Q12. Evaluate Σ(−1)ᵏ k/(4k²−1), k=1..n**
- Factor 4k²−1 = (2k−1)(2k+1) and use partial fractions to split the term into 1/(2k−1) and 1/(2k+1) pieces.
- Look for telescoping cancellation when alternating signs are included; sum the surviving boundary terms.

**Q13. Dirichlet (pigeonhole) box principle**
- Prove by contradiction: assume every box has < ⌈n/m⌉ objects, sum over all boxes, show total < n — contradiction (gives the "some box ≥ ⌈n/m⌉" part).
- Similarly assume every box has > ⌊n/m⌋ objects and derive a contradiction with total > n for the "some box ≤ ⌊n/m⌋" part.

**Q14. Show ⌈(2x+1)/2⌉ − ⌈(2x+1)/4⌉ + ⌊(2x+1)/4⌋ equals ⌊x⌋ or ⌈x⌉**
- Write x = n + f where n=⌊x⌋ and 0≤f<1, then consider cases based on the fractional part range (e.g., f<0.5 vs f≥0.5, or similar quarter-based splits from the /4 terms).
- Evaluate each floor/ceiling term explicitly in each case and simplify the full expression.
- Identify which case gives ⌊x⌋ and which gives ⌈x⌉, stating the exact condition on x (or its fractional part) for each.

**Q15. Prove/disprove ⌊x⌋+⌊y⌋+⌊x+y⌋ ≤ ⌊2x⌋+⌊2y⌋**
- Write x = ⌊x⌋+f₁, y=⌊y⌋+f₂ with 0≤f₁,f₂<1; reduce inequality to comparing ⌊f₁+f₂⌋ with ⌊2f₁⌋+⌊2f₂⌋.
- Check all cases of f₁,f₂ relative to 0.5 (four regions) to confirm the inequality always holds.
- Conclude it's true (prove), citing the case analysis as the proof.

---

## Tutorial 10 (Nov 26, 2026) — Graph Theory & Combinatorics

**Q1. Scheduling conflict graph (students/professors), minimum time slots**
- Model as a graph: professors are vertices, edge between two professors if a shared student requires both (conflict means can't be scheduled same slot).
- Minimum number of time slots = chromatic number of this conflict graph — find it by trial coloring or by finding the largest clique (lower bound) and a valid coloring (upper bound).
- Re-solve after removing the B–III and D–V constraints: rebuild the conflict graph with updated edges and recompute the chromatic number.

**Q2(a). If G is disconnected (≥2 vertices), then complement G′ is connected**
- Take any two vertices u,v in G. If they're in different components of G, they're non-adjacent in G, hence adjacent in G′ (direct edge).
- If u,v are in the same component of G, pick any vertex w in a different component; show u–w and w–v are edges in G′, giving a path u–w–v in G′.
- Conclude every pair of vertices is connected in G′ (directly or via a 2-path), so G′ is connected.

**Q2(b). Simple connected graph with n vertices has ≥ n−1 edges**
- Use induction on n: base case n=1 (0 edges needed) or n=2.
- Inductive step: remove a vertex and the edges incident to it; argue remaining graph still connected (or splits into ≥1 components) and apply hypothesis, then add back edges removed.
- Alternative: argue via spanning tree — any connected graph contains a spanning tree with exactly n−1 edges, so total edges ≥ n−1.

**Q2(c). Graph with n≥2 vertices and > C(n−1,2) edges is connected**
- Use parts (a) and (b) together: suppose G is disconnected; by (a), G′ is connected, so by (b), G′ has ≥ n−1 edges.
- Total possible edges = C(n,2); if G has > C(n−1,2) edges, show G′ would then have < n−1 edges — contradiction.
- Conclude G must be connected.

**Q3. Complete graph, n nodes — counting paths**
- (a) **Repetition allowed (nodes & edges):** each of the n steps from current node has (n−1) choices → (n−1)ⁿ paths.
- (b) **No immediate edge repeat:** first step has (n−1) choices, each subsequent step has (n−2) choices (can't reuse the edge just used) → (n−1)(n−2)^(n−1).
- (c) **No repeats except start = end (Hamiltonian circuits):** count permutations of remaining n−1 nodes → (n−1)! paths (adjust for direction/starting point conventions as needed).
- (d) **Time for brute force TSP on 15 nodes:** compute number of Hamiltonian cycles from (c) for n=15, multiply by 0.000001 seconds, convert to practical time units (hours/days/years).

**Q4(a). Existence/non-existence of specific simple graphs (draw if exists)**
- i. 6 vertices, 16 edges: check against max possible edges C(6,2)=15 — since 16>15, no simple graph exists.
- ii. 4 vertices, degree sequence (1,1,3,3): check handshake lemma (sum of degrees even) and feasibility via Erdős–Gallai or direct construction attempt.
- iii. 9 vertices, 6 edges, acyclic (forest): a forest with 9 vertices has at most 8 edges and can have fewer if multiple components; 6 edges acyclic is feasible — construct an example (e.g., a forest with 3 components).
- iv. Tree with 6 vertices, total degree 14: a tree has exactly n−1=5 edges, so total degree = 2×5=10, not 14 — no such tree exists.
- v. Connected, 6 vertices, 5 edges, with a cycle: 6 vertices connected needs ≥5 edges (tree); exactly 5 edges means it's a tree (acyclic) — so a connected graph with 6 vertices and only 5 edges having a cycle is impossible.

**Q4(b). Prove/disprove: acyclic graph with 10 vertices and 9 edges is connected**
- Use the fact that an acyclic graph (forest) with n vertices and n−1 edges is connected if and only if it is a single tree (not multiple components).
- Since 10 vertices and 9 edges = n−1 edges exactly, and an acyclic graph with n−1 edges must be a single tree (no cycles + edge count forces one component) — prove this via counting components and edges relationship (each component with cᵢ vertices contributes cᵢ−1 edges in a forest; total edges = n − (number of components), so edges=n−1 forces exactly 1 component).
- Conclude: the statement is **true** — such a graph must be connected.
