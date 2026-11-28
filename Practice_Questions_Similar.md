# CS 208 – Practice Questions (Similar to Tutorials 1, 9, 10 & Combinatorics Sheet)

---

## Set A — Induction & Well-Ordering (like Tutorial 1)

**A1.** Define a sequence by G(0) = 2, G(1) = 1, G(n) = G(n−1) + G(n−2) for n ≥ 2 (Lucas-type numbers).
Prove by ordinary induction that G(n) = F(n−1) + F(n+1) for all n ≥ 1, where F is the Fibonacci sequence.

**A2.** You have coins of denominations 3 and 5 only. Let Q(n) be the assertion "n cents can be made using only 3-cent and 5-cent coins." Prove using strong induction that Q(n) holds for all n ≥ 8. Then prove the same result using ordinary induction, and compare the number of base cases each method needs.

**A3.** Use strong induction to prove that every integer n ≥ 2 can be written as a product of primes (the existence part of the Fundamental Theorem of Arithmetic).

**A4.** Prove using the Well-Ordering Principle that there is no positive integer solution to x² = 2y² (i.e., √2 is irrational), using infinite descent on the smallest counterexample.

**A5.** Use the Well-Ordering Principle to prove that every nonnegative integer n can be written as n = 2q + r where 0 ≤ r < 2 (existence part of the division algorithm). Then convert your WOP proof into an equivalent induction proof.

---

## Set B — Recurrences, Master Theorem & Generating Functions (like Tutorial 9)

**B1.** Solve the following recurrences using (i) the Plug-and-Chug method, (ii) the Master Theorem, and (iii) the Akra–Bazzi formula where applicable. State p and Θ(n) for each.
- (a) T(n) = 3T(⌊n/2⌋) + n log n
- (b) T(n) = 2T(⌊n/2⌋) + 2T(⌊n/4⌋) + n²
- (c) T(n) = T(⌈2n/3⌉) + T(⌊n/3⌋) + 1

**B2.** Let C(x) = (x + x²)/(1 − x)⁴.
(a) Find the coefficient of xⁿ in C(x).
(b) Explain why C(x)/(1 − x) is the generating function for the partial sums of this coefficient sequence.
(c) Use parts (a) and (b) to derive a closed-form expression for Σₖ₌₀ⁿ k(k+1)/2.

**B3.** A robot can move forward by 1, 2, or 3 steps at a time (it may repeat any move any number of times, or take no steps at all). Let Wₙ be the number of distinct ways to describe a sequence of moves of total length n.
(a) Express the generating function W(x) = Σ Wₙxⁿ as a quotient of polynomials.
(b) Express W(x) using partial fractions.
(c) Write a closed-form expression for Wₙ.

**B4.** Define sₙ = 5sₙ₋₁ − 6sₙ₋₂ for n ≥ 2, with s₀ = 1, s₁ = 4. Find the generating function S(x) = Σ sₙxⁿ as a ratio of polynomials, and use partial fractions to find a closed form for sₙ.

---

## Set C — Combinatorial Identities & Floor/Ceiling (like the undated sheet)

**C1.** A coding platform's "Problem of the Day" streak grows according to: on day 0 and day 1, users have 0 streak points; starting day 2, the streak points pₙ equal 5 times the previous day's points plus 2 times the points from two days back, plus the day number. Write the linear recurrence for pₙ and express its generating function P(x) as a quotient/product of polynomials.

**C2.** Give a combinatorial proof for the identity: Σᵣ C(n,r)² = C(2n,n).

**C3.** Using the perturbation method, evaluate Vₙ = Σₖ₌₀ⁿ k·2ᵏ.

**C4.** Evaluate the sum Σₖ₌₁ⁿ 1/((2k−1)(2k+1)) using partial fractions and telescoping.

**C5.** Prove the pigeonhole-style claim: if n objects are placed into m boxes, then some box contains at most ⌊n/m⌋ objects and some box contains at least ⌈n/m⌉ objects. (State this as a self-contained proof, not just citing Q13 from the tutorial.)

**C6.** Show that the expression ⌊3x⌋ − ⌊x⌋ − ⌊2x⌋ is always either 0 or 1, and state exactly when each case occurs.

**C7.** Prove or disprove: ⌈x⌉ + ⌈y⌉ ≥ ⌈x + y⌉ for all real x, y.

---

## Set D — Graph Theory (like Tutorial 10)

**D1.** Six interns must each attend sessions with a subset of seven mentors:
I: {A,C,E}, II: {B,C,D}, III: {A,D,F}, IV: {E,F,G}, V: {B,E,G}, VI: {C,F}.
Each mentor can only meet one intern per time slot. Model this as a graph coloring problem and find the minimum number of time slots needed. What happens if Intern III no longer needs to meet F?

**D2.** (a) Prove that if a simple graph G is connected and has exactly n−1 edges (n vertices), then G has no cycles (i.e., it is a tree).
(b) Prove that a tree with n vertices has exactly n−1 leaves or fewer, and that it has at least 2 leaves if n ≥ 2.
(c) Using (a), prove that a graph with n vertices and n edges must contain at least one cycle.

**D3.** Consider a complete bipartite graph K_{m,n}.
(a) How many Hamiltonian paths does it have (as a function of m and n), assuming nodes/edges cannot repeat?
(b) For what values of m and n does K_{m,n} have a Hamiltonian cycle?
(c) If generating and checking one Hamiltonian path takes 0.00001 seconds, how long would brute-force search take for K_{10,10}?

**D4.** For each of the following, prove whether such a simple graph exists; if it exists, draw an example.
i. A simple graph with 5 vertices and 11 edges.
ii. A simple graph with 5 vertices of degrees 2, 2, 2, 3, 3.
iii. A tree with 7 vertices and total degree 12.
iv. A simple, connected, acyclic graph with 8 vertices and 8 edges.
v. A bipartite graph with 5 vertices and an odd cycle.

**D5.** Prove or disprove: a simple graph with n vertices and exactly n edges always contains exactly one cycle.

---

*Each question mirrors the structure and difficulty of one from your uploaded tutorials — want me to also generate step-by-step solving points for these new questions, the way I did for the original set?*
