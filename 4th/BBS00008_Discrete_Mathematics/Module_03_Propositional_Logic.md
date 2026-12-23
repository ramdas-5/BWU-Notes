# Module III: Propositional Logic (8 Hours)

> **Syllabus Topics:** Syntax, Semantics, Validity and Satisfiability, Basic Connectives and Truth Tables, Logical Equivalence: The Laws of Logic, Logical Implication, Rules of Inference, The use of Quantifiers.

---

## 1. Syntax & Semantics of Propositional Logic

### Proposition
A **proposition** (or statement) is a declarative sentence that is **either True ($T$) or False ($F$)**, but not both.
- **Propositions:** "2 + 3 = 5" ($T$), "Delhi is in France" ($F$).
- **Not propositions:** "Close the door!" (command), "What time is it?" (question), "$x + 1 = 5$" (open sentence / predicate until $x$ is specified).

### Syntax vs. Semantics
- **Syntax:** The formal rules for building valid expressions, called **Well-Formed Formulas (WFFs)**, from propositional variables ($p, q, r, \dots$), connectives, and parentheses.
- **Semantics:** Assigning **truth values** ($T$ or $F$) to variables (called a *valuation* or *truth assignment*) and evaluating the truth value of the compound formula.

---

## 2. Basic Connectives & Truth Tables

| Connective | Symbol | Name | Meaning | When is it True? |
| :--- | :---: | :--- | :--- | :--- |
| **NOT** | $\neg p$ | Negation | "not $p$" | When $p$ is $F$ |
| **AND** | $p \land q$ | Conjunction | "$p$ and $q$" | Only when **both** $p$ and $q$ are $T$ |
| **OR** | $p \lor q$ | Disjunction | "$p$ or $q$" (inclusive) | When **at least one** of $p, q$ is $T$ |
| **IF–THEN** | $p \to q$ | Implication | "if $p$, then $q$" | Always $T$, **except** when $p=T$ and $q=F$ |
| **IF & ONLY IF** | $p \leftrightarrow q$ | Biconditional | "$p$ iff $q$" | When $p$ and $q$ have the **same** truth value |

**Precedence Order (highest to lowest):** $\neg \ >\ \land \ >\ \lor \ >\ \to \ >\ \leftrightarrow$.

### Combined Truth Table
| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \to q$ | $p \leftrightarrow q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $F$ | $T$ | $T$ | $T$ | $T$ |
| $T$ | $F$ | $F$ | $F$ | $T$ | $F$ | $F$ |
| $F$ | $T$ | $T$ | $F$ | $T$ | $T$ | $F$ |
| $F$ | $F$ | $T$ | $F$ | $F$ | $T$ | $T$ |

### Variants of Implication ($p \to q$)
- **Converse:** $q \to p$
- **Inverse:** $\neg p \to \neg q$
- **Contrapositive:** $\neg q \to \neg p$ *(always logically equivalent to $p \to q$!)*

---

## 3. Validity and Satisfiability

Every compound proposition falls into one of three semantic categories:

| Category | Definition | Example |
| :--- | :--- | :--- |
| **Tautology (Valid)** | Always $T$ under **every** truth assignment. | $p \lor \neg p$ |
| **Contradiction (Unsatisfiable)** | Always $F$ under **every** truth assignment. | $p \land \neg p$ |
| **Contingency** | $T$ for some assignments and $F$ for others. | $p \to q$ |

- A formula is **satisfiable** if there exists **at least one** truth assignment that makes it $T$ (so both tautologies and contingencies are satisfiable).
- **Connection:** A formula $\phi$ is **valid (tautology)** if and only if $\neg \phi$ is **unsatisfiable (contradiction)**.

---

## 4. Logical Equivalence: The Laws of Logic

Two formulas $P$ and $Q$ are **logically equivalent** ($P \equiv Q$) if $P \leftrightarrow Q$ is a tautology (they have identical truth tables).

### Fundamental Laws of Logic
| Law Name | Equivalences |
| :--- | :--- |
| **Identity** | $p \land T \equiv p$, $\quad p \lor F \equiv p$ |
| **Domination** | $p \lor T \equiv T$, $\quad p \land F \equiv F$ |
| **Idempotent** | $p \lor p \equiv p$, $\quad p \land p \equiv p$ |
| **Double Negation** | $\neg(\neg p) \equiv p$ |
| **Commutative** | $p \lor q \equiv q \lor p$, $\quad p \land q \equiv q \land p$ |
| **Associative** | $(p \lor q) \lor r \equiv p \lor (q \lor r)$, $\quad (p \land q) \land r \equiv p \land (q \land r)$ |
| **Distributive** | $p \lor (q \land r) \equiv (p \lor q) \land (p \lor r)$, $\quad p \land (q \lor r) \equiv (p \land q) \lor (p \land r)$ |
| **De Morgan's Laws** | $\neg(p \land q) \equiv \neg p \lor \neg q$, $\quad \neg(p \lor q) \equiv \neg p \land \neg q$ |
| **Absorption** | $p \lor (p \land q) \equiv p$, $\quad p \land (p \lor q) \equiv p$ |
| **Implication** | $p \to q \equiv \neg p \lor q$ |
| **Biconditional** | $p \leftrightarrow q \equiv (p \to q) \land (q \to p)$ |

### Solved Example 1: Prove $\neg(p \lor (\neg p \land q)) \equiv \neg p \land \neg q$
1. $\neg(p \lor (\neg p \land q))$
2. $\equiv \neg p \land \neg(\neg p \land q)$ *(De Morgan's)*
3. $\equiv \neg p \land (\neg(\neg p) \lor \neg q)$ *(De Morgan's)*
4. $\equiv \neg p \land (p \lor \neg q)$ *(Double Negation)*
5. $\equiv (\neg p \land p) \lor (\neg p \land \neg q)$ *(Distributive)*
6. $\equiv F \lor (\neg p \land \neg q)$ *(Negation Law)*
7. $\equiv \neg p \land \neg q$ *(Identity Law)* $\checkmark$

---

## 5. Logical Implication & Rules of Inference

An **argument** consists of premises $P_1, P_2, \dots, P_n$ and a conclusion $Q$. It is **valid** if $(P_1 \land P_2 \land \dots \land P_n) \to Q$ is a tautology (written $P_1, P_2, \dots, P_n \vdash Q$).

### Standard Rules of Inference

| Rule Name | Premises | Conclusion | Tautology Form |
| :--- | :--- | :---: | :--- |
| **Modus Ponens** | $p,\ p \to q$ | $\therefore q$ | $[p \land (p \to q)] \to q$ |
| **Modus Tollens** | $\neg q,\ p \to q$ | $\therefore \neg p$ | $[\neg q \land (p \to q)] \to \neg p$ |
| **Hypothetical Syllogism** | $p \to q,\ q \to r$ | $\therefore p \to r$ | $[(p \to q) \land (q \to r)] \to (p \to r)$ |
| **Disjunctive Syllogism** | $p \lor q,\ \neg p$ | $\therefore q$ | $[(p \lor q) \land \neg p] \to q$ |
| **Addition** | $p$ | $\therefore p \lor q$ | $p \to (p \lor q)$ |
| **Simplification** | $p \land q$ | $\therefore p$ | $(p \land q) \to p$ |
| **Conjunction** | $p,\ q$ | $\therefore p \land q$ | $[(p) \land (q)] \to (p \land q)$ |
| **Resolution** | $p \lor q,\ \neg p \lor r$ | $\therefore q \lor r$ | $[(p \lor q) \land (\neg p \lor r)] \to (q \lor r)$ |

### Solved Example 2: Formal Proof Using Rules of Inference
Given premises: (1) $p \to q$, (2) $q \to r$, (3) $\neg r$, (4) $p \lor s$. Show $s$.
1. $p \to r$ *(from 1, 2 by Hypothetical Syllogism)*
2. $\neg p$ *(from 1', 3 by Modus Tollens)*
3. $s$ *(from 4, 2' by Disjunctive Syllogism)* $\checkmark$

---

## 6. Predicates and Quantifiers

A **predicate** $P(x)$ is a statement containing a variable $x$ over a **domain of discourse** $D$. It becomes a proposition when $x$ is given a value or bound by a **quantifier**.

### Types of Quantifiers
1. **Universal Quantifier ($\forall$):** $\forall x\, P(x)$ means *"For all $x$ in $D$, $P(x)$ is true."*
   - False if there is at least one **counterexample** $c \in D$ with $P(c) = F$.
2. **Existential Quantifier ($\exists$):** $\exists x\, P(x)$ means *"There exists at least one $x$ in $D$ such that $P(x)$ is true."*
   - True if at least one $c \in D$ has $P(c) = T$.

### De Morgan's Laws for Quantifiers (Negation)
- $\neg(\forall x\, P(x)) \equiv \exists x\, \neg P(x)$ *("Not everyone passed" $\equiv$ "Someone failed")*
- $\neg(\exists x\, P(x)) \equiv \forall x\, \neg P(x)$ *("No one passed" $\equiv$ "Everyone failed")*

### Nested Quantifiers (Order Matters!)
- $\forall x \forall y\, P(x, y) \equiv \forall y \forall x\, P(x, y)$ (order doesn't matter for same quantifier).
- $\exists x \exists y\, P(x, y) \equiv \exists y \exists x\, P(x, y)$.
- **$\forall x \exists y\, P(x, y) \not\equiv \exists y \forall x\, P(x, y)$!**
  - *Example over $\mathbb{Z}$:* $\forall x \exists y\ (x + y = 0)$ is **True** (every $x$ has $y = -x$), whereas $\exists y \forall x\ (x + y = 0)$ is **False** (no single $y$ works for all $x$).

---

## Module III Quick Revision Checklist
- [ ] $p \to q$ is **only** false when $p = T$ and $q = F$.
- [ ] Contrapositive ($\neg q \to \neg p$) is always equivalent to $p \to q$.
- [ ] Valid = Tautology; Unsatisfiable = Contradiction.
- [ ] Negating a quantifier flips $\forall \leftrightarrow \exists$ and negates the predicate.
