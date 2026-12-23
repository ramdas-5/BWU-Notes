# Module III: Context-Free Languages & Pushdown Automata (10 Hours)

## 1. Context-Free Grammars (CFG), Parse Trees & Ambiguity
- A **CFG** $G = (V, T, P, S)$ has productions $A \to \gamma$ where $A \in V$.
- **Parse Tree:** Graphical representation of a derivation (root = $S$, leaves = terminals).
- **Ambiguity:** A CFG is **ambiguous** if there exists at least one string $w \in L(G)$ with **two or more distinct parse trees** (or two leftmost derivations).

---

## 2. Normal Forms (CNF & GNF)
Before converting to normal forms, **simplify** the CFG: remove $\varepsilon$-productions, unit productions ($A \to B$), and useless symbols.

| Normal Form | Production Shape | Key Property |
| :--- | :--- | :--- |
| **Chomsky Normal Form (CNF)** | $A \to BC$ or $A \to a$ (plus $S \to \varepsilon$ if $\varepsilon \in L$) | Parse trees are **binary trees**; string of length $n$ takes **$2n - 1$** derivation steps |
| **Greibach Normal Form (GNF)** | $A \to a\alpha$ ($a \in T$, $\alpha \in V^*$) | Each step produces 1 terminal; string of length $n$ takes **$n$** steps |

---

## 3. Pushdown Automata (PDA)
A **PDA** is a Finite Automaton equipped with an unbounded **Stack**: $M = (Q, \Sigma, \Gamma, \delta, q_0, Z_0, F)$.
- **Acceptance:** By **Final State** or by **Empty Stack** (both are equivalent in power for NPDA).
- **CFG $\iff$ NPDA Equivalence:** A language is Context-Free **iff** it is accepted by a Nondeterministic PDA.
- **DPDA vs. NPDA:** Unlike finite automata, **NPDA is strictly more powerful than DPDA**!
  - $L = \{ww^R \mid w \in \{a, b\}^*\}$ is accepted by NPDA (CFL), but **not** by any DPDA (not a DCFL).
  - DCFLs are closed under **complement**, whereas general CFLs are **not**.

---

## 4. Pumping Lemma for CFLs
If $L$ is a CFL, $\exists p \ge 1$ such that any $s \in L$ with $|s| \ge p$ can be written as $s = uvxyz$ where:
1. $|vxy| \le p$
2. $|vy| \ge 1$
3. $\forall i \ge 0,\ uv^i x y^i z \in L$

**Classic Non-CFL Example:** $L = \{a^n b^n c^n \mid n \ge 0\}$. Because $|vxy| \le p$, $v$ and $y$ can span at most 2 distinct symbol types, so pumping breaks the 3-way equality!

---

## Quick Revision Checklist
- [ ] Convert a CFG to CNF and GNF.
- [ ] Contrast NPDA vs. DPDA and design a PDA for $\{a^n b^n\}$.
- [ ] Use the CFL Pumping Lemma to show $\{a^n b^n c^n\}$ is not context-free.
