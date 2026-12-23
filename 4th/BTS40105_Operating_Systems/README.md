# BTS40105 – Operating Systems (B.Tech CSE, Semester IV)

**University:** Brainware University — School of Engineering (Department of Computer Science & Engineering)  
**Course Code:** `BTS40105` | **Credits:** `3` | **Weekly Contact Hours:** `3L` | **Total Allotted Hours:** `45H`  
**Prerequisites:** Basic programming logic, Data Structures & Algorithms, Basic mathematics and digital electronics.

---

## Folder Structure

```text
BTS40105_Operating_Systems/
├── README.md                                         # Course overview, CO mapping & cheat sheet
├── Module_01_Introduction_and_OS_Architecture.md     # Module I   (8 Hours)
├── Module_02_Processes_and_CPU_Scheduling.md         # Module II  (8 Hours)
├── Module_03_IPC_Synchronization_and_Deadlocks.md    # Module III (14 Hours)
├── Module_04_Memory_Management_and_Virtual_Memory.md # Module IV  (10 Hours)
├── Module_05_File_and_Disk_Management.md             # Module V   (5 Hours)
└── images/
    ├── m2_process_state_diagram.png
    ├── m2_cpu_scheduling_gantt.png
    └── m5_disk_scheduling_comparison.png
```

---

## Syllabus & Course Outcomes (CO) Mapping

| Module | Title | Hours | Course Outcome | Notes File |
| :--- | :--- | :---: | :---: | :--- |
| **Module I** | Introduction & OS Architecture | 8H | CO1 | [Module 01](./Module_01_Introduction_and_OS_Architecture.md) |
| **Module II** | Processes & CPU Scheduling | 8H | CO2 | [Module 02](./Module_02_Processes_and_CPU_Scheduling.md) |
| **Module III** | IPC, Synchronization & Deadlocks | 14H | CO2, CO3 | [Module 03](./Module_03_IPC_Synchronization_and_Deadlocks.md) |
| **Module IV** | Memory Management & Virtual Memory | 10H | CO3, CO4 | [Module 04](./Module_04_Memory_Management_and_Virtual_Memory.md) |
| **Module V** | File & Disk Management | 5H | CO5 | [Module 05](./Module_05_File_and_Disk_Management.md) |

---

## Quick Formula & Algorithm Cheat Sheet

| Topic | Key Formula / Rule |
| :--- | :--- |
| **Turnaround Time ($TAT$)** | $TAT = \text{Completion Time } (CT) - \text{Arrival Time } (AT)$ |
| **Waiting Time ($WT$)** | $WT = TAT - \text{Burst Time } (BT)$ |
| **Response Time ($RT$)** | $RT = \text{First CPU Allocation Time} - AT$ |
| **Effective Access Time (TLB)** | $EAT = h(t_{\text{TLB}} + t_{\text{mem}}) + (1-h)(t_{\text{TLB}} + 2t_{\text{mem}})$ |
| **Effective Access Time (Demand Paging)** | $EAT = (1 - p)\cdot ma + p \cdot \text{Page Fault Time}$ |
| **Deadlock Necessary Conditions** | Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait (all 4 must hold) |
| **Banker's Safety Check** | $\text{Need}[i] = \text{Max}[i] - \text{Allocation}[i]$; run if $\text{Need}[i] \le \text{Work}$ |

---

## Prescribed Textbooks
1. *Operating System Concepts Essentials*, 9th Edition — Avi Silberschatz, Peter Galvin, Greg Gagne (Wiley)
2. *Operating Systems: Internals and Design Principles*, 5th Edition — William Stallings (PHI)
