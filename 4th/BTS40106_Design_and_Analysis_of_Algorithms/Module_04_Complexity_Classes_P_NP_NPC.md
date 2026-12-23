# Module IV: Complexity Classes — P, NP, NP-Hard & NP-Complete (9 Hours)

## 1. Decision vs. Optimization Problems
- **Optimization Problem:** Find the *best* solution (e.g., shortest TSP tour).
- **Decision Problem:** Answer **YES** or **NO** (e.g., "Does a TSP tour of length $\le k$ exist?"). Complexity theory focuses on decision problems.

---

## 2. Complexity Classes

![P vs NP Complexity Venn Diagram](./images/m4_p_np_complexity_venn.png)

| Class | Formal Meaning | Examples |
| :--- | :--- | :--- |
| **P (Polynomial Time)** | Decision problems **solvable** by a Deterministic Turing Machine in $O(n^k)$ time | Sorting, MST, Shortest Path, Matrix Mult. |
| **NP (Nondeterministic Poly-Time)** | Decision problems whose YES-instances can be **verified** in $O(n^k)$ time given a certificate | SAT, Hamiltonian Cycle, 0/1 Knapsack, Graph Coloring |
| **NP-Hard** | At least as hard as every problem in NP ($orall L \in \text{NP},\ L \le_p H$); need not be in NP | Halting Problem, TSP Optimization |
| **NP-Complete (NPC)** | Problems in **both NP and NP-Hard** ($	ext{NP} \cap \text{NP-Hard}$) | SAT, 3-SAT, Clique, Vertex Cover, Subset Sum |

**Open Millennium Question ($P = NP$?):** It is known that $P \subseteq NP$. Most computer scientists believe $P \neq NP$. If *any* single NP-Complete problem is solved in polynomial time, then $P = NP$.

---

## 3. Polynomial-Time Reductions & Cook–Levin Theorem
- **Polynomial-Time Reduction ($A \le_p B$):** Problem $A$ reduces to $B$ if there is a poly-time computable function $f$ such that $x \in A \iff f(x) \in B$.
  - Meaning: $B$ is **at least as hard** as $A$.
- **Cook–Levin Theorem (1971):** **Boolean Satisfiability (SAT)** is NP-Complete — every problem in NP reduces to SAT in polynomial time.

### Standard NP-Completeness Reduction Chain
$$\text{SAT} \le_p \text{3-SAT} \le_p \text{CLIQUE} \le_p \text{VERTEX COVER} \le_p \text{HAMILTONIAN CYCLE} \le_p \text{TSP (Decision)}$$

---

## Quick Revision Checklist
- [ ] Define P, NP, NP-Hard, and NP-Complete with examples.
- [ ] Explain polynomial-time reduction ($A \le_p B$) and the significance of Cook's Theorem.
