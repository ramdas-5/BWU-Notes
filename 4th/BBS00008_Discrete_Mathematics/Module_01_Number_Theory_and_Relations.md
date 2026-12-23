# Module I: Introduction to Number Theory and Relations (9 Hours)

> **Syllabus Topics:** Partial Ordering Relation, Poset, Equivalence Relation, Hasse diagrams, The Division algorithm: Prime Numbers, Euclidean algorithm for finding GCD, The Fundamental Theorem of Arithmetic, Linear Diophantine equation in two variables, Introduction to Congruences, Solving linear congruences, The Chinese Remainder Theorem.

---

## 1. Binary Relations: Quick Recap

A **binary relation** $R$ from a set $A$ to $A$ (on set $A$) is a subset $R \subseteq A \times A$. If $(a, b) \in R$, we write $aRb$.

### Key Properties of a Relation $R$ on Set $A$

| Property | Formal Condition | Simple Meaning |
| :--- | :--- | :--- |
| **Reflexive** | $\forall a \in A,\ (a, a) \in R$ | Every element is related to itself. |
| **Symmetric** | $\forall a, b \in A,\ (a, b) \in R \implies (b, a) \in R$ | If $a$ relates to $b$, then $b$ relates to $a$. |
| **Antisymmetric** | $\forall a, b \in A,\ [(a, b) \in R \land (b, a) \in R] \implies a = b$ | No two *distinct* elements point both ways. |
| **Transitive** | $\forall a, b, c \in A,\ [(a, b) \in R \land (b, c) \in R] \implies (a, c) \in R$ | If $a \to b$ and $b \to c$, then $a \to c$. |

---

## 2. Equivalence Relation

### Definition
A relation $R$ on a set $A$ is an **equivalence relation** if it is:
1. **Reflexive**
2. **Symmetric**
3. **Transitive**

### Equivalence Classes & Partitions
- For any $a \in A$, the **equivalence class** of $a$ is:
  $$[a] = \{ x \in A \mid (a, x) \in R \}$$
- **Fundamental Property:** The equivalence classes of an equivalence relation on $A$ **partition** $A$ into disjoint, non-empty subsets whose union is $A$.

### Solved Example 1: Congruence Modulo $n$
Show that $R = \{ (a, b) \in \mathbb{Z} \times \mathbb{Z} \mid a \equiv b \pmod{3} \}$ (i.e., $3 \mid (a - b)$) is an equivalence relation.
- **Reflexive:** $a - a = 0 = 3 \cdot 0$, so $3 \mid (a - a) \implies (a, a) \in R$.
- **Symmetric:** If $3 \mid (a - b)$, then $a - b = 3k \implies b - a = 3(-k)$, so $3 \mid (b - a) \implies (b, a) \in R$.
- **Transitive:** If $a - b = 3k$ and $b - c = 3m$, then $a - c = (a - b) + (b - c) = 3(k + m)$, so $(a, c) \in R$.
- **Equivalence Classes:** $[0] = \{\dots, -3, 0, 3, 6, \dots\}$, $[1] = \{\dots, -2, 1, 4, 7, \dots\}$, $[2] = \{\dots, -1, 2, 5, 8, \dots\}$.

---

## 3. Partial Ordering Relation & Poset

### Definition
A relation $R$ on a set $S$ is a **partial ordering** (or **partial order**) if it is:
1. **Reflexive**
2. **Antisymmetric**
3. **Transitive**

A set $S$ equipped with a partial order $\preceq$ is called a **Partially Ordered Set (Poset)**, denoted $(S, \preceq)$.

### Common Examples of Posets
- $(\mathbb{Z}, \le)$ — standard "less than or equal to".
- $(\mathbb{Z}^+, \mid)$ — divisibility ($a \mid b$ means "$a$ divides $b$").
- $(\mathcal{P}(A), \subseteq)$ — subset inclusion on a power set.

### Comparable vs. Incomparable Elements
- Elements $a, b \in S$ are **comparable** if $a \preceq b$ or $b \preceq a$. Otherwise, they are **incomparable**.
- If *every* pair of elements in $S$ is comparable, $(S, \preceq)$ is a **total order** (or **chain**).

---

## 4. Hasse Diagrams

A **Hasse diagram** is a clean, simplified graphical representation of a finite poset $(S, \preceq)$.

### Steps to Draw a Hasse Diagram
1. Start with the directed graph of the poset.
2. **Remove all self-loops** (since reflexivity is understood).
3. **Remove all transitive edges** (if $a \prec b \prec c$, remove the direct edge $a \to c$). Keep only **covering relations** ($b$ covers $a$ if $a \prec b$ and there is no $x$ with $a \prec x \prec b$).
4. **Arrange edges upward** so that if $a \prec b$, vertex $b$ is placed higher than $a$, and **remove all arrowheads**.

### Special Elements in a Poset (Read Directly from Hasse Diagram)
- **Minimal element:** Has no element below it.
- **Maximal element:** Has no element above it.
- **Least (minimum) element:** Below every other element (unique if it exists).
- **Greatest (maximum) element:** Above every other element (unique if it exists).

### Visual Example: Hasse Diagram of $(D_{12}, \mid)$
Let $D_{12} = \{1, 2, 3, 4, 6, 12\}$ be the set of positive divisors of $12$, ordered by divisibility ($\mid$).

![Hasse Diagram of D12](images/m1_hasse_diagram_divisors_12.png)

- **Covering edges:** $1\text{–}2,\ 1\text{–}3,\ 2\text{–}4,\ 2\text{–}6,\ 3\text{–}6,\ 4\text{–}12,\ 6\text{–}12$.
- **Minimal & Least element:** $1$ | **Maximal & Greatest element:** $12$.
- Notice $4$ and $6$ are **incomparable** (neither divides the other).

---

## 5. The Division Algorithm & Prime Numbers

### The Division Algorithm
Given integers $a$ and $b$ with $b > 0$, there exist **unique** integers $q$ (**quotient**) and $r$ (**remainder**) such that:
$$a = qb + r, \qquad 0 \le r < b$$

- **Example:** For $a = -17$ and $b = 5$: $-17 = (-4)(5) + 3$, so $q = -4$ and $r = 3$ (remember $r$ must be non-negative!).

### Prime Numbers
- An integer $p > 1$ is **prime** if its only positive divisors are $1$ and $p$.
- An integer $n > 1$ that is not prime is **composite**.
- **Euclid's Theorem:** There are infinitely many prime numbers.

---

## 6. Euclidean Algorithm for Finding GCD

The **Greatest Common Divisor** $\gcd(a, b)$ is the largest positive integer that divides both $a$ and $b$. Two integers are **coprime** (relatively prime) if $\gcd(a, b) = 1$.

### Euclidean Algorithm
Based on the key fact: $\gcd(a, b) = \gcd(b, a \bmod b)$, repeating until the remainder is $0$. The **last non-zero remainder** is the GCD.

### Solved Example 2: Find $\gcd(252, 198)$
1. $252 = 1 \times 198 + 54$
2. $198 = 3 \times 54 + 36$
3. $54 = 1 \times 36 + 18$
4. $36 = 2 \times 18 + 0$

The last non-zero remainder is **$18$**, so $\gcd(252, 198) = 18$.

### Extended Euclidean Algorithm (Bézout's Identity)
Back-substituting the steps above expresses $\gcd(a, b)$ as a linear combination $ax + by = \gcd(a, b)$:
- $18 = 54 - 1(36)$
- $18 = 54 - 1(198 - 3 \times 54) = 4(54) - 1(198)$
- $18 = 4(252 - 198) - 198 = 4(252) - 5(198)$
Thus $x = 4, y = -5$.

---

## 7. The Fundamental Theorem of Arithmetic

### Statement
Every integer $n > 1$ can be written **uniquely** (up to the order of factors) as a product of prime powers:
$$n = p_1^{e_1} p_2^{e_2} \cdots p_k^{e_k}$$
where $p_1 < p_2 < \dots < p_k$ are primes and $e_i \ge 1$.

### Application: Finding GCD & LCM from Prime Factorizations
If $a = \prod p_i^{\alpha_i}$ and $b = \prod p_i^{\beta_i}$:
- $\gcd(a, b) = \prod p_i^{\min(\alpha_i, \beta_i)}$
- $\operatorname{lcm}(a, b) = \prod p_i^{\max(\alpha_i, \beta_i)}$
- **Useful Identity:** $\gcd(a, b) \times \operatorname{lcm}(a, b) = a \times b$.

---

## 8. Linear Diophantine Equations in Two Variables

A **Linear Diophantine Equation** has the form:
$$ax + by = c$$
where $a, b, c \in \mathbb{Z}$ and we seek **integer solutions** $(x, y) \in \mathbb{Z}^2$.

### Existence & General Solution
1. **Existence Criterion:** $ax + by = c$ has integer solutions **if and only if** $d = \gcd(a, b)$ divides $c$ ($d \mid c$).
2. **Finding a Particular Solution $(x_0, y_0)$:** Use the Extended Euclidean Algorithm to find $a u + b v = d$, then multiply by $c/d$:
   $$x_0 = u \cdot \frac{c}{d}, \qquad y_0 = v \cdot \frac{c}{d}$$
3. **General Solution:** For any integer $t \in \mathbb{Z}$:
   $$x = x_0 + \left(\frac{b}{d}\right)t, \qquad y = y_0 - \left(\frac{a}{d}\right)t$$

### Solved Example 3
Solve $6x + 9y = 15$.
- $\gcd(6, 9) = 3$, and $3 \mid 15$, so solutions exist.
- Divide by $3$: $2x + 3y = 5$. By inspection (or Extended Euclid), $x_0 = 1, y_0 = 1$ works ($2(1) + 3(1) = 5$).
- General solution: $x = 1 + 3t,\ y = 1 - 2t$ for $t \in \mathbb{Z}$.

---

## 9. Congruences & Solving Linear Congruences

### Definition
For $m > 0$, we say $a$ is **congruent to $b$ modulo $m$**, written $a \equiv b \pmod{m}$, if $m \mid (a - b)$ (equivalently, $a$ and $b$ leave the same remainder when divided by $m$).

### Key Properties
If $a \equiv b \pmod{m}$ and $c \equiv d \pmod{m}$:
- $a + c \equiv b + d \pmod{m}$
- $ac \equiv bd \pmod{m}$
- $a^k \equiv b^k \pmod{m}$ for any integer $k \ge 1$.

### Solving Linear Congruences: $ax \equiv b \pmod{m}$
1. This congruence is equivalent to the Diophantine equation $ax - my = b$.
2. Let $d = \gcd(a, m)$.
   - If $d \nmid b$, there is **no solution**.
   - If $d \mid b$, there are **exactly $d$ incongruent solutions modulo $m$**.
3. **Special Case ($\gcd(a, m) = 1$):** $a$ has a unique **modular inverse** $a^{-1} \pmod{m}$ (found via Extended Euclidean Algorithm), and the unique solution modulo $m$ is $x \equiv a^{-1} b \pmod{m}$.

### Solved Example 4
Solve $4x \equiv 6 \pmod{10}$.
- $d = \gcd(4, 10) = 2$, and $2 \mid 6$, so there are **$2$** solutions mod $10$.
- Divide the congruence (including the modulus!) by $2$: $2x \equiv 3 \pmod{5}$.
- Since $2 \times 3 = 6 \equiv 1 \pmod{5}$, multiply by $3$: $x \equiv 9 \equiv 4 \pmod{5}$.
- Lifting back to mod $10$: $x \equiv 4 \text{ and } 4 + 5 = 9 \pmod{10}$.

---

## 10. The Chinese Remainder Theorem (CRT)

### Statement
Let $m_1, m_2, \dots, m_k$ be **pairwise coprime** positive integers ($\gcd(m_i, m_j) = 1$ for $i \ne j$). Then the system of congruences:
$$\begin{aligned}
x &\equiv a_1 \pmod{m_1} \\
x &\equiv a_2 \pmod{m_2} \\
&\vdots \\
x &\equiv a_k \pmod{m_k}
\end{aligned}$$
has a **unique solution modulo $M = m_1 m_2 \cdots m_k$**.

### Step-by-Step Construction Formula
1. Compute $M = m_1 m_2 \cdots m_k$.
2. For each $i$, let $M_i = M / m_i$.
3. Find $y_i = M_i^{-1} \pmod{m_i}$ (the modular inverse of $M_i$ modulo $m_i$).
4. The unique solution is:
   $$x \equiv \sum_{i=1}^{k} a_i M_i y_i \pmod{M}$$

### Solved Example 5
Solve: $x \equiv 2 \pmod{3}$, $x \equiv 3 \pmod{5}$, $x \equiv 2 \pmod{7}$.
- $m_1 = 3, m_2 = 5, m_3 = 7$ (pairwise coprime). $M = 3 \times 5 \times 7 = 105$.
- $M_1 = 35$: $35 y_1 \equiv 1 \pmod{3} \implies 2 y_1 \equiv 1 \pmod{3} \implies y_1 = 2$.
- $M_2 = 21$: $21 y_2 \equiv 1 \pmod{5} \implies 1 y_2 \equiv 1 \pmod{5} \implies y_2 = 1$.
- $M_3 = 15$: $15 y_3 \equiv 1 \pmod{7} \implies 1 y_3 \equiv 1 \pmod{7} \implies y_3 = 1$.
- $x \equiv (2)(35)(2) + (3)(21)(1) + (2)(15)(1) = 140 + 63 + 30 = 233 \equiv \mathbf{23} \pmod{105}$.
*(Check: $23 \bmod 3 = 2$, $23 \bmod 5 = 3$, $23 \bmod 7 = 2$. Correct!)*

---

## Module I Quick Revision Checklist
- [ ] Equivalence = Reflexive + Symmetric + Transitive; Partial Order = Reflexive + Antisymmetric + Transitive.
- [ ] In Hasse diagrams: no self-loops, no transitive edges, upward orientation, no arrows.
- [ ] Always check $\gcd(a, m) \mid b$ before solving $ax \equiv b \pmod{m}$.
- [ ] In CRT, verify moduli are pairwise coprime before applying the formula.
