# CS 208 — Mathematical Foundations of CS
## Solutions to Assignments 1–7

> Notation: `¬` not, `∧` and, `∨` or, `→` implies, `↔` iff, `C(n,k)` = binomial coefficient, `⌊x⌋` / `⌈x⌉` floor / ceiling, `x'` complement in Boolean algebra.
> Where the PDF text was ambiguous (e.g. the overline in Assignment 2 Q6), I followed the typeset page image.

---

# Assignment 1 — Proofs & Induction

### Q1. The bug in the bogus proof

The error is in the step

```
(a − b)(a + b) = (a − b)b   ⟹   a + b = b
```

Both sides were divided by **(a − b)**. Since the claim assumes a = b, we have a − b = 0, so this is **division by zero**, which is not a valid operation. Every step before it is fine, and the conclusion a + b = b (that is, 2b = b) is only reached through the illegal cancellation.

---

### Q2. AM–GM "proof"

**Objection.** The proof starts from the statement to be proved (marked "?≥") and works down to a true statement, (a−b)² ≥ 0. Deriving a true statement from the conclusion does not prove the conclusion, because the implications run the wrong way (the same style of argument can "prove" false things). The proof needs each step to be an implication in the direction *from known facts to the claim*, or each step must be an "iff".

**Fix (reverse the chain).** Let a, b ≥ 0.

1. (a − b)² ≥ 0 (square of a real number).
2. a² − 2ab + b² ≥ 0.
3. a² + 2ab + b² ≥ 4ab (add 4ab to both sides).
4. (a + b)² ≥ 4ab.
5. Both a + b ≥ 0 and 2√(ab) ≥ 0, and squaring is monotone on nonnegative numbers, so taking nonnegative square roots gives a + b ≥ 2√(ab).
6. Divide by 2: (a + b)/2 ≥ √(ab). ∎

(Each step in the student's chain is in fact reversible for a, b ≥ 0, so writing "⟺" between the lines would also have repaired it. The nonnegativity of a, b is exactly what justifies step 5.)

---

### Q3. If aⁿ is even then a is even (n > 0, a an integer)

**Proof by contradiction.** Suppose aⁿ is even but a is odd. The product of two odd integers is odd ((2j+1)(2k+1) = 2(2jk+j+k)+1). By induction on n, a¹ = a is odd and aⁿ⁺¹ = aⁿ·a is a product of odd numbers, so aⁿ is odd for every n ≥ 1. This contradicts "aⁿ is even". Hence a is even. ∎

---

### Q4. log₄ 6 is irrational

Suppose log₄ 6 = p/q with positive integers p, q (it is positive since 6 > 1). Then 4^(p/q) = 6, so 4^p = 6^q, i.e.

2^(2p) = 2^q · 3^q.

The right side is divisible by 3 (as q ≥ 1) but the left side is a power of 2 and is not. This contradicts unique prime factorisation. Hence log₄ 6 is irrational. ∎

---

### Q5(a). No positive-integer solution to 4a³ + 2b³ = c³ (Well Ordering Principle)

Suppose solutions exist. By WOP, choose a solution (a, b, c) in positive integers with **c smallest**.

* 4a³ + 2b³ is even, so c³ is even, so c is even: c = 2c₁.
* Then 4a³ + 2b³ = 8c₁³ ⟹ 2a³ + b³ = 4c₁³, so b³ is even, so b = 2b₁.
* Then 2a³ + 8b₁³ = 4c₁³ ⟹ a³ + 4b₁³ = 2c₁³, so a³ is even, so a = 2a₁.
* Then 8a₁³ + 4b₁³ = 2c₁³ ⟹ **4a₁³ + 2b₁³ = c₁³**.

So (a₁, b₁, c₁) is a positive solution with c₁ = c/2 < c, contradicting minimality of c. Hence no solution exists. ∎

### Q5(b). Every n ≥ 8 is a sum of 3's and 5's (WOP)

Suppose some n ≥ 8 is not representable, and let n be the **smallest** such. 8 = 3+5, 9 = 3+3+3, 10 = 5+5 are representable, so n ≥ 11. Then n − 3 ≥ 8 and n − 3 < n, so n − 3 is representable; adding one more 3 represents n. Contradiction. ∎

---

### Q6. 1 + r + r² + … + rⁿ = (rⁿ⁺¹ − 1)/(r − 1), r ≠ 1

**(a) Declare.** Proof by induction on n.

**(b) Hypothesis.** P(n): 1 + r + … + rⁿ = (rⁿ⁺¹ − 1)/(r − 1).

**(c) Base case.** n = 0: LHS = 1, RHS = (r − 1)/(r − 1) = 1 ✓. (For n = 1: 1 + r = (r² − 1)/(r − 1) = r + 1 ✓.)

**(d) Inductive step.** Assume P(n). Then

1 + r + … + rⁿ + rⁿ⁺¹ = (rⁿ⁺¹ − 1)/(r − 1) + rⁿ⁺¹
= (rⁿ⁺¹ − 1 + rⁿ⁺²− rⁿ⁺¹)/(r − 1)
= (rⁿ⁺² − 1)/(r − 1),

which is P(n + 1).

**(e) Conclusion.** By induction, P(n) holds for all n ≥ 0 (in particular for all n ≥ 1). ∎

---

### Q7. F(n−1)·F(n+1) − F(n)² = (−1)ⁿ for n ≥ 1

Induction on n. P(n): F(n−1)F(n+1) − F(n)² = (−1)ⁿ.

**Base n = 1:** F(0)F(2) − F(1)² = 0·1 − 1 = −1 = (−1)¹ ✓.

**Step.** Assume P(n), n ≥ 1. Using F(n+2) = F(n+1) + F(n):

F(n)F(n+2) − F(n+1)² = F(n)F(n+1) + F(n)² − F(n+1)².

Now F(n+1)² = F(n+1)·(F(n) + F(n−1)) = F(n+1)F(n) + F(n+1)F(n−1). Substituting,

F(n)F(n+2) − F(n+1)² = F(n)² − F(n+1)F(n−1) = −[F(n−1)F(n+1) − F(n)²] = −(−1)ⁿ = (−1)ⁿ⁺¹,

which is P(n + 1). ∎

---

### Q8. Envelopes: every k < 2ⁿ is a subset sum of {1, 2, …, 2ⁿ⁻¹}

**P(n):** for every integer 0 ≤ k < 2ⁿ, some subset of envelopes 0..n−1 totals exactly k.

**Base n = 1:** k ∈ {0, 1}. k = 0: empty subset. k = 1: {envelope 0} (contains 2⁰ = 1). ✓

**Step.** Assume P(n); let 0 ≤ k < 2ⁿ⁺¹ (envelopes 0..n are available).

* If k < 2ⁿ: by P(n), use envelopes 0..n−1.
* If 2ⁿ ≤ k < 2ⁿ⁺¹: then 0 ≤ k − 2ⁿ < 2ⁿ, so by P(n) some subset of envelopes 0..n−1 totals k − 2ⁿ. Add envelope n (2ⁿ rupees) to get k.

So P(n + 1) holds. ∎

---
# Assignment 2 — Logic & Boolean Algebra

### Q1. Teams of 4 or 7

n can be split into teams of 4 and 7 exactly when n = 4a + 7b with a, b ≥ 0.

**Answer:** n ∈ {4, 7, 8, 11, 12, 14, 15, 16} ∪ {n : n ≥ 18}.
Not possible: 1, 2, 3, 5, 6, 9, 10, 13, 17.

**Proof that every n ≥ 18 works (strong induction).** P(n): n is a sum of 4's and 7's.
* Base cases: 18 = 4+7+7, 19 = 4+4+4+7, 20 = 4·5, 21 = 7·3.
* Step: let n ≥ 22 and assume P(m) for all 18 ≤ m < n. Then n − 4 ≥ 18, so n − 4 is representable; add one team of 4.

**The small values.** 4, 7, 8, 11, 12, 14, 15, 16 are 4, 7, 4+4, 4+7, 4·3, 7+7, 4+4+7, 4·4.
For the others: 1, 2, 3 < 4. If n > 0 is representable then removing one team leaves a representable number (or 0), so n − 4 or n − 7 must be representable (or 0):
* 5 → 1, (7 too big): no. 6 → 2: no.
* 9 → 5 or 2: no. 10 → 6 or 3: no.
* 13 → 9 or 6: no. 17 → 13 or 10: no. ∎

---

### Q2. n ≤ 3^(n/3) for all n ≥ 0 (strong induction)

**Base cases n = 0, 1, 2, 3, 4:**
* 0 ≤ 1; 1 ≤ 3^(1/3) (since 1 ≤ 3);
* 2 ≤ 3^(2/3) ⟺ 2³ = 8 ≤ 9 = 3² ✓;
* 3 = 3^(3/3) ✓;
* 4 ≤ 3^(4/3) ⟺ 4³ = 64 ≤ 81 = 3⁴ ✓.

**Step.** Let n ≥ 5 and assume the claim for all smaller non-negative integers. Since n − 3 ≥ 2, the hypothesis gives n − 3 ≤ 3^((n−3)/3) = 3^(n/3)/3. Hence

3^(n/3) ≥ 3(n − 3) = 3n − 9 ≥ n  ⟺  2n ≥ 9,

which holds for n ≥ 5. ∎

---

### Q3. Negation of "The river is shallow or polluted"

Let S = "shallow", P = "polluted". The statement is S ∨ P. By De Morgan,

¬(S ∨ P) ≡ ¬S ∧ ¬P = "not shallow **and** not polluted" = "deep and unpolluted".

**Answer: (c).** Option (b) says the same thing in other words ("neither … nor"), (a) is only the trivial restatement "it is false that…", and (d) is ¬S ∨ ¬P = ¬(S ∧ P), the negation of "shallow **and** polluted", which is wrong (e.g. a shallow, unpolluted river makes (d) true but also makes the original statement true).

---

### Q4. "If A, then B" forms

(a) If there is sufficient water, then there is healthy plant growth.
(b) If there are further technological advances, then there is increased availability of information. (necessary condition = the consequent)
(c) If errors were introduced, then there was a modification of the program. ("only if" gives the consequent)
(d) If there are fuel savings, then there is good insulation or storm windows throughout.

---

### Q5. Infected machines

Statements: (a) D → C, (b) C → A, (c) ¬D → (¬B ∧ C), (d) A → (B ∨ ¬C).

*Suppose D is clean.* By (c), B is clean and C is infected. By (b), A is infected. Now (d) requires B infected or C clean — but B is clean and C is infected. Contradiction. So **D is infected**.

By (a), C is infected. By (b), A is infected. By (d), A infected ⟹ B infected or C clean; C is infected, so **B is infected**.

**Conclusion: all four machines A, B, C, D are infected.**

---

### Q6. Validity of A ∧ (B → C) ∧ [(A ∧ B) → (D ∨ ¬C)] ∧ B → D

Assume the antecedent is true, i.e. all of the following hold:
1. A
2. B → C
3. (A ∧ B) → (D ∨ ¬C)
4. B

Then:
5. C — modus ponens on 2, 4.
6. A ∧ B — from 1, 4.
7. D ∨ ¬C — modus ponens on 3, 6.
8. ¬C is false (by 5), so D — disjunctive syllogism on 7.

So whenever the antecedent is true, D is true; the implication can never be false. Hence the statement is **valid**. ∎

---

### Q7. Truth table for A → (B → C) ↔ (A ∧ B) → C

| A | B | C | B→C | A→(B→C) | A∧B | (A∧B)→C | ↔ |
|---|---|---|-----|---------|-----|---------|---|
| T | T | T | T | T | T | T | **T** |
| T | T | F | F | F | T | F | **T** |
| T | F | T | T | T | F | T | **T** |
| T | F | F | T | T | F | T | **T** |
| F | T | T | T | T | F | T | **T** |
| F | T | F | F | T | F | T | **T** |
| F | F | T | T | T | F | T | **T** |
| F | F | F | T | T | F | T | **T** |

The final column is all T, so the formula is valid. ∎

---

### Q8. Negation of "Everybody loves somebody sometime"

Original: **∀x ∃y ∃t  Loves(x, y, t)**.

Negation: ¬∀x ∃y ∃t L(x,y,t) ≡ ∃x ¬∃y ∃t L ≡ ∃x ∀y ∀t ¬L(x,y,t).

In words: "There is somebody who, for every person and at every time, does not love them" — i.e. **"Somebody hates everybody all the time"** (reading "hates" as "does not love").

**Answer: (d).**

---

### Q9. Is (∀x)[P(x) ∨ Q(x)] → (∀x)P(x) ∨ (∀x)Q(x) valid?

**No.** Counter-model: domain = {1, 2}, P(1) = T, P(2) = F, Q(1) = F, Q(2) = T. (Or: domain ℤ, P = "is even", Q = "is odd".)
Then ∀x[P ∨ Q] is true (each element satisfies one of them), but ∀xP is false and ∀xQ is false, so the right side is false. The implication is false in this interpretation, so the formula is not valid.

---

### Q10. Boolean algebra identities

**(a) x + y' = x + (x'·y + x·y)'**

RHS: x'y + xy = (x' + x)y  (distributive)
 = 1·y  (complement law)
 = y  (identity).
So (x'y + xy)' = y', and RHS = x + y' = LHS. ∎

**(b) (x + y)'·z + x'·y·z = x'·z**

(x+y)' = x'·y'  (De Morgan), so
LHS = x'y'z + x'yz
 = x'z(y' + y)  (distributive)
 = x'z·1  (complement)
 = x'z  (identity). ∎

**(c) xy' + yz' + zx' = x'y + y'z + z'x**

Consensus theorem: ab + a'c = ab + a'c + bc, because bc = bc(a + a') = abc + a'bc, which is absorbed by ab and a'c.

Apply it to the LHS three times:
* a = x, b = y', c = z: xy' + x'z adds y'z;
* a = y, b = z', c = x: yz' + y'x adds z'x;
* a = z, b = x', c = y: zx' + z'y adds x'y.

So LHS = xy' + yz' + zx' + y'z + z'x + x'y (all six terms).

By the same argument applied to the RHS (a = x', b = y, c = z' etc., using the symmetric roles), the RHS also equals the same six-term sum:
RHS = x'y + y'z + z'x + xy' + yz' + zx'.

Hence LHS = RHS (both equal "x, y, z are not all equal"). ∎

---

# Assignment 3 — Sets, Functions & Cardinality

### Q1. A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C)

x ∈ A ∪ (B ∩ C)
⟺ x ∈ A or (x ∈ B and x ∈ C)
⟺ (x ∈ A or x ∈ B) and (x ∈ A or x ∈ C)  (distributivity of "or" over "and")
⟺ x ∈ A ∪ B and x ∈ A ∪ C
⟺ x ∈ (A ∪ B) ∩ (A ∪ C). ∎

### Q2. Power sets

**(a)** S ∈ pow(A ∩ B) ⟺ S ⊆ A ∩ B ⟺ (S ⊆ A and S ⊆ B) ⟺ S ∈ pow(A) and S ∈ pow(B) ⟺ S ∈ pow(A) ∩ pow(B). ∎

**(b)** Let S ∈ pow(A) ∪ pow(B). Then S ⊆ A or S ⊆ B; in either case S ⊆ A ∪ B, so S ∈ pow(A ∪ B). ∎
(The reverse inclusion fails: A = {1}, B = {2}: {1,2} ∈ pow(A ∪ B) but is in neither pow(A) nor pow(B).)

### Q3. A × B and C × D disjoint ⟹ A, C disjoint or B, D disjoint

Contrapositive: suppose A ∩ C ≠ ∅ and B ∩ D ≠ ∅. Pick a ∈ A ∩ C and b ∈ B ∩ D. Then (a, b) ∈ A × B and (a, b) ∈ C × D, so A × B and C × D are not disjoint. ∎

### Q4. Real functions

| | Function | Classification | Reason |
|---|---|---|---|
| (a) | x² | neither | f(1) = f(−1); no negative outputs |
| (b) | x³ | **bijection** | strictly increasing, onto ℝ (cube root exists) |
| (c) | sin x | neither | periodic (sin 0 = sin π); range is [−1, 1] |
| (d) | x sin x | surjection, not bijection | f(0) = f(π) = 0 so not injective; continuous, and at x = 2πk + π/2 it is ≈ +2πk, at x = 2πk + 3π/2 it is ≈ −2πk, so it is unbounded both ways and by the IVT hits every real |
| (e) | eˣ | injection, not bijection | strictly increasing; only positive outputs |

### Q5. Total injective function that is not a bijection

A = ℕ, R = {(n, n+1) : n ∈ ℕ}, i.e. f(n) = n + 1. Every n has exactly one image (total function), distinct n give distinct images (injective), but 0 has no preimage, so it is not surjective and not a bijection.

### Q6. Composition

**(a)** Let g∘f be a bijection.
* *f is a total injection:* g∘f is defined on all of A, so f(a) must be defined for every a (f total). If f(a₁) = f(a₂), then g(f(a₁)) = g(f(a₂)), so a₁ = a₂ by injectivity of g∘f.
* *g is a surjection:* given c ∈ C, surjectivity of g∘f gives a ∈ A with g(f(a)) = c; then b = f(a) ∈ B satisfies g(b) = c. ∎

**(b)** Take A = B = C = ℕ, f(n) = n + 1 (total injection), g = identity (bijection). Then g∘f = f, which is not surjective (0 is missed), so it is not a bijection.

### Q7. All functions on X = {a, b}

Write a function as the set of its pairs.

**Partial functions (9):** each of a, b is either undefined or sent to a or b:
1. ∅
2. {a→a}
3. {a→b}
4. {b→a}
5. {b→b}
6. {a→a, b→a}
7. {a→a, b→b}
8. {a→b, b→a}
9. {a→b, b→b}

**(Total) functions (4):** #6, #7, #8, #9.

**Injective functions:** #7 (identity) and #8 (swap). (If partial injective maps are allowed, add ∅ and the four one-pair maps #2–#5, giving 7.)

**Surjective functions:** #7 and #8 (a surjection onto a 2-element set from a 2-element set must be a bijection).

### Q8. Two uncountable sets with no bijection

A = ℝ and B = pow(ℝ). B is uncountable (it contains a copy of ℝ via singletons), and by Cantor's theorem there is no surjection from any set S onto pow(S) (the set {s : s ∉ f(s)} is missed), so there is no bijection between ℝ and pow(ℝ).

### Q9. Cardinalities

(a) **Countably infinite.** The even integers > 10¹⁰⁰ are 10¹⁰⁰ + 2k, k ≥ 1; the map k ↦ 10¹⁰⁰ + 2k is a bijection from ℤ⁺.

(b) **Finite.** The interval has 10¹⁰ − 10 + 1 = 10¹⁰ − 9 elements, so the power set has 2^(10¹⁰ − 9) elements.

(c) **Uncountable.** U ⊆ U ∪ D; a superset of an uncountable set is uncountable (a countable set cannot contain an uncountable one).

(d) **Uncountable.** If U − D were countable then U ⊆ (U − D) ∪ D would be a union of two countable sets, hence countable — contradiction.

---
# Assignment 4 — Strings, Recurrences & Counting

### Q1. String reversal

Recall: λ ∈ A\*; if a ∈ A and s ∈ A\* then ⟨a, s⟩ ∈ A\*. Concatenation: λ·t ::= t, ⟨a, s⟩·t ::= ⟨a, s·t⟩.

**(a)** rev(λ) ::= λ;  rev(⟨a, s⟩) ::= rev(s) · ⟨a, λ⟩  (append the one-letter string a at the end).

**(b)** Claim: rev(s·t) = rev(t)·rev(s). Structural induction on s.

*Lemma:* t·λ = t. (t = λ: λ·λ = λ. t = ⟨a,t'⟩: ⟨a,t'⟩·λ = ⟨a, t'·λ⟩ = ⟨a, t'⟩ by IH.)

*Base s = λ:* rev(λ·t) = rev(t). RHS: rev(t)·rev(λ) = rev(t)·λ = rev(t) ✓.

*Step s = ⟨a, s'⟩,* assuming rev(s'·t) = rev(t)·rev(s'):

rev(⟨a,s'⟩·t) = rev(⟨a, s'·t⟩)
 = rev(s'·t)·⟨a,λ⟩   (def. of rev)
 = (rev(t)·rev(s'))·⟨a,λ⟩   (IH)
 = rev(t)·(rev(s')·⟨a,λ⟩)   (associativity)
 = rev(t)·rev(⟨a,s'⟩). ∎

---

### Q2. Recursive definitions

**(a)** S = {2ᵏ3ᵐ5ⁿ}: 
* Base: 1 ∈ S.
* Constructor: if x ∈ S then 2x, 3x, 5x ∈ S.

**(b)** 2ᵏ·3^(2k+m)·5^(m+n) = (2·3²)ᵏ·(3·5)ᵐ·5ⁿ = 18ᵏ·15ᵐ·5ⁿ:
* Base: 1 ∈ S.
* Constructor: if x ∈ S then 18x, 15x, 5x ∈ S.

**(c)** S = {(a, b) ∈ ℤ² : 3 | (a − b)}:
* Base: (0, 0) ∈ S.
* Constructor: if (a, b) ∈ S then (a+1, b+1), (a−1, b−1), (a+3, b), (a−3, b) ∈ S.

*Why this works:* each rule preserves a − b mod 3, so only members of S are generated. Conversely, for (a,b) with a − b = 3j, move diagonally from (0,0) to (b,b) with ±(1,1) steps, then shift the first coordinate by ±3 exactly |j| times to reach (a, b).

---

### Q3. #c(s·t) = #c(s) + #c(t)

Structural induction on s.

*Base s = λ:* λ·t = t, so #c(λ·t) = #c(t) = 0 + #c(t) = #c(λ) + #c(t) ✓.

*Step s = ⟨a, s'⟩,* assuming #c(s'·t) = #c(s') + #c(t). Since ⟨a,s'⟩·t = ⟨a, s'·t⟩:
* If a ≠ c: #c(s·t) = #c(s'·t) = #c(s') + #c(t) = #c(s) + #c(t) (because #c(s) = #c(s')).
* If a = c: #c(s·t) = 1 + #c(s'·t) = 1 + #c(s') + #c(t) = #c(s) + #c(t). ∎

---

### Q4. Perturbation method

Since (−1)^(n−k) = (−1)ⁿ(−1)ᵏ, define
Aₙ = Σₖ₌₀ⁿ (−1)ᵏ, Bₙ = Σₖ₌₀ⁿ (−1)ᵏ k, Cₙ = Σₖ₌₀ⁿ (−1)ᵏ k²,
so Sₙ = (−1)ⁿAₙ, Tₙ = (−1)ⁿBₙ, Uₙ = (−1)ⁿCₙ.

**Sₙ.** Perturb: Aₙ + (−1)ⁿ⁺¹ = Aₙ₊₁ = 1 + Σₖ₌₁ⁿ⁺¹(−1)ᵏ = 1 − Aₙ.
So 2Aₙ = 1 + (−1)ⁿ, Aₙ = (1 + (−1)ⁿ)/2, and

**Sₙ = (1 + (−1)ⁿ)/2** — equal to 1 for even n, 0 for odd n.

**Tₙ.** Bₙ + (−1)ⁿ⁺¹(n+1) = Bₙ₊₁ = Σₖ₌₀ⁿ (−1)ᵏ⁺¹(k+1) = −Bₙ − Aₙ.
So 2Bₙ = (−1)ⁿ(n+1) − Aₙ, and

Tₙ = (−1)ⁿBₙ = [ (n+1) − (1+(−1)ⁿ)/2 ] / 2 , i.e. **Tₙ = ⌈n/2⌉**
(n/2 for even n, (n+1)/2 for odd n). Check: T₁ = 1, T₂ = 1, T₃ = 2 ✓.

**Uₙ.** Cₙ + (−1)ⁿ⁺¹(n+1)² = Cₙ₊₁ = Σₖ₌₀ⁿ(−1)ᵏ⁺¹(k+1)² = −Cₙ − 2Bₙ − Aₙ.
So 2Cₙ = −2Bₙ − Aₙ + (−1)ⁿ(n+1)². Substituting 2Bₙ = (−1)ⁿ(n+1) − Aₙ:

2Cₙ = −(−1)ⁿ(n+1) + Aₙ − Aₙ + (−1)ⁿ(n+1)² = (−1)ⁿ n(n+1),

so Cₙ = (−1)ⁿ n(n+1)/2 and

**Uₙ = n(n+1)/2.** Check: U₂ = 0 − 1 + 4 = 3 ✓, U₃ = 1 − 4 + 9 = 6 ✓.

---

### Q5. Σₖ₌₁ⁿ (−1)ᵏ k/(4k² − 1)

Partial fractions: k/(4k² − 1) = k/((2k−1)(2k+1)) = ¼[1/(2k−1) + 1/(2k+1)] (since the bracket equals 4k/(4k²−1)).

Σ (−1)ᵏ[1/(2k−1) + 1/(2k+1)]: shift the second part (j = k+1):
Σₖ₌₁ⁿ (−1)ᵏ/(2k+1) = −Σⱼ₌₂ⁿ⁺¹ (−1)ʲ/(2j−1).
Adding to Σₖ₌₁ⁿ (−1)ᵏ/(2k−1), everything cancels except the first term of the first sum and the last term of the second:

= (−1)¹/1 − (−1)ⁿ⁺¹/(2n+1) = −1 + (−1)ⁿ/(2n+1).

Therefore

**Σₖ₌₁ⁿ (−1)ᵏ k/(4k² − 1) = −1/4 + (−1)ⁿ / (4(2n+1)).**

Check: n = 1: −1/3 ✓ (−1/4 − 1/12). n = 2: −1/3 + 2/15 = −1/5 ✓ (−1/4 + 1/20).

---

### Q6. Dirichlet box (pigeonhole) principle

Let the boxes contain x₁, …, x_m objects, Σxᵢ = n.

*Some box has ≥ ⌈n/m⌉:* suppose every xᵢ ≤ ⌈n/m⌉ − 1 < n/m (as ⌈y⌉ − 1 < y). Then n = Σxᵢ < m·(n/m) = n, contradiction.

*Some box has ≤ ⌊n/m⌋:* suppose every xᵢ ≥ ⌊n/m⌋ + 1 > n/m. Then n = Σxᵢ > n, contradiction. ∎

---

### Q7. ⌈(2x+1)/2⌉ − ⌈(2x+1)/4⌉ + ⌊(2x+1)/4⌋

Write E for the expression, x = n + f with n = ⌊x⌋, 0 ≤ f < 1.

* Since ⌈y⌉ − ⌊y⌋ = 1 if y ∉ ℤ and 0 if y ∈ ℤ: E = ⌈x + ½⌉ − I, where I = 1 unless (2x+1)/4 ∈ ℤ, i.e. unless x = 2m − ½ (that is, f = ½ and n odd).
* ⌈x + ½⌉ = n + 1 if 0 ≤ f ≤ ½, and n + 2 if ½ < f < 1.

Cases:

| fractional part f, and n | E | equals |
|---|---|---|
| f = 0 | n | ⌊x⌋ = ⌈x⌉ |
| 0 < f < ½ | n | ⌊x⌋ |
| f = ½, n even | n | ⌊x⌋ |
| f = ½, n odd | n + 1 | ⌈x⌉ |
| ½ < f < 1 | n + 1 | ⌈x⌉ |

So E is always ⌊x⌋ or ⌈x⌉. It equals **⌊x⌋** when frac(x) < ½, or frac(x) = ½ with ⌊x⌋ even; it equals **⌈x⌉** when frac(x) > ½, or frac(x) = ½ with ⌊x⌋ odd. In other words, E is "round x to the nearest integer, with ties going to the even integer." ∎

(Spot checks: x = 0.5 → 0; x = 1.5 → 2; x = 0.7 → 1; x = 0.3 → 0.)

---

### Q8. ⌊x⌋ + ⌊y⌋ + ⌊x+y⌋ ≤ ⌊2x⌋ + ⌊2y⌋ — **True**

Write x = a + f, y = b + g with a, b integers and 0 ≤ f, g < 1. Then
* LHS = a + b + ⌊x+y⌋ = 2a + 2b + ⌊f + g⌋,
* RHS = 2a + 2b + ⌊2f⌋ + ⌊2g⌋.

So we need ⌊f+g⌋ ≤ ⌊2f⌋ + ⌊2g⌋. Here ⌊f+g⌋ ∈ {0, 1}. If it is 0, the claim holds since the RHS ≥ 0. If it is 1 then f + g ≥ 1, so max(f, g) ≥ ½, so ⌊2f⌋ ≥ 1 or ⌊2g⌋ ≥ 1, and the RHS ≥ 1. ∎

---

# Assignment 5 — Counting & Asymptotics

### Q1. Numbers in [1, 10⁹] containing the digit 1

Consider 0 … 999,999,999 as 9-digit strings (leading zeros allowed). Strings with **no** digit 1: 9⁹ = 387,420,489 (this includes 0). So strings containing a 1: 10⁹ − 9⁹ = 612,579,511. These are all in [1, 10⁹ − 1]. The number 10⁹ = 1,000,000,000 also contains a 1.

**Answer: 612,579,512** (612,579,511 if 10⁹ itself is not counted).

### Q2. Books bijection

Let the chosen books have positions p₁ < p₂ < … < p₆ in {1,…,20} with pᵢ₊₁ − pᵢ ≥ 2 (no two adjacent).

**Map:** qᵢ = pᵢ − (i − 1). Then qᵢ₊₁ − qᵢ = (pᵢ₊₁ − pᵢ) − 1 ≥ 1, so q₁ < q₂ < … < q₆, with 1 ≤ q₁ and q₆ = p₆ − 5 ≤ 15. Send the selection to the 15-bit string with ones exactly at positions q₁, …, q₆ (six ones).

**Inverse:** given a 15-bit string with ones at q₁ < … < q₆, set pᵢ = qᵢ + (i − 1). Then pᵢ₊₁ − pᵢ = qᵢ₊₁ − qᵢ + 1 ≥ 2 and p₆ = q₆ + 5 ≤ 20, a valid selection.

The two maps are inverse to each other, so this is a bijection. (Hence the count is C(15, 6).)

### Q3. Three distinct numbers from 1..15 with sum divisible by 3

Residues mod 3: five numbers each with residue 0, 1, 2. A sum is ≡ 0 (mod 3) iff the residues are all equal (0+0+0, 1+1+1, 2+2+2 ≡ 0) or all different (0+1+2 ≡ 0).
* All same residue: 3 · C(5,3) = 3 · 10 = 30.
* One of each: 5 · 5 · 5 = 125.

**Total = 155.**

### Q4. 2n + 1 numbers from {1,…,4n} ⟹ two differ by 2

**Holes (2n of them):** for j = 0, …, n − 1, the holes
Hⱼ = {4j+1, 4j+3} and H'ⱼ = {4j+2, 4j+4}.
These partition {1,…,4n}.

**Pigeons:** the 2n + 1 selected numbers.

**Rule:** each selected number goes into the unique hole containing it.

Since 2n + 1 > 2n, some hole receives two distinct selected numbers; the two members of any hole differ by exactly 2. ∎

### Q5. Subsequence sum divisible by 100

Define prefix sums s₀ = 0, sₖ = k₁ + … + kₖ for k = 1..101. 

**Pigeons:** s₀, s₁, …, s₁₀₁ (102 values). **Holes:** the 100 residues mod 100. **Rule:** sₖ goes into the hole sₖ mod 100.

Two pigeons share a hole: sₘ ≡ sₙ (mod 100) with 0 ≤ m < n ≤ 101. Then sₙ − sₘ = kₘ₊₁ + … + kₙ ≡ 0 (mod 100). ∎

### Q6. Days avoided (Inclusion–Exclusion)

Let A₂, A₃, A₅ be the days among 1..300 divisible by 2, 3, 5.
|A₂| = 150, |A₃| = 100, |A₅| = 60;
|A₂∩A₃| = 300/6 = 50, |A₂∩A₅| = 300/10 = 30, |A₃∩A₅| = 300/15 = 20;
|A₂∩A₃∩A₅| = 300/30 = 10.

|A₂ ∪ A₃ ∪ A₅| = 150 + 100 + 60 − 50 − 30 − 20 + 10 = **220 days avoided** (so 80 days actually worked).

### Q7. Vandermonde's identity: Σᵣ₌₀ⁿ C(n,r)·C(m,k−r) = C(n+m, k)

(The "r−0" in the problem is r = 0; terms with k − r < 0 or k − r > m are 0.)

**Question:** in how many ways can a committee of k people be chosen from n men and m women?

* **Direct count:** the group has n + m people, so C(n+m, k) ways.
* **Split by the number r of men on the committee:** choose the r men in C(n, r) ways and the other k − r members from the women in C(m, k−r) ways; sum over r = 0..n.

Both count the same set of committees, so the two expressions are equal. ∎

### Q8. Factorial comparisons

(a) **True.** n! ≤ 1·(n+1)! for all n ≥ 0 (since (n+1)! = (n+1)·n! ≥ n!), so n! = O((n+1)!) with c = 1, n₀ = 0.

(b) **False.** (n+1)!/n! = n + 1 is unbounded: for any constant c, once n ≥ c we get (n+1)! = (n+1)·n! > c·n!. So (n+1)! ≠ O(n!).

(c) **False.** Θ requires both n! = O((n+1)!) and (n+1)! = O(n!); the second fails by (b).

### Q9. Smallest c and then smallest n₀ with f(n) ≤ c·g(n) for all n ≥ n₀

(a) f = ½n², g = n: need n²/2 ≤ cn ⟺ n ≤ 2c, which fails for large n. **c = ∞.**

(b) f = n, g = n ln n: need n ≤ c n ln n ⟺ 1 ≤ c ln n. c = 1 works once ln n ≥ 1, i.e. n ≥ e. ln 2 ≈ 0.69 < 1 but ln 3 ≈ 1.10 ≥ 1. **c = 1, n₀ = 3.**

(c) f = 2ⁿ, g = n⁴ ln n: exponential beats any polynomial-times-log, so f/g → ∞. **c = ∞.**

(d) f(n) = 3 sin(π(n−1)/100) + 2 takes values in [−1, 5]; its maximum 5 is attained when (n−1)/100 = ½ + 2j, i.e. n = 51, 251, … (infinitely often). We need f(n) ≤ c·0.2 for all large n, so 5 ≤ 0.2c, c ≥ 25. With c = 25: f(n) ≤ 5 = 25·0.2 for every n ≥ 1 (and |f(n)| ≤ 5 as well). **c = 25, n₀ = 1.**

---
# Assignment 6 — Recurrences & Generating Functions

### Q1. Divide-and-conquer recurrences

Akra–Bazzi form: T(n) = Σ aᵢ T(bᵢn + hᵢ(n)) + g(n), with p defined by Σ aᵢ bᵢᵖ = 1, and T(n) = Θ( nᵖ (1 + ∫₁ⁿ g(u)/u^(p+1) du) ).

#### (a) T(n) = 4T(⌊n/3⌋) + n²

**Plug-and-chug** (n = 3ᵏ, so floors are exact):
T(n) = n² + 4T(n/3) = n² + 4(n/3)² + 4²T(n/9) = … = n² Σᵢ₌₀^(k−1) (4/9)ⁱ + 4ᵏ·T(1)
= n² · (1 − (4/9)ᵏ)/(1 − 4/9) + 4ᵏ.
Since 4ᵏ = n^(log₃4) and n²(4/9)ᵏ = 4ᵏ:

**T(n) = (9/5)n² − (4/5)·n^(log₃ 4)**  (check: T(3) = 13 = 81/5 − 16/5 ✓), so T(n) = Θ(n²).

**Master theorem:** a = 4, b = 3, f(n) = n². n^(log₃4) ≈ n^1.26, and f(n) = Ω(n^(1.26+ε)). Regularity: 4·(n/3)² = (4/9)n² ≤ c·n² with c = 4/9 < 1 ✓. Case 3 ⟹ **Θ(n²)**.

**Akra–Bazzi:** a₁ = 4, b₁ = 1/3, h₁(n) = ⌊n/3⌋ − n/3 (|h₁| ≤ 1), g(n) = n². Solve 4·(1/3)ᵖ = 1 ⟹ **p = log₃ 4 ≈ 1.262**.
∫₁ⁿ u²/u^(p+1) du = ∫₁ⁿ u^(1−p) du = (n^(2−p) − 1)/(2 − p), so T(n) = Θ(nᵖ · n^(2−p)) = **Θ(n²)**.

#### (b) T(n) = T(⌈n/4⌉) + T(⌊3n/4⌋) + n

**Plug-and-chug / recursion tree:** the subproblem sizes in each level add up to about n, so every level contributes ≈ n work. The shallowest leaf is at depth ≈ log₄ n and the deepest at depth ≈ log_(4/3) n, so
n·log₄ n ≲ T(n) ≲ n·log_(4/3) n, i.e. T(n) = Θ(n log n). (Ignoring floors, the exact leading behaviour is T(n) ≈ n ln n / H with H = ¼ln4 + ¾ln(4/3) ≈ 0.562, about 1.78·n ln n.)

**Master theorem:** not applicable (two subproblems of different sizes).

**Akra–Bazzi:** a₁ = a₂ = 1, b₁ = 1/4, b₂ = 3/4, h₁(n) = ⌈n/4⌉ − n/4, h₂(n) = ⌊3n/4⌋ − 3n/4, g(n) = n. Solve (1/4)ᵖ + (3/4)ᵖ = 1 ⟹ **p = 1**. Then
T(n) = Θ( n(1 + ∫₁ⁿ u/u² du) ) = Θ( n(1 + ln n) ) = **Θ(n log n)**.

#### (c) T(n) = 2T(⌊n/4 + √n⌋) + 1

**Plug-and-chug:** if we first ignore the √n term (n = 4ᵏ): T(n) = 1 + 2T(n/4) = 1 + 2 + 4 + … + 2^(k−1) + 2ᵏ·T(1) = (2ᵏ − 1) + 2ᵏ = **2√n − 1**. The √n perturbation only shifts the arguments slightly and does not change the order (see Akra–Bazzi).

**Master theorem:** not applicable as stated (the argument n/4 + √n is not of the form n/b). For the unperturbed recurrence 2T(n/4) + 1 it would give case 1: Θ(√n).

**Akra–Bazzi:** a₁ = 2, b₁ = 1/4, h₁(n) = ⌊n/4 + √n⌋ − n/4 = O(√n) (which is O(n/log²n), as required), g(n) = 1. Solve 2·(1/4)ᵖ = 1 ⟹ 4ᵖ = 2 ⟹ **p = 1/2**.
T(n) = Θ( √n (1 + ∫₁ⁿ u^(−3/2) du) ) = Θ( √n (1 + 2 − 2/√n) ) = **Θ(√n)**.

---

### Q2. S(x) = (x² + x)/(1 − x)³

**(a)** 1/(1−x)³ = Σ C(n+2, 2)xⁿ. So
[xⁿ] x²/(1−x)³ = C(n, 2) and [xⁿ] x/(1−x)³ = C(n+1, 2). Hence

[xⁿ]S(x) = C(n,2) + C(n+1,2) = n(n−1)/2 + n(n+1)/2 = **n²**.

**(b)** 1/(1−x) = 1 + x + x² + …, and multiplying a series by it replaces each coefficient by the running sum of all coefficients up to that point: [xⁿ] S(x)/(1−x) = Σₖ₌₀ⁿ [xᵏ]S(x) = Σₖ₌₀ⁿ k² = Σₖ₌₁ⁿ k² (by part (a)).

**(c)** S(x)/(1−x) = (x² + x)/(1−x)⁴ and 1/(1−x)⁴ = Σ C(n+3, 3)xⁿ. So

Σₖ₌₁ⁿ k² = [xⁿ] = C(n+1, 3) + C(n+2, 3)
= (n+1)n(n−1)/6 + (n+2)(n+1)n/6
= n(n+1)[(n−1) + (n+2)]/6
= **n(n+1)(2n+1)/6**. ∎

---

### Q3. Super Sam

Generating function for each source of mishaps (xⁿ counts n mishaps):
* (a) shirt: 0 or 1 time: 1 + x
* (b) back: 0 or 1 time: 1 + x
* (c) knee: 0, 1, 2, …: 1/(1 − x)
* (d) joke: 0, 2, 4, …: 1/(1 − x²)

**(a)** T(x) = (1+x)² / ((1−x)(1−x²)) = (1+x)² / ((1−x)²(1+x)) = **(1 + x)/(1 − x)²**.

**(b)** Partial fractions: 1 + x = 2 − (1 − x), so
T(x) = **2/(1−x)² − 1/(1−x)**.

**(c)** [xⁿ]: 2(n+1) − 1, so **Tₙ = 2n + 1**. Check: T₀ = 1, T₃ = 7 ✓.

---

### Q4. r₀ = 1, rₙ = 7rₙ₋₁ + n + 1 (n > 0)

R(x) − 1 = Σₙ≥₁ (7rₙ₋₁ + n + 1)xⁿ = 7xR(x) + [Σₙ≥₀ (n+1)xⁿ − 1] = 7xR(x) + 1/(1−x)² − 1.

So R(x)(1 − 7x) = 1/(1−x)², giving

**R(x) = 1 / ((1 − 7x)(1 − x)²).**

Check: r₁ = 9, r₂ = 66; the series gives x¹: 7 + 2 = 9 ✓, x²: 49 + 14 + 3 = 66 ✓.

---

### Q5. Viral video

**(a)** r₀ = 0, r₁ = 0, and for n ≥ 2

**rₙ = 7rₙ₋₁ + 4rₙ₋₂ + (n + 1).** (Check r₂ = 3 ✓.)

**(b)** R(x) = Σₙ≥₂ (7rₙ₋₁ + 4rₙ₋₂ + n + 1)xⁿ. Since r₀ = r₁ = 0, Σₙ≥₂ rₙ₋₁xⁿ = xR(x) and Σₙ≥₂ rₙ₋₂xⁿ = x²R(x). Also Σₙ≥₂ (n+1)xⁿ = 1/(1−x)² − 1 − 2x. So

R(x)(1 − 7x − 4x²) = 1/(1−x)² − 1 − 2x.

Compute 1/(1−x)² − 1 − 2x = [1 − (1+2x)(1−x)²]/(1−x)² = [1 − (1 − 3x² + 2x³)]/(1−x)² = x²(3 − 2x)/(1−x)². Hence

**R(x) = x²(3 − 2x) / ((1 − x)²(1 − 7x − 4x²)).**

Check: the x² coefficient is 3 ✓; the x³ coefficient is 3·9 − 2 = 25 = 7·3 + 4·0 + 4 ✓.

---

# Assignment 7 — Graphs & Order Relations

### Q1.

**(a)** Let G be disconnected and let x ≠ y be vertices of G′.
* If x, y are *not* adjacent in G, they are adjacent in G′ — done.
* If x, y *are* adjacent in G, they lie in the same component. Since G is disconnected there is a vertex z in another component, so z is adjacent to neither x nor y in G; hence x–z–y is a path in G′.

Thus any two vertices of G′ are joined by a path: G′ is connected. ∎

**(b)** Start with n isolated vertices (n components) and add the edges of the graph one at a time. Adding an edge merges at most two components, so it reduces the number of components by at most 1. To end with 1 component (connected) at least n − 1 edges are needed. ∎

**(c)** Let G be simple with n ≥ 2 vertices and more than C(n−1, 2) edges. Suppose G is not connected. By (a), G′ is connected, so by (b) G′ has ≥ n − 1 edges. Then

e(G) = C(n,2) − e(G′) ≤ C(n,2) − (n−1) = (n−1)(n−2)/2 = C(n−1, 2),

contradicting e(G) > C(n−1, 2). So G is connected. ∎

---

### Q2. Scheduling as graph colouring

Make a vertex for each professor, and join two professors if some student must see both (they can't share a time slot). The minimum number of slots is the chromatic number.

**Original requirements.** Edges from each student:
I: AB, AD, BD · II: BC, BF, CF · III: AB, AD, AG, BD, BG, DG · IV: EG · V: DE, DF, EF.

{A, B, D, G} is a clique (student III), so **at least 4** slots are needed. 4 suffice:

| Slot | Professors |
|---|---|
| 1 | A, C, E |
| 2 | B |
| 3 | D |
| 4 | F, G |

(no student needs both professors in the same slot: A–C, A–E, C–E, F–G are never required together). **Minimum = 4.**

**After the changes** (III needs A, D, G; V needs E, F). Edges: AB, AD, BD, BC, BF, CF, AG, DG, EG, EF. There are triangles (e.g. A, B, D), so ≥ 3 slots. A valid 3-colouring:

| Slot | Professors |
|---|---|
| 1 | A, C, E |
| 2 | B, G |
| 3 | D, F |

**Minimum = 3.**

---

### Q3. Paths in the complete graph Kₙ (fixed start node)

**(a)** Each of the n steps can go to any of the other n − 1 nodes: **(n − 1)ⁿ**.

**(b)** The first step has n − 1 choices; each later step may go to any neighbour except back along the edge just used (n − 2 choices): **(n − 1)(n − 2)ⁿ⁻¹**.

**(c)** Visit the other n − 1 nodes in some order and return to the start: **(n − 1)!** Hamiltonian circuits.

**(d)** For n = 15: 14! = 87,178,291,200 cycles. At 10⁻⁶ s each: 87,178.29 s ≈ **24.2 hours (about a day)**. (If a cycle and its reverse are counted as the same, half of that.)

---

### Q4. Prim's algorithm (start at vertex 1)

Edges (a–b : w): 1-2:3, 1-3:5, 1-5:8, 1-6:1, 2-3:2, 2-7:1, 3-4:1, 3-8:2, 4-5:4, 5-6:6, 5-8:1, 6-7:5, 7-8:1.

| Step | Tree vertices | Candidate edges leaving the tree | Edge chosen |
|---|---|---|---|
| 0 | {1} | 1-2:3, 1-3:5, 1-5:8, 1-6:1 | **1-6 (1)** |
| 1 | {1,6} | 1-2:3, 1-3:5, 1-5:8, 5-6:6, 6-7:5 | **1-2 (3)** |
| 2 | {1,2,6} | 1-3:5, 1-5:8, 5-6:6, 6-7:5, 2-3:2, 2-7:1 | **2-7 (1)** |
| 3 | {1,2,6,7} | 1-3:5, 1-5:8, 5-6:6, 2-3:2, 7-8:1 | **7-8 (1)** |
| 4 | {1,2,6,7,8} | 1-3:5, 1-5:8, 5-6:6, 2-3:2, 3-8:2, 5-8:1 | **5-8 (1)** |
| 5 | {1,2,5,6,7,8} | 1-3:5, 2-3:2, 3-8:2, 4-5:4 | **2-3 (2)** (tie with 3-8) |
| 6 | {1,2,3,5,6,7,8} | 3-4:1, 4-5:4 | **3-4 (1)** |

All 8 vertices are in the tree after 7 edges.

**MST edges:** 1-6, 1-2, 2-7, 7-8, 5-8, 2-3, 3-4. **Total weight = 1 + 3 + 1 + 1 + 1 + 2 + 1 = 10.**
(Choosing 3-8 instead of 2-3 at step 5 gives another MST of the same weight 10; the MST is not unique.)

---

### Q5(a). Hasse diagrams

**(i) Divisors of 30 under divisibility** (a cube):

Cover relations (edges upward):
* 1 → 2, 3, 5
* 2 → 6, 10; 3 → 6, 15; 5 → 10, 15
* 6, 10, 15 → 30

```
Level 3:            30
                 /   |   \
Level 2:       6    10    15
               | \ /  \ / |
Level 1:       2  3    5       (2–6, 2–10, 3–6, 3–15, 5–10, 5–15)
                 \ |  /
Level 0:           1
```

**(ii) (pow({1,2,3}), ⊆)** — the Boolean lattice on 3 elements (isomorphic to (i)):

Covers:
* ∅ ⊂ {1}, {2}, {3}
* {1} ⊂ {1,2}, {1,3}; {2} ⊂ {1,2}, {2,3}; {3} ⊂ {1,3}, {2,3}
* {1,2}, {1,3}, {2,3} ⊂ {1,2,3}

```
Level 3:          {1,2,3}
                 /   |   \
Level 2:    {1,2}  {1,3}  {2,3}
               | \ /  \ / |
Level 1:      {1}  {2}  {3}      ({1}–{1,2},{1,3}; {2}–{1,2},{2,3}; {3}–{1,3},{2,3})
                 \  |  /
Level 0:            ∅
```

### Q5(b). μ is a partial order on S × T

Define (s₁,t₁) μ (s₂,t₂) ⟺ s₁ρs₂ and t₁σt₂.

* **Reflexive:** sρs and tσt (ρ, σ are reflexive), so (s,t) μ (s,t).
* **Antisymmetric:** if (s₁,t₁) μ (s₂,t₂) and (s₂,t₂) μ (s₁,t₁), then s₁ρs₂ and s₂ρs₁, so s₁ = s₂ (ρ antisymmetric); likewise t₁σt₂ and t₂σt₁ give t₁ = t₂. So (s₁,t₁) = (s₂,t₂).
* **Transitive:** if (s₁,t₁) μ (s₂,t₂) and (s₂,t₂) μ (s₃,t₃), then s₁ρs₂, s₂ρs₃ ⟹ s₁ρs₃ and t₁σt₂, t₂σt₃ ⟹ t₁σt₃ (ρ, σ transitive), so (s₁,t₁) μ (s₃,t₃).

Hence μ is a partial ordering on S × T. ∎

---

*End of solutions.*
