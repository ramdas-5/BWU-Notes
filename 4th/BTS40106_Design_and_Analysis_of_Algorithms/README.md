# BTS40106 – Design and Analysis of Algorithms (B.Tech CSE, Semester IV)

**University:** Brainware University — School of Engineering (Department of Computer Science & Engineering)  
**Course Code:** `BTS40106` | **Credits:** `3` | **Weekly Contact Hours:** `3L` | **Total Allotted Hours:** `45H`  
**Prerequisites:** Programming Knowledge, Fundamental Mathematics.

---

## Folder Structure

```text
BTS40106_Design_and_Analysis_of_Algorithms/
├── README.md                                         # Course overview, CO mapping & complexity cheat sheet
├── Module_01_Introduction_and_Asymptotic_Analysis.md # Module I   (6 Hours)
├── Module_02_Algorithm_Design_Techniques.md          # Module II  (12 Hours)
├── Module_03_Graph_Algorithms_and_Traversals.md      # Module III (9 Hours)
├── Module_04_Complexity_Classes_P_NP_NPC.md          # Module IV  (9 Hours)
├── Module_05_Approximation_Randomized_and_Trends.md  # Module V   (9 Hours)
└── images/
    ├── m1_asymptotic_growth_curves.png
    └── m4_p_np_complexity_venn.png
```

---

## Syllabus & Course Outcomes (CO) Mapping

| Module | Title | Hours | Course Outcome | Notes File |
| :--- | :--- | :---: | :---: | :--- |
| **Module I** | Introduction & Asymptotic Analysis | 6H | CO1 | [Module 01](./Module_01_Introduction_and_Asymptotic_Analysis.md) |
| **Module II** | Algorithm Design Techniques | 12H | CO2 | [Module 02](./Module_02_Algorithm_Design_Techniques.md) |
| **Module III** | Graph Algorithms & Traversals | 9H | CO3 | [Module 03](./Module_03_Graph_Algorithms_and_Traversals.md) |
| **Module IV** | Complexity Classes: P, NP, NP-Hard & NP-Complete | 9H | CO4 | [Module 04](./Module_04_Complexity_Classes_P_NP_NPC.md) |
| **Module V** | Approximation, Randomized Algorithms & Trends | 9H | CO5 | [Module 05](./Module_05_Approximation_Randomized_and_Trends.md) |

---

## Quick Complexity Cheat Sheet

| Algorithm | Technique | Time Complexity | Space |
| :--- | :--- | :---: | :---: |
| **Strassen's Matrix Mult.** | Divide & Conquer | $O(n^{2.81})$ | $O(n^2)$ |
| **Huffman Coding** | Greedy | $O(n \log n)$ | $O(n)$ |
| **Fractional Knapsack** | Greedy | $O(n \log n)$ | $O(1)$ |
| **0/1 Knapsack** | Dynamic Programming | $O(nW)$ | $O(nW)$ or $O(W)$ |
| **Matrix Chain Multiplication** | Dynamic Programming | $O(n^3)$ | $O(n^2)$ |
| **Longest Common Subsequence** | Dynamic Programming | $O(mn)$ | $O(mn)$ |
| **BFS / DFS** | Graph Traversal | $O(V + E)$ | $O(V)$ |
| **Dijkstra's Algorithm** | Greedy (Min-Heap) | $O((V + E) \log V)$ | $O(V)$ |
| **Bellman-Ford** | Dynamic Programming | $O(VE)$ | $O(V)$ |
| **Floyd-Warshall** | Dynamic Programming | $O(V^3)$ | $O(V^2)$ |

---

## Prescribed Textbooks
1. *Introduction to Algorithms*, 3rd Edition — T. H. Cormen, C. E. Leiserson, R. L. Rivest, C. Stein (MIT Press)
2. *Algorithm Design* — Jon Kleinberg, Éva Tardos (Pearson)
