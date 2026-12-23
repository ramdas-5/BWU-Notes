# Module V: Graphs and Trees (10 Hours)

> **Syllabus Topics:** Graphs and their properties, Degree, Connectivity, Path, Cycle, Sub Graph, Isomorphism, Eulerian and Hamiltonian Walks, Shortest path Algorithm, Trees and spanning trees and related Algorithm.

---

## 1. Graphs and Their Properties

A **graph** $G = (V, E)$ consists of a finite non-empty set of **vertices (nodes)** $V$ and a set of **edges** $E$ connecting pairs of vertices.

### Basic Graph Types
- **Undirected Graph:** Edges have no direction; $\{u, v\}$.
- **Directed Graph (Digraph):** Edges have direction; $(u, v)$ from $u$ to $v$.
- **Simple Graph:** No self-loops and no parallel (multiple) edges.
- **Complete Graph ($K_n$):** Every pair of distinct vertices is connected; has $\frac{n(n-1)}{2}$ edges.
- **Bipartite Graph:** $V$ can be partitioned into $V_1, V_2$ such that every edge connects a vertex in $V_1$ to one in $V_2$ (contains no odd-length cycles).

### Degree & The Handshaking Lemma
- **Degree $\deg(v)$:** Number of edges incident to vertex $v$ (self-loop counts as $2$).
- **Handshaking Lemma:** For any undirected graph $G = (V, E)$:
  $$\sum_{v \in V} \deg(v) = 2|E|$$
  - *Corollary:* In any graph, the number of vertices with **odd degree** is always **even**.
- For a **directed graph**: $\sum \deg^+(v) = \sum \deg^-(v) = |E|$ (sum of in-degrees = sum of out-degrees = $|E|$).

---

## 2. Connectivity, Path, Cycle, Subgraph & Isomorphism

### Walks, Paths, and Cycles
- **Walk:** Alternating sequence of vertices and edges $v_0, e_1, v_1, \dots, v_k$.
- **Trail:** A walk with **no repeated edges**.
- **Path:** A walk with **no repeated vertices** (and thus no repeated edges).
- **Cycle:** A closed walk ($v_0 = v_k$, length $\ge 3$) with no other repeated vertices.

### Connectivity & Subgraphs
- **Connected Graph:** There is a path between every pair of vertices.
- **Subgraph:** $H = (V', E')$ is a subgraph of $G = (V, E)$ if $V' \subseteq V$ and $E' \subseteq E$.
  - **Spanning Subgraph:** $V' = V$ (includes all vertices of $G$).

### Graph Isomorphism
Two graphs $G_1 = (V_1, E_1)$ and $G_2 = (V_2, E_2)$ are **isomorphic** ($G_1 \cong G_2$) if there is a bijection $f: V_1 \to V_2$ that preserves adjacency:
$$\{u, v\} \in E_1 \iff \{f(u), f(v)\} \in E_2$$

**Quick Necessary Conditions (Graph Invariants) to Check:**
1. Same number of vertices ($|V_1| = |V_2|$).
2. Same number of edges ($|E_1| = |E_2|$).
3. Same **degree sequence** (sorted list of vertex degrees).
4. Same number of cycles of each length.
*(If any invariant fails, they are NOT isomorphic!)*

---

## 3. Eulerian and Hamiltonian Walks

| Feature | Eulerian (Focuses on **Edges**) | Hamiltonian (Focuses on **Vertices**) |
| :--- | :--- | :--- |
| **Trail / Path** | Visits every **edge** exactly once. | Visits every **vertex** exactly once. |
| **Circuit / Cycle** | Closed Eulerian trail (starts & ends at same vertex). | Closed Hamiltonian path. |
| **Necessary & Sufficient Condition** | Connected graph has:<br>• **Eulerian Circuit** iff **all vertices have even degree**.<br>• **Eulerian Trail** iff **0 or 2 vertices have odd degree**. | No simple necessary & sufficient condition (NP-complete!).<br>**Dirac's Theorem (Sufficient):** If $n \ge 3$ and $\deg(v) \ge n/2$ for all $v$, $G$ is Hamiltonian. |

---

## 4. Shortest Path Algorithm (Dijkstra's Algorithm)

**Goal:** Find the shortest path from a single source vertex $s$ to all other vertices in a **weighted graph with non-negative edge weights** ($w(u, v) \ge 0$).

### Algorithm Steps
1. Initialize `dist[s] = 0` and `dist[v] = ∞` for all other $v \in V$. Mark all vertices unvisited.
2. Pick the unvisited vertex $u$ with the **smallest `dist[u]`**.
3. Mark $u$ as visited. For each unvisited neighbor $v$ of $u$, **relax** the edge $(u, v)$:
   $$\text{if } \text{dist}[u] + w(u, v) < \text{dist}[v], \quad \text{update } \text{dist}[v] = \text{dist}[u] + w(u, v)$$
4. Repeat until all vertices are visited.
- **Time Complexity:** $O((V + E) \log V)$ using a min-heap (or $O(V^2)$ with an adjacency matrix).

---

## 5. Trees, Spanning Trees & MST Algorithms

### Tree Properties
A **tree** $T$ is a **connected, acyclic** undirected graph. For a tree with $n$ vertices:
1. $T$ has exactly **$n - 1$ edges**.
2. There is a **unique simple path** between any two vertices.
3. Adding any edge creates a unique cycle; removing any edge disconnects $T$.

### Spanning Tree & Minimum Spanning Tree (MST)
- A **spanning tree** of a connected graph $G$ is a spanning subgraph that is a tree (contains all $n$ vertices and $n - 1$ edges).
- A **Minimum Spanning Tree (MST)** of a weighted connected graph is a spanning tree with the **minimum possible sum of edge weights**.

### Kruskal's vs. Prim's Algorithm (Greedy MST Algorithms)

| Feature | Kruskal's Algorithm | Prim's Algorithm |
| :--- | :--- | :--- |
| **Strategy** | Sort all edges by weight ascending; add the smallest edge that **doesn't form a cycle** (using Union-Find). | Start from any vertex; repeatedly add the minimum-weight edge connecting the **current tree to a new vertex**. |
| **Best For** | **Sparse** graphs ($E \approx V$). | **Dense** graphs ($E \approx V^2$). |
| **Time Complexity** | $O(E \log E)$ | $O(E \log V)$ with min-heap |

### Visual Comparison: MST vs. Dijkstra's Shortest Path Tree
A common exam trap is confusing the **MST** (which minimizes *total edge weight*) with **Dijkstra's Shortest Path Tree** (which minimizes *distance from source $A$*). Notice how edge `A–C` (weight 5) is excluded in the MST (because `B–C` has weight 2) but included in Dijkstra's tree!

![MST vs Shortest Path Tree](images/m5_mst_and_shortest_path.png)

---

## Module V Quick Revision Checklist
- [ ] Handshaking Lemma: $\sum \deg(v) = 2|E|$.
- [ ] Eulerian Circuit $\iff$ connected + all degrees even.
- [ ] Tree with $n$ vertices has $n - 1$ edges.
- [ ] Dijkstra fails on **negative** edge weights; Kruskal & Prim both find MSTs (total weight is always unique if edge weights are distinct).
