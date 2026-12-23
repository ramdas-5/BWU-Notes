# Module II: Algorithm Design Techniques (12 Hours)

## 1. Brute Force: Travelling Salesman Problem (TSP)
- **Problem:** Given $n$ cities and pairwise distances, find the shortest Hamiltonian cycle visiting every city once and returning to start.
- **Brute Force:** Enumerate all $(n-1)!$ permutations $\implies O(n!)$ time (infeasible for $n > 15$).

---

## 2. Divide and Conquer
Break problem into independent subproblems, solve recursively, and combine results.

### A. Finding Max & Min in an Array
- **Naive:** $2(n - 1)$ comparisons.
- **Divide & Conquer:** Split array in half, find `(min, max)` of each half, combine with 2 comparisons.
  $$T(n) = 2T(n/2) + 2 \implies \mathbf{\frac{3n}{2} - 2}$$ comparisons (25% fewer comparisons!).

### B. Strassen's Matrix Multiplication
- **Standard D&C:** 8 recursive multiplications of $n/2 \times n/2$ matrices $\implies T(n) = 8T(n/2) + \Theta(n^2) = \Theta(n^3)$.
- **Strassen's Insight:** Uses **7 multiplications** ($P_1 \dots P_7$) and 18 additions/subtractions:
  $$T(n) = 7T(n/2) + \Theta(n^2) = \mathbf{\Theta(n^{\log_2 7})} \approx \mathbf{\Theta(n^{2.81})}$$

---

## 3. Greedy Techniques
Make the locally optimal choice at each step (requires **Greedy Choice Property** and **Optimal Substructure**).

### A. Fractional Knapsack Problem
- Items can be broken into fractions. Sort items by **value-to-weight ratio** ($v_i / w_i$) descending and greedily pack until capacity $W$ is full.
- **Time Complexity:** $O(n \log n)$.

### B. Huffman Codes & Data Compression
- Assigns variable-length prefix-free binary codes based on character frequencies (frequent characters get shorter codes).
- **Algorithm:** Build a Min-Heap of frequencies; repeatedly extract the two smallest nodes, merge them into a parent with sum frequency, and re-insert until 1 tree remains.
- **Time Complexity:** $O(n \log n)$ for $n$ distinct characters.

---

## 4. Dynamic Programming (DP)
Solves problems with **Overlapping Subproblems** and **Optimal Substructure** by storing subproblem results (Memoization or Tabulation).

| Problem | State / Recurrence | Complexity |
| :--- | :--- | :---: |
| **0/1 Knapsack** | $dp[i][w] = \max(dp[i-1][w],\ v_i + dp[i-1][w - w_i])$ | $O(nW)$ |
| **Matrix Chain Multiplication** | $m[i,j] = \min_{i \le k < j} (m[i,k] + m[k+1,j] + p_{i-1}p_k p_j)$ | $O(n^3)$ |
| **Longest Common Subsequence (LCS)** | If $X[i]=Y[j]$: $1 + L[i-1][j-1]$; else $\max(L[i-1][j], L[i][j-1])$ | $O(mn)$ |
| **TSP (Held–Karp DP)** | $dp[mask][i] = \min_{j \in mask} (dp[mask \setminus \{i\}][j] + dist[j][i])$ | $O(n^2 2^n)$ |

### Worked Example: 0/1 Knapsack ($W = 5$, Items: `(w=2, v=3), (w=3, v=4), (w=4, v=5)`)
- Capacity 5: Pick Item 1 ($w=2, v=3$) + Item 2 ($w=3, v=4$) $\implies$ Total Weight $= 5$, **Max Value $= 7$**.

---

## 5. Backtracking
Explores the state-space tree depth-first and **prunes** branches that violate constraints.
- **N-Queens Problem:** Place $N$ queens on an $N \times N$ chessboard so no two attack each other (check column, left-diagonal `row - col`, right-diagonal `row + col`). Worst-case: $O(N!)$.
- **Knight's Tour:** Move a knight to visit every square on an $N \times N$ board exactly once using 8 valid L-shaped moves (Warnsdorff's heuristic speeds up search).

---

## Quick Revision Checklist
- [ ] Compare Greedy Fractional Knapsack vs. DP 0/1 Knapsack.
- [ ] Trace Huffman tree construction and Matrix Chain Multiplication parenthesization.
- [ ] Explain Backtracking pruning in N-Queens and Knight's Tour.
