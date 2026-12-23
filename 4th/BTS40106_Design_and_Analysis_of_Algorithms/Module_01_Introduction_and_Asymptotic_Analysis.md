# Module I: Introduction & Asymptotic Analysis (6 Hours)

## 1. Stages of Algorithm Development
1. **Problem Description:** Define inputs, outputs, and constraints formally.
2. **Technique Selection:** Choose an appropriate paradigm (Divide & Conquer, Greedy, DP, Backtracking).
3. **Algorithm Design:** Express logic via pseudocode/flowcharts.
4. **Proof of Correctness:** Verify termination and correctness using **Loop Invariants** (Initialization, Maintenance, Termination) or **Mathematical Induction**.
5. **Complexity Analysis:** Analyze time and space growth as input size $n \to \infty$.

---

## 2. Asymptotic Notations
![Asymptotic Growth Curves](./images/m1_asymptotic_growth_curves.png)

| Notation | Meaning | Formal Definition |
| :--- | :--- | :--- |
| **$O(g(n))$ (Big-O)** | Asymptotic **Upper Bound** (Worst-case) | $\exists c > 0, n_0 > 0$ such that $0 \le f(n) \le c \cdot g(n)\ \forall n \ge n_0$ |
| **$\Omega(g(n))$ (Big-Omega)** | Asymptotic **Lower Bound** (Best-case) | $\exists c > 0, n_0 > 0$ such that $0 \le c \cdot g(n) \le f(n)\ \forall n \ge n_0$ |
| **$\Theta(g(n))$ (Big-Theta)** | Asymptotic **Tight Bound** | $\exists c_1, c_2 > 0, n_0 > 0$ such that $c_1 g(n) \le f(n) \le c_2 g(n)\ \forall n \ge n_0$ |
| **$o(g(n))$ (Little-o)** | Strict upper bound (not tight) | $\lim_{n \to \infty} \frac{f(n)}{g(n)} = 0$ |

**Hierarchy of Growth Rates:**
$$O(1) < O(\log n) < O(\sqrt{n}) < O(n) < O(n \log n) < O(n^2) < O(n^3) < O(2^n) < O(n!)$$

---

## 3. Solving Recurrence Relations

### A. Master Theorem
For recurrences of the form $T(n) = aT(n/b) + f(n)$ where $a \ge 1, b > 1$, let $c_{\text{crit}} = \log_b a$:
1. **Case 1:** If $f(n) = O(n^{c_{\text{crit}} - \varepsilon})$ for $\varepsilon > 0$, then $T(n) = \Theta(n^{\log_b a})$.
2. **Case 2:** If $f(n) = \Theta(n^{c_{\text{crit}}} \log^k n)$ for $k \ge 0$, then $T(n) = \Theta(n^{\log_b a} \log^{k+1} n)$.
3. **Case 3:** If $f(n) = \Omega(n^{c_{\text{crit}} + \varepsilon})$ and regularity $a f(n/b) \le c f(n)$ ($c < 1$) holds, then $T(n) = \Theta(f(n))$.

**Examples:**
- Merge Sort: $T(n) = 2T(n/2) + n \implies \log_2 2 = 1$, Case 2 ($k=0$) $\implies \mathbf{\Theta(n \log n)}$.
- Binary Search: $T(n) = T(n/2) + 1 \implies \log_2 1 = 0$, Case 2 ($k=0$) $\implies \mathbf{\Theta(\log n)}$.
- Strassen's: $T(n) = 7T(n/2) + n^2 \implies \log_2 7 \approx 2.81 > 2$, Case 1 $\implies \mathbf{\Theta(n^{\log_2 7})}$.

### B. Substitution Method
1. Guess the form of the solution (e.g., $T(n) \le cn \log n$).
2. Use **Mathematical Induction** to find constants $c, n_0$ and prove the bound holds.

### C. Recursion Tree Method
Expand the recurrence into a tree, compute the cost at each level, and sum across all $\log_b n$ levels. Great for visualizing unbalanced recurrences like $T(n) = T(n/3) + T(2n/3) + n \implies \Theta(n \log n)$.

---

## Quick Revision Checklist
- [ ] State formal definitions of $O, \Omega, \Theta$ and rank standard growth functions.
- [ ] Apply all three cases of the Master Theorem, Substitution, and Recursion Tree methods.
