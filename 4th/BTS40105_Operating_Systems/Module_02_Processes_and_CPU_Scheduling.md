# Module II: Processes & CPU Scheduling (8 Hours)

## 1. Process Concepts
A **process** is a program in execution (an active entity, unlike a passive program file on disk).

### Memory Layout of a Process
- **Text Section:** Compiled program code.
- **Data Section:** Global and static variables.
- **Heap:** Dynamically allocated memory at runtime (`malloc`/`new`).
- **Stack:** Temporary data (function parameters, return addresses, local variables).

### Process States & Process Control Block (PCB)
![Process State Transition Diagram](./images/m2_process_state_diagram.png)

Each process is represented in the OS by a **Process Control Block (PCB)** storing:
- Process State, Process ID (PID)
- Program Counter (PC) & CPU Registers
- CPU Scheduling Information (priority, queue pointers)
- Memory-Management Info (page tables, base/limit registers)
- Accounting & I/O Status Info (open files, allocated devices)

### Context Switching
When the CPU switches from process $P_0$ to $P_1$, the OS saves $P_0$'s state into its PCB and loads $P_1$'s state from its PCB. Context switch time is **pure overhead** (no useful work done during the switch).

---

## 2. Process Scheduling & Schedulers
| Scheduler | Frequency | Role | Controls |
| :--- | :--- | :--- | :--- |
| **Long-Term (Job)** | Infrequent (seconds/minutes) | Selects jobs from disk pool into memory | **Degree of multiprogramming** |
| **Short-Term (CPU)** | Very frequent (milliseconds) | Selects ready process from RAM for CPU | CPU allocation |
| **Medium-Term** | Moderate | Swaps processes out/in of memory | Memory & multiprogramming balance |

### Scheduling Criteria
- **CPU Utilization:** Keep CPU as busy as possible (0–100%).
- **Throughput:** Number of processes completed per unit time.
- **Turnaround Time ($TAT$):** $CT - AT$ (total time from submission to completion).
- **Waiting Time ($WT$):** $TAT - BT$ (total time spent waiting in the ready queue).
- **Response Time ($RT$):** Time from submission until the **first response** is produced.

---

## 3. CPU Scheduling Algorithms

| Algorithm | Preemptive? | Key Idea | Pros & Cons |
| :--- | :---: | :--- | :--- |
| **FCFS** | No | Serves in arrival order | Simple; suffers from **Convoy Effect** |
| **SJF** | No | Shortest burst time first | Provably minimum average WT; can cause **starvation** |
| **SRTF** | Yes | Preemptive SJF (shortest remaining time) | Optimal average WT; requires burst prediction |
| **Priority** | Both | Highest priority runs first | Flexible; starvation solved via **Aging** |
| **Round Robin (RR)** | Yes | Fixed time quantum $q$ in circular queue | Fair, low response time; high $q \to$ FCFS, low $q \to$ high context-switch overhead |
| **Multilevel Queue (MLQ)** | Yes/No | Separate queues (System, Interactive, Batch) with fixed priority | Matches job classes; lower queues may starve |
| **Multilevel Feedback Queue (MLFQ)** | Yes | Processes move between queues based on CPU burst behavior | Adapts dynamically; prevents starvation |

### Worked Example: FCFS vs. SJF vs. Round Robin ($q = 4$)
Given processes all arriving at $t = 0$: $P_1 = 24\text{ ms}$, $P_2 = 3\text{ ms}$, $P_3 = 3\text{ ms}$.

![CPU Scheduling Gantt Comparison](./images/m2_cpu_scheduling_gantt.png)

- **FCFS:** $WT = (0 + 24 + 27)/3 = \mathbf{17.0\text{ ms}}$ (Convoy effect: $P_2, P_3$ wait behind $P_1$).
- **SJF:** $WT = (6 + 0 + 3)/3 = \mathbf{3.0\text{ ms}}$ (82% reduction in waiting time).
- **Round Robin ($q=4$):** $P_1$ runs $[0,4]$, $P_2$ $[4,7]$, $P_3$ $[7,10]$, $P_1$ $[10,30]$. $WT = (6 + 4 + 7)/3 = \mathbf{5.67\text{ ms}}$.

---

## 4. Threads & Multithreading
A **thread** is the basic unit of CPU utilization (lightweight process). Threads within the same process **share** code, data, and open files, but each has its own **Thread ID, Program Counter, Registers, and Stack**.

- **Benefits:** Responsiveness, Resource Sharing, Economy (cheaper than process creation), Scalability on multicore CPUs.
- **Types:** **User-level threads** (managed by user library; fast, but one blocking call blocks all) vs. **Kernel-level threads** (managed by OS; true parallelism).
- **Multithreading Models:** Many-to-One, One-to-One (Linux/Windows), Many-to-Many.

---

## 5. Real-Time CPU Scheduling
- **Rate-Monotonic (RM) Scheduling:** Static-priority preemptive algorithm for periodic tasks. Priority is inversely proportional to **period** $T_i$ (shorter period = higher priority).
  - Schedulability bound (Liu & Layland): $\sum_{i=1}^n \frac{C_i}{T_i} \le n(2^{1/n} - 1)$ (converges to $\approx 69.3\%$ as $n \to \infty$).
- **Earliest-Deadline-First (EDF) Scheduling:** Dynamic-priority algorithm; the task with the **earliest absolute deadline** gets highest priority.
  - Optimal for uniprocessor real-time systems: schedulable iff $\sum_{i=1}^n \frac{C_i}{T_i} \le 100\%$.

---

## Quick Revision Checklist
- [ ] Draw the 5-state process diagram and list PCB fields.
- [ ] Solve Gantt charts for FCFS, SJF, SRTF, Priority, and Round Robin.
- [ ] Compare User-level vs. Kernel-level threads and RM vs. EDF scheduling.
