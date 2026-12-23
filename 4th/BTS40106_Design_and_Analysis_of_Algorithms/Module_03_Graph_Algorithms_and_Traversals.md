# Module III: Graph Algorithms & Traversals (9 Hours)

## 1. Graph Traversals: BFS & DFS

| Feature | Breadth-First Search (BFS) | Depth-First Search (DFS) |
| :--- | :--- | :--- |
| **Data Structure** | Queue (FIFO) | Stack / Recursion (LIFO) |
| **Traversal Order** | Level-by-level from source $s$ | Deepest path first, then backtracks |
| **Time Complexity** | $O(V + E)$ (Adj. List) | $O(V + E)$ (Adj. List) |
| **Key Applications** | Shortest path in **unweighted** graphs, bipartiteness check | **Topological Sort**, cycle detection, Strongly Connected Components |

### DFS Edge Classification
- **Tree Edge:** Edge in the DFS forest.
- **Back Edge:** Points to an ancestor in the DFS tree (**indicates a cycle** in directed/undirected graphs).
- **Forward / Cross Edges:** Appear in directed graphs.

---

## 2. Topological Sort
- Linear ordering of vertices in a **Directed Acyclic Graph (DAG)** such that for every directed edge $u \to v$, $u$ appears before $v$.
- **Methods:**
  1. **DFS-based:** Run DFS and push vertices onto a stack upon finishing; pop for topological order ($O(V + E)$).
  2. **Kahn's Algorithm (BFS):** Repeatedly remove vertices with `in-degree == 0` ($O(V + E)$).

---

## 3. Minimum Spanning Trees (MST)
A **Spanning Tree** connects all $V$ vertices with $V - 1$ edges and no cycles. An MST minimizes total edge weight.

| Algorithm | Strategy | Data Structure | Time Complexity |
| :--- | :--- | :--- | :---: |
| **Kruskal's** | Sort all edges ascending; add edge if it doesn't form a cycle | Disjoint-Set (Union-Find) | $O(E \log E)$ |
| **Prim's** | Grow tree from start vertex by picking minimum-weight crossing edge | Min-Priority Queue | $O((V + E) \log V)$ |

---

## 4. Shortest Path Algorithms

| Algorithm | Scope | Negative Weights? | Time Complexity |
| :--- | :--- | :---: | :---: |
| **Dijkstra's** | Single-Source (SSSP) | **No** | $O((V + E) \log V)$ |
| **Bellman–Ford** | Single-Source (SSSP) | **Yes** (detects negative cycles) | $O(VE)$ |
| **Floyd–Warshall** | All-Pairs (APSP) | **Yes** (no negative cycles) | $O(V^3)$ |

### Bellman–Ford Key Idea
Relax all $E$ edges $V - 1$ times. Run one more pass: if any edge can still be relaxed, a **negative-weight cycle** exists.

### Floyd–Warshall Recurrence
$$D^{(k)}[i][j] = \min\left(D^{(k-1)}[i][j],\ D^{(k-1)}[i][k] + D^{(k-1)}[k][j]\right)$$

---

## Quick Revision Checklist
- [ ] Trace BFS and DFS on a graph and classify edges.
- [ ] Compare Kruskal's vs. Prim's MST and Dijkstra's vs. Bellman–Ford.
