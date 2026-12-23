# Module IV: Context-Sensitive Languages & LBA (8 Hours)

## 1. Context-Sensitive Grammars (CSG)
- **Production Form:** $\alpha A \beta \to \alpha \gamma \beta$ (or equivalently, **non-contracting** productions $\alpha \to \beta$ where $|\alpha| \le |\beta|$).
- Because length never shrinks ($|\alpha| \le |\beta|$), membership in a CSL is **decidable** (unlike Type 0).
- **Classic CSL Example:** $L = \{a^n b^n c^n \mid n \ge 1\}$ (not a CFL, but is a CSL).

---

## 2. Linear Bounded Automata (LBA)
A **Linear Bounded Automaton (LBA)** is a nondeterministic Turing Machine whose read/write head is **restricted to the portion of the tape containing the input string** (bounded by left/right end-markers `[` and `]`, i.e., space $O(n)$).

- **Equivalence Theorem:** A language is Context-Sensitive (Type 1) **if and only if** it is accepted by a Linear Bounded Automaton (LBA).
- **LBA vs. Turing Machine:** LBA has $O(n)$ bounded tape $\implies$ every LBA halts or loops within finitely many configurations ($|Q| \cdot n \cdot |\Gamma|^n$), making LBA membership decidable.

---

## Quick Revision Checklist
- [ ] Define non-contracting / Context-Sensitive Grammars and give an example ($a^n b^n c^n$).
- [ ] Explain how an LBA restricts a Turing Machine's tape and why LBA $\equiv$ CSG.
