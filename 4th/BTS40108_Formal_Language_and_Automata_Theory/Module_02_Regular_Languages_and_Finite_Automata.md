# Module II: Regular Languages & Finite Automata (10 Hours)

## 1. Finite Automata: DFA vs. NFA

| Feature | Deterministic FA (DFA) | Nondeterministic FA (NFA) |
| :--- | :--- | :--- |
| **5-Tuple** | $M = (Q, \Sigma, \delta, q_0, F)$ | $M = (Q, \Sigma, \delta, q_0, F)$ |
| **Transition $\delta$** | $\delta: Q \times \Sigma \to Q$ (exact 1 next state) | $\delta: Q \times (\Sigma \cup \{\varepsilon\}) \to 2^Q$ (0, 1, or many states) |
| **$\varepsilon$-Moves** | Not allowed | Allowed in $\varepsilon$-NFA |
| **Power** | **Equivalent** (every NFA has an equivalent DFA via Subset Construction) | Easier to design; worst-case $2^{|Q|}$ states in DFA |

---

## 2. Regular Expressions & Equivalence
- **Regular Expressions (RE):** Built from $\emptyset, \varepsilon, a \in \Sigma$ using Union ($+$), Concatenation ($\cdot$), and Kleene Star ($^*$).
- **Kleene's Theorem:** A language is accepted by a DFA/NFA **if and only if** it is described by a Regular Expression.
- **Arden's Theorem:** For $R = Q + RP$ (where $\varepsilon \notin P$), the unique solution is $R = QP^*$ (used to convert DFA $\to$ RE).
- **Regular Grammars:** Right-linear ($A \to aB \mid a$) and Left-linear grammars generate **exactly** the Regular Languages.

---

## 3. Minimization of DFA (Myhill–Nerode / Equivalence Partitioning)
1. Remove unreachable states from $q_0$.
2. Partition states into $P_0 = \{F,\ Q \setminus F\}$ (0-equivalent).
3. Refine $P_k \to P_{k+1}$: two states $p, q$ stay in the same block iff $\forall a \in \Sigma$, $\delta(p, a)$ and $\delta(q, a)$ are in the same block of $P_k$.
4. Stop when $P_{k+1} = P_k$. Each block becomes a state in the minimal DFA.

---

## 4. Pumping Lemma for Regular Languages
Used to **prove a language is NOT regular** (never to prove it is regular).

**Statement:** If $L$ is regular, there exists a pumping length $p \ge 1$ such that every string $s \in L$ with $|s| \ge p$ can be split into $s = xyz$ satisfying:
1. $|xy| \le p$
2. $|y| \ge 1$ ($y \neq \varepsilon$)
3. $\forall i \ge 0,\ xy^i z \in L$

**Classic Non-Regular Example:** $L = \{a^n b^n \mid n \ge 0\}$. Pick $s = a^p b^p$. Since $|xy| \le p$, $y = a^k$ ($k \ge 1$). Pumping $i = 2$ gives $a^{p+k} b^p \notin L$. Contradiction!

---

## Quick Revision Checklist
- [ ] Convert NFA/$\varepsilon$-NFA to DFA using Subset Construction.
- [ ] Apply Arden's Theorem to find a Regular Expression from a DFA.
- [ ] Minimize a DFA using equivalence partitioning and prove non-regularity via the Pumping Lemma.
