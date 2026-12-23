# Module II: Counting Techniques (8 Hours)

> **Syllabus Topics:** Pigeon-hole Principle, Inclusion-Exclusion Principle, Definition and examples of recurrence relations, solving linear recurrence relations with constant coefficients, Definition and applications of Generating functions and Solving recurrence relations using generating functions.

---

## 1. The Pigeonhole Principle

### Basic Form
If **$n + 1$** objects (pigeons) are placed into **$n$** boxes (pigeonholes), then **at least one box contains two or more objects**.

### Generalized Pigeonhole Principle
If **$N$** objects are placed into **$k$** boxes, then at least one box contains at least:
$$\left\lceil \frac{N}{k} \right\rceil \text{ objects}$$

### Classic Exam Examples
1. **Birthday Match:** Among $13$ people, at least $\lceil 13/12 \rceil = 2$ share a birth month.
2. **Minimum Guarantee (Socks):** A drawer has red, blue, and green socks ($k = 3$ colors). How many socks must you pull out to guarantee a matching pair?
   - We need $\lceil N/3 \rceil \ge 2 \implies N = 3(1) + 1 = \mathbf{4}$ socks.
3. **Divisibility:** In any set of $n + 1$ integers, at least two have the same remainder modulo $n$ (so their difference is divisible by $n$).

---

## 2. The Inclusion–Exclusion Principle

Used to count the size of a **union of overlapping sets** without double-counting elements in intersections.

### Formulas
- **2 Sets:**
  $$|A \cup B| = |A| + |B| - |A \cap B|$$
- **3 Sets:**
  $$|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$$

![Inclusion-Exclusion Principle 3-Set Venn Diagram](images/m2_inclusion_exclusion_venn.png)

- **General ($n$ Sets):**
  $$\left|\bigcup_{i=1}^{n} A_i\right| = \sum |A_i| - \sum_{i<j} |A_i \cap A_j| + \sum_{i<j<k} |A_i \cap A_j \cap A_k| - \dots + (-1)^{n-1}|A_1 \cap \dots \cap A_n|$$

### Key Application: Derangements ($D_n$)
A **derangement** is a permutation of $n$ items where **no item stays in its original position** (e.g., $n$ letters put into $n$ wrong envelopes):
$$D_n = n! \left(1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + (-1)^n \frac{1}{n!}\right)$$
*(For example, $D_3 = 2$, $D_4 = 9$, $D_5 = 44$.)*

### Solved Example 1: Divisibility Count
How many integers from $1$ to $100$ are divisible by $2$, $3$, or $5$?
- Let $A$ = mult. of $2$, $B$ = mult. of $3$, $C$ = mult. of $5$.
- $|A| = \lfloor 100/2 \rfloor = 50$, $|B| = 33$, $|C| = 20$.
- $|A \cap B| = \lfloor 100/6 \rfloor = 16$, $|A \cap C| = \lfloor 100/10 \rfloor = 10$, $|B \cap C| = \lfloor 100/15 \rfloor = 6$.
- $|A \cap B \cap C| = \lfloor 100/30 \rfloor = 3$.
- $|A \cup B \cup C| = 50 + 33 + 20 - 16 - 10 - 6 + 3 = \mathbf{74}$.

---

## 3. Recurrence Relations: Definition & Examples

A **recurrence relation** for a sequence $\{a_n\}$ is an equation that expresses $a_n$ in terms of one or more **previous terms** $a_0, a_1, \dots, a_{n-1}$, together with **initial conditions**.

### Famous Examples
| Problem | Recurrence Relation | Initial Condition(s) |
| :--- | :--- | :--- |
| **Fibonacci Sequence** | $F_n = F_{n-1} + F_{n-2}$ | $F_0 = 0,\ F_1 = 1$ |
| **Tower of Hanoi** | $H_n = 2H_{n-1} + 1$ | $H_1 = 1$ |
| **Compound Interest** | $A_n = (1 + r) A_{n-1}$ | $A_0 = P$ |

---

## 4. Solving Linear Recurrence Relations with Constant Coefficients

A **linear homogeneous recurrence relation of degree $k$** with constant coefficients has the form:
$$a_n + c_1 a_{n-1} + c_2 a_{n-2} + \dots + c_k a_{n-k} = 0$$

### Method A: Characteristic Equation (Homogeneous Case)
Replace $a_n$ with $r^n$ (divide by $r^{n-k}$) to form the **characteristic equation**:
$$r^k + c_1 r^{k-1} + \dots + c_k = 0$$

| Roots of Characteristic Equation | Form of General Solution $a_n$ |
| :--- | :--- |
| **Distinct real roots** $r_1, r_2$ | $a_n = \alpha_1 r_1^n + \alpha_2 r_2^n$ |
| **Repeated root** $r_1 = r_2 = r$ (multiplicity $m$) | $a_n = (\alpha_1 + \alpha_2 n + \dots + \alpha_m n^{m-1}) r^n$ |

Use the initial conditions to solve for the constants $\alpha_1, \alpha_2, \dots$.

### Solved Example 2 (Homogeneous)
Solve $a_n = 5a_{n-1} - 6a_{n-2}$ with $a_0 = 1,\ a_1 = 4$.
1. Rewrite: $a_n - 5a_{n-1} + 6a_{n-2} = 0$.
2. Characteristic equation: $r^2 - 5r + 6 = 0 \implies (r - 2)(r - 3) = 0 \implies r_1 = 2,\ r_2 = 3$.
3. General solution: $a_n = \alpha_1 (2^n) + \alpha_2 (3^n)$.
4. Apply initial conditions:
   - $n = 0: \alpha_1 + \alpha_2 = 1$
   - $n = 1: 2\alpha_1 + 3\alpha_2 = 4$
   Solving gives $\alpha_1 = -1,\ \alpha_2 = 2$.
5. **Final Answer:** $a_n = -2^n + 2 \cdot 3^n$.

### Method B: Non-Homogeneous Case ($a_n + c_1 a_{n-1} + \dots = f(n)$)
Total solution = **Homogeneous solution** ($a_n^{(h)}$) + **Particular solution** ($a_n^{(p)}$):
$$a_n = a_n^{(h)} + a_n^{(p)}$$
- Guess $a_n^{(p)}$ based on $f(n)$:
  - If $f(n) = d$ (constant) $\implies$ try $a_n^{(p)} = A$ (multiply by $n$ if $r=1$ is a characteristic root).
  - If $f(n) = c \cdot s^n$ $\implies$ try $a_n^{(p)} = A s^n$ (multiply by $n^m$ if $s$ is a root of multiplicity $m$).
  - If $f(n) = \text{polynomial of degree } d$ $\implies$ try $A_d n^d + \dots + A_0$.

---

## 5. Generating Functions

### Definition
The **Ordinary Generating Function (OGF)** for a sequence $\{a_0, a_1, a_2, \dots\}$ is the formal power series:
$$G(x) = \sum_{n=0}^{\infty} a_n x^n = a_0 + a_1 x + a_2 x^2 + \dots$$

### Essential Generating Functions Table
| Sequence $\{a_n\}$ | Generating Function $G(x)$ |
| :--- | :--- |
| $1, 1, 1, \dots$ | $\dfrac{1}{1 - x}$ |
| $1, c, c^2, c^3, \dots$ | $\dfrac{1}{1 - cx}$ |
| $1, 2, 3, 4, \dots$ ($a_n = n + 1$) | $\dfrac{1}{(1 - x)^2}$ |
| $\binom{m}{0}, \binom{m}{1}, \dots, \binom{m}{m}$ | $(1 + x)^m$ |
| $\binom{n+k-1}{k-1}$ | $\dfrac{1}{(1 - x)^k}$ |

### Applications of Generating Functions
1. **Combinatorial counting:** Finding the number of integer solutions to $e_1 + e_2 + \dots + e_k = n$ with constraints (coefficient of $x^n$ in the product of polynomials).
2. **Solving recurrence relations** algebraically without guessing particular solutions.

### Solved Example 3: Solving a Recurrence Using Generating Functions
Solve $a_n - 3a_{n-1} = 2$ for $n \ge 1$, with $a_0 = 1$.
1. Let $G(x) = \sum_{n=0}^{\infty} a_n x^n$.
2. Multiply the recurrence by $x^n$ and sum from $n = 1$ to $\infty$:
   $$\sum_{n=1}^{\infty} a_n x^n - 3\sum_{n=1}^{\infty} a_{n-1} x^n = \sum_{n=1}^{\infty} 2x^n$$
3. Express in terms of $G(x)$:
   $$(G(x) - a_0) - 3x G(x) = \frac{2x}{1 - x}$$
4. Substitute $a_0 = 1$ and solve for $G(x)$:
   $$G(x)(1 - 3x) = 1 + \frac{2x}{1 - x} = \frac{1 + x}{1 - x} \implies G(x) = \frac{1 + x}{(1 - x)(1 - 3x)}$$
5. Use **Partial Fractions**:
   $$\frac{1 + x}{(1 - x)(1 - 3x)} = \frac{-1}{1 - x} + \frac{2}{1 - 3x}$$
6. Read the coefficient of $x^n$:
   $$a_n = -1 + 2 \cdot 3^n \quad (n \ge 0)$$
   *(Check: $a_0 = -1 + 2 = 1$; $a_1 = -1 + 6 = 5$, and $5 - 3(1) = 2$. Correct!)*

---

## Module II Quick Revision Checklist
- [ ] Generalized Pigeonhole: $\lceil N / k \rceil$. For "guaranteed match", think worst-case + 1.
- [ ] Inclusion–Exclusion alternates $+, -, +, -$.
- [ ] For repeated characteristic roots $r$ (multiplicity 2), use $(\alpha_1 + \alpha_2 n)r^n$.
- [ ] In generating functions, always remember to subtract $a_0$ (and $a_1 x$ if order 2) when shifting indices!
