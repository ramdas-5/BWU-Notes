# Module III: IPC, Synchronization & Deadlocks (14 Hours)

## 1. Inter-Process Communication (IPC)
- **Independent Processes:** Do not affect or get affected by other processes.
- **Cooperating Processes:** Share data or state. *Advantages:* Information sharing, computation speedup, modularity, convenience.
- **Two Fundamental IPC Models:**
  1. **Shared Memory:** Processes map a shared memory region; fast (memory speed), requires explicit synchronization.
  2. **Message Passing:** Processes communicate via `send()` and `receive()` system calls; slower (kernel intervention), easier for distributed systems.

---

## 2. Critical Section Problem & Synchronization
A **Race Condition** occurs when multiple processes access and manipulate shared data concurrently, and the outcome depends on the order of execution.

### Requirements for a Valid Critical Section (CS) Solution
1. **Mutual Exclusion:** Only one process can execute in its CS at a time.
2. **Progress:** If no process is in the CS and some wish to enter, only processes not in their remainder section can decide who enters next, and this cannot be postponed indefinitely.
3. **Bounded Waiting:** There is a bound on the number of times other processes can enter their CS after a process has requested entry.

### Software & Hardware Solutions
- **Peterson's Solution (2 processes):** Uses `int turn` and `boolean flag[2]`. Satisfies all 3 CS requirements (assuming atomic loads/stores).
- **Hardware Instructions:** `TestAndSet()` and `CompareAndSwap()` provide atomic read-modify-write operations to build spinlocks.

### Semaphores, Monitors & Event Counters
- **Semaphore ($S$):** An integer synchronization variable accessed only via two atomic operations:
  - `wait(S)` (or `P`): `while (S <= 0); S--;`
  - `signal(S)` (or `V`): `S++;`
  - **Binary Semaphore:** Value is $0$ or $1$ (acts like a mutex lock).
  - **Counting (Record-based) Semaphore:** Ranges over an unrestricted domain; tracks available instances of a resource.
- **Monitors:** High-level synchronization construct encapsulating shared data, procedures, and condition variables (`wait()`, `signal()`), ensuring only one process is active inside the monitor at a time.
- **Event Counters:** Monotonically non-decreasing integer counters (`advance()`, `read()`, `await()`) used for lock-free ordering of events.

### Classical IPC Problems
1. **Bounded-Buffer (Producer–Consumer):** Uses `mutex = 1`, `empty = N`, `full = 0`.
2. **Readers–Writers Problem:** Multiple readers can read simultaneously, but a writer needs exclusive access (uses `rw_mutex` and `read_count`).
3. **Dining Philosophers Problem:** 5 philosophers, 5 chopsticks. Naive solution causes deadlock. Fixed by allowing at most 4 philosophers at the table, picking up both chopsticks atomically, or asymmetric ordering.

---

## 3. Deadlocks
A **deadlock** is a permanent blocking of a set of processes that each hold a resource and wait for a resource held by another process in the set.

### Four Necessary & Sufficient Conditions (Coffman Conditions)
1. **Mutual Exclusion:** At least one resource is held in a non-shareable mode.
2. **Hold and Wait:** A process holds at least one resource while waiting for additional resources.
3. **No Preemption:** Resources cannot be forcibly taken away; they are released voluntarily.
4. **Circular Wait:** A closed chain $P_0 \to P_1 \to \dots \to P_n \to P_0$ exists where each process waits for a resource held by the next.

### Resource Allocation Graph (RAG)
- **Vertices:** Processes (circles) and Resource types (rectangles with dots for instances).
- **Edges:** Request edge ($P_i \to R_j$) and Assignment edge ($R_j \to P_i$).
- **Rule:** No cycle $\implies$ **No deadlock**. Cycle with single-instance resources $\implies$ **Deadlock**. Cycle with multi-instance resources $\implies$ **Possible deadlock**.

---

## 4. Deadlock Handling Strategies

| Strategy | Mechanism | Trade-off |
| :--- | :--- | :--- |
| **Prevention** | Break at least one of the 4 Coffman conditions (e.g., impose total ordering on resources to break Circular Wait) | Low device utilization, reduced throughput |
| **Avoidance** | Dynamically check if granting a request leaves the system in a **Safe State** (**Banker's Algorithm**) | Requires knowing `Max` resource needs in advance |
| **Detection & Recovery** | Periodically run cycle detection (**Wait-For Graph** for single-instance) or matrix check, then terminate processes or preempt resources | Detection overhead + recovery loss |
| **Ignorance (Ostrich)** | Pretend deadlocks never occur (used by Linux/Windows for rare cases) | Simple, zero runtime overhead |

### Worked Example: Banker's Algorithm
Suppose 3 processes ($P_0, P_1, P_2$) and 1 resource type with 10 total instances (`Available = 3`):

| Process | Allocation | Max | Need (`Max - Alloc`) |
| :---: | :---: | :---: | :---: |
| $P_0$ | 2 | 4 | 2 |
| $P_1$ | 3 | 6 | 3 |
| $P_2$ | 2 | 8 | 6 |

- `Work = 3`. $P_0$ needs $2 \le 3 \implies$ run $P_0$, `Work = 3 + 2 = 5`.
- $P_1$ needs $3 \le 5 \implies$ run $P_1$, `Work = 5 + 3 = 8`.
- $P_2$ needs $6 \le 8 \implies$ run $P_2$, `Work = 8 + 2 = 10`.
- **Safe Sequence:** $\langle P_0, P_1, P_2 \rangle$ $\implies$ System is in a **Safe State**.

---

## Quick Revision Checklist
- [ ] Explain the 3 Critical Section requirements and Peterson's solution.
- [ ] Write semaphore pseudo-code for Producer–Consumer and Readers–Writers.
- [ ] List the 4 deadlock conditions and trace Banker's Algorithm for a safe sequence.
