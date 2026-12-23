# BTS40108 – Formal Language and Automata Theory (B.Tech CSE, Semester IV)

**University:** Brainware University — School of Engineering (Department of Computer Science & Engineering)  
**Course Code:** `BTS40108` | **Credits:** `3` | **Weekly Contact Hours:** `3L` | **Total Allotted Hours:** `45H`  
**Prerequisites:** Set theory.

---

## Folder Structure

```text
BTS40108_Formal_Language_and_Automata_Theory/
├── README.md                                          # Course overview, CO mapping & Chomsky cheat sheet
├── Module_01_Introduction_and_Chomsky_Hierarchy.md    # Module I   (7 Hours)
├── Module_02_Regular_Languages_and_Finite_Automata.md # Module II  (10 Hours)
├── Module_03_Context_Free_Languages_and_PDA.md        # Module III (10 Hours)
├── Module_04_Context_Sensitive_Languages_and_LBA.md   # Module IV  (8 Hours)
├── Module_05_Turing_Machines_and_Undecidability.md    # Module V   (10 Hours)
└── images/
    ├── m1_chomsky_hierarchy.png
    └── m5_turing_machine_model.png
```

---

## Syllabus & Course Outcomes (CO) Mapping

| Module | Title | Hours | Course Outcome | Notes File |
| :--- | :--- | :---: | :---: | :--- |
| **Module I** | Introduction & Chomsky Hierarchy | 7H | CO1 | [Module 01](./Module_01_Introduction_and_Chomsky_Hierarchy.md) |
| **Module II** | Regular Languages & Finite Automata | 10H | CO2 | [Module 02](./Module_02_Regular_Languages_and_Finite_Automata.md) |
| **Module III** | Context-Free Languages & Pushdown Automata | 10H | CO3 | [Module 03](./Module_03_Context_Free_Languages_and_PDA.md) |
| **Module IV** | Context-Sensitive Languages & LBA | 8H | CO4 | [Module 04](./Module_04_Context_Sensitive_Languages_and_LBA.md) |
| **Module V** | Turing Machines & Undecidability | 10H | CO5 | [Module 05](./Module_05_Turing_Machines_and_Undecidability.md) |

---

## Closure Properties Quick Reference

| Operation | Regular | DCFL | CFL | CSL | Recursive | RE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Union ($\cup$)** | Yes | No | Yes | Yes | Yes | Yes |
| **Intersection ($\cap$)** | Yes | No | **No** | Yes | Yes | Yes |
| **Complement ($\overline{L}$)** | Yes | **Yes** | **No** | Yes | Yes | **No** |
| **Concatenation ($\cdot$)** | Yes | No | Yes | Yes | Yes | Yes |
| **Kleene Star ($^*$)** | Yes | No | Yes | Yes | Yes | Yes |

---

## Prescribed Textbooks
1. *Introduction to Automata Theory, Languages, and Computation* — J. E. Hopcroft, R. Motwani, J. D. Ullman (Pearson)
2. *Introduction to the Theory of Computation* — Michael Sipser (PWS/Cengage)
