# Module V: Approximation, Randomized Algorithms & Current Trends (9 Hours)

## 1. Approximation Algorithms
Since NP-Complete optimization problems likely have no polynomial-time exact algorithms, **approximation algorithms** find near-optimal solutions in polynomial time with a guaranteed **approximation ratio $\rho(n)$**:
- For minimization: $\frac{C}{C^*} \le \rho(n)$ (where $C$ is algorithm cost, $C^*$ is optimal cost).

### Classic Approximation Algorithms
1. **Vertex Cover (2-Approximation):**
   - Repeatedly pick an arbitrary edge $(u, v)$, add **both** $u$ and $v$ to the cover, and remove all edges incident to $u$ or $v$.
   - Since any optimal cover must include at least one of $u$ or $v$, $|C| \le 2 |C^*|$ (**2-approximation**, $O(V + E)$).
2. **Set-Covering Problem ($(\ln n + 1)$-Approximation):**
   - Greedy algorithm repeatedly picks the set covering the maximum number of remaining uncovered elements.
3. **Metric $k$-Center Clustering (2-Approximation):**
   - Gonzalez's greedy farthest-first traversal picks $k$ centers by always choosing the point farthest from existing centers.

---

## 2. Randomized Algorithms
Algorithms that use random choices to achieve fast expected performance or simplicity.
- **Las Vegas Algorithm:** Always produces the **correct** answer; running time is random (e.g., Randomized QuickSort).
- **Monte Carlo Algorithm:** Fixed running time; output is correct with high probability (e.g., Karger's Min-Cut).

### Key Examples
1. **The Hiring Problem:** Interview $n$ candidates in random order. Expected number of hires is $\sum_{i=1}^n \frac{1}{i} = H_n = \mathbf{\Theta(\ln n)}$.
2. **Karger's Global Minimum Cut:** Repeatedly contract a uniformly random edge until only 2 vertices remain. Single run succeeds with probability $\ge \frac{2}{n(n-1)}$; repeating $O(n^2 \ln n)$ times finds the global min-cut with high probability.

---

## 3. Current Trends in Algorithms
- **Streaming & Sublinear Algorithms:** Processing massive data streams in $O(1)$ or $O(\log n)$ space (e.g., Count-Min Sketch, HyperLogLog).
- **Parallel & Distributed Algorithms:** MapReduce, GPU-accelerated graph analytics.
- **Quantum Algorithms:** Shor's algorithm (factoring), Grover's algorithm ($O(\sqrt{N})$ unstructured search).
- **Learned / AI-Assisted Algorithms:** Using ML predictions to augment data structures (learned indexes, warm-started caching).

---

## Quick Revision Checklist
- [ ] Prove why the greedy Vertex Cover algorithm is a 2-approximation.
- [ ] Distinguish Las Vegas vs. Monte Carlo randomized algorithms.
- [ ] Derive the $\Theta(\ln n)$ expected hires in the Hiring Problem.
