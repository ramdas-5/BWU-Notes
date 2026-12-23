# BBS00008 – Discrete Mathematics (B.Tech CSE, Semester IV)

**University:** Brainware University — School of Engineering (Department of Computer Science & Engineering)  
**Course Code:** `BBS00008` | **Credits:** `3` | **Weekly Contact Hours:** `3L` | **Total Allotted Hours:** `45H`  
**Prerequisites:** Basic understanding of algebra and calculus.

---

## Folder Structure

```text
BBS00008_Discrete_Mathematics/
├── README.md                                      # Course overview & quick formula sheet
├── Module_01_Number_Theory_and_Relations.md       # Module I  (9 Hours)
├── Module_02_Counting_Techniques.md               # Module II (8 Hours)
├── Module_03_Propositional_Logic.md               # Module III (8 Hours)
├── Module_04_Algebraic_Structures_and_Morphism.md # Module IV (10 Hours)
├── Module_05_Graphs_and_Trees.md                  # Module V  (10 Hours)
└── images/
    ├── m1_hasse_diagram_divisors_12.png
    ├── m2_inclusion_exclusion_venn.png
    ├── m4_algebraic_hierarchy.png
    └── m5_mst_and_shortest_path.png
```

---

## Syllabus & Module Map

| Module | Title | Hours | Key Topics Covered | Notes File |
| :--- | :--- | :---: | :--- | :--- |
| **Module I** | Introduction to Number Theory and Relations | 9H | Partial Order, Poset, Equivalence Relation, Hasse Diagrams, Division Algorithm, Primes, Euclidean Algorithm (GCD), Fundamental Theorem of Arithmetic, Linear Diophantine Equations, Congruences, Chinese Remainder Theorem | [Module 01](./Module_01_Number_Theory_and_Relations.md) |
| **Module II** | Counting Techniques | 8H | Pigeonhole Principle, Inclusion–Exclusion Principle, Recurrence Relations, Linear Recurrences (Constant Coefficients), Generating Functions & Solving Recurrences | [Module 02](./Module_02_Counting_Techniques.md) |
| **Module III** | Propositional Logic | 8H | Syntax & Semantics, Validity & Satisfiability, Connectives & Truth Tables, Logical Equivalence (Laws of Logic), Logical Implication, Rules of Inference, Quantifiers | [Module 03](./Module_03_Propositional_Logic.md) |
| **Module IV** | Algebraic Structures and Morphism | 10H | Binary Operations, Semigroups, Monoids, Groups, Congruence & Quotient Structures, Permutation Groups, Subgroups, Normal Subgroups, Rings, Integral Domains, Fields | [Module 04](./Module_04_Algebraic_Structures_and_Morphism.md) |
| **Module V** | Graphs and Trees | 10H | Graph Properties, Degree, Connectivity, Path, Cycle, Subgraph, Isomorphism, Eulerian & Hamiltonian Walks, Shortest Path (Dijkstra), Trees & Spanning Trees (Kruskal & Prim) | [Module 05](./Module_05_Graphs_and_Trees.md) |

---

## Course Outcomes (COs) Mapping

| CO | Outcome Summary | Mapped Modules |
| :--- | :--- | :---: |
| **CO1** | Understand number theory and apply the Pigeonhole Principle | M1, M2 |
| **CO2** | Evaluate statements using propositional logic; apply division algorithm & Fundamental Theorem of Arithmetic | M1, M3 |
| **CO3** | Understand group theory and graph theory and illustrate them | M4, M5 |
| **CO4** | Apply algebraic structures and generating functions to solve recurrence relations | M2, M4 |
| **CO5** | Apply rules of inference and analyze different types of graphs | M3, M5 |

---

## Recommended Textbooks & References

**Textbooks:**
1. *Discrete Mathematics and Its Applications* — Kenneth H. Rosen (McGraw-Hill)
2. *Discrete Mathematics with Applications* — Susanna S. Epp (4th ed., Wadsworth)
3. *Elements of Discrete Mathematics: A Computer Oriented Approach* — C. L. Liu & D. P. Mohapatra (3rd ed., McGraw-Hill)

**Reference Books:**
1. *Discrete Mathematical Structures and Its Application to Computer Science* — J. P. Tremblay & R. Manohar (TMH)
2. *Discrete Mathematics* — Norman L. Biggs (2nd ed., Oxford University Press)
3. *Discrete Mathematics* — Seymour Lipschutz & Marc Lipson (Schaum's Outlines)

---

## Quick Exam Formula Cheat Sheet

- **Division Algorithm:** $a = qb + r$, where $0 \le r < b$ ($b > 0$).
- **Linear Diophantine Equation ($ax + by = c$):** Has integer solutions iff $d = \gcd(a, b)$ divides $c$.
- **Generalized Pigeonhole Principle:** If $N$ objects are placed into $k$ boxes, at least one box has $\lceil N/k \rceil$ objects.
- **Inclusion–Exclusion (3 sets):** $|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$.
- **Implication Equivalence:** $p \to q \equiv \neg p \lor q \equiv \neg q \to \neg p$ (Contrapositive).
- **Handshaking Lemma:** $\sum_{v \in V} \deg(v) = 2|E|$ (number of odd-degree vertices is always even).
- **Tree Property:** A tree with $n$ vertices has exactly $n - 1$ edges.
