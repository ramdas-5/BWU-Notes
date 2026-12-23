# Module V: Turing Machines & Undecidability (10 Hours)

## 1. The Turing Machine (TM) Model
![Turing Machine Model](./images/m5_turing_machine_model.png)

A **Turing Machine** is a 7-tuple $M = (Q, \Sigma, \Gamma, \delta, q_0, q_{\text{accept}}, q_{\text{reject}})$ where:
- $\delta: Q \times \Gamma \to Q \times \Gamma \times \{L, R\}$ reads a symbol, writes a symbol, and moves the head Left or Right on an infinite tape.

### Recursive vs. Recursively Enumerable Languages
| Class | TM Behavior | Other Name | Closed Under Complement? |
| :--- | :--- | :--- | :---: |
| **Turing-Decidable (Recursive)** | TM **always halts** (accepts $w \in L$, rejects $w \notin L$) | Decidable | **Yes** |
| **Turing-Recognizable (RE)** | TM halts & accepts $w \in L$; may reject **or loop forever** for $w \notin L$ | Semi-decidable | **No** |

**Key Theorem:** $L$ is **Recursive (Decidable)** $\iff$ both $L$ and $\overline{L}$ are **Recursively Enumerable**.

### Variants & Equivalences
- **Multi-tape TM, Nondeterministic TM (NTM), 2-stack PDA, Unrestricted Grammar, and Enumerator TMs** all have the **exact same computational power** as a standard deterministic single-tape TM.

---

## 2. Church–Turing Thesis & Universal Turing Machine (UTM)
- **Church–Turing Thesis:** The intuitive notion of an "effective algorithm" is captured completely by the Turing Machine.
- **Universal Turing Machine ($U$):** A TM that takes $\langle M, w \rangle$ as input and **simulates** $M$ running on $w$ (the theoretical foundation of stored-program computers).

---

## 3. Undecidability, Diagonalization & Rice's Theorem
- **Diagonalization Language ($L_d$):** Not even Recursively Enumerable (no TM recognizes it).
- **Halting Problem ($HALT_{TM}$ / $A_{TM}$):** Decidable? **No (Undecidable)**, though it is Recursively Enumerable. Proved via **Cantor's Diagonalization** (assuming a decider $H$ exists leads to a contradiction on $\langle D, \langle D \rangle \rangle$).
- **Mapping Reducibility ($A \le_m B$):** If $A \le_m B$ and $A$ is undecidable, then $B$ is also undecidable.
- **Rice's Theorem:** **Every non-trivial semantic property** of the language recognized by a Turing Machine is **undecidable** (e.g., "Is $L(M) = \emptyset$?", "Is $L(M)$ regular?").
- **Post Correspondence Problem (PCP):** Classic undecidable problem over strings.

---

## Quick Revision Checklist
- [ ] Distinguish Turing-Decidable (Recursive) vs. Turing-Recognizable (RE) languages.
- [ ] State the Church–Turing Thesis and explain why the Halting Problem is undecidable.
- [ ] Apply Rice's Theorem to identify undecidable properties of Turing Machines.
