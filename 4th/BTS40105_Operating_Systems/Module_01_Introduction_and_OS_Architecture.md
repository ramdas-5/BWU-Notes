# Module I: Introduction & OS Architecture (8 Hours)

## 1. What is an Operating System?
An **Operating System (OS)** is system software that acts as an intermediary between computer hardware and user applications.

### Two Perspectives
| View | Focus | Goal |
| :--- | :--- | :--- |
| **User View** | Ease of use, responsiveness, and interface (GUI/CLI) | Maximize user convenience and application performance |
| **System View** | **Resource Allocator** & **Control Program** | Manage CPU, memory, I/O devices fairly and prevent errors/misuse |

---

## 2. Computer System Architecture
- **Single-Processor Systems:** One main CPU executing a general-purpose instruction set (may include special-purpose I/O or GPU processors).
- **Multiprocessor Systems (Parallel Systems):** Two or more processors sharing a common bus, clock, memory, and peripherals.
  - **Asymmetric Multiprocessing (AMP):** Master-slave model; one master processor schedules tasks for worker processors.
  - **Symmetric Multiprocessing (SMP):** All processors are peers; each runs the OS and shares ready queues.
- **Graceful Degradation & Fault Tolerance:** The ability of a system to continue operating at a reduced capacity when one or more hardware components fail (rather than crashing completely).

---

## 3. Types of Operating Systems & Execution Modes

| OS Type | Key Mechanism | Example |
| :--- | :--- | :--- |
| **Batch OS** | Jobs with similar needs are grouped and executed sequentially without user interaction | IBM OS/360 |
| **Multiprogramming OS** | Keeps multiple jobs in memory; CPU switches to another job whenever the current job waits for I/O | Early UNIX |
| **Time-Sharing (Multitasking)** | CPU switches rapidly among jobs using a time quantum so users can interact with each program | Linux, Windows, macOS |
| **Real-Time OS (RTOS)** | Strict timing constraints (**Hard RTOS**: missed deadline = failure; **Soft RTOS**: degraded quality) | VxWorks, FreeRTOS |
| **Distributed OS** | Manages a network of independent machines as a single coherent system | Amoeba, LOCUS |

### Multiprogramming vs. Multitasking
- **Multiprogramming:** Maximizes **CPU utilization** by overlapping CPU and I/O operations (switches only on I/O or completion).
- **Multitasking:** Extension of multiprogramming that maximizes **responsiveness** via rapid time-sliced context switching.

### Dual-Mode Operation
To protect the OS from errant user programs, hardware provides a **mode bit**:
- **User Mode (`mode bit = 1`):** Executes user applications; privileged instructions are blocked.
- **Kernel Mode (`mode bit = 0`):** Executes OS kernel code; full access to hardware and privileged instructions (e.g., I/O control, timer management, interrupt handling).
- Transition from User → Kernel occurs via **System Calls** (software interrupts / traps).

---

## 4. Operating System Services & System Calls
### Core OS Services
1. **User-facing:** User Interface (CLI/GUI), Program Execution, I/O Operations, File-System Manipulation, Communications, Error Detection.
2. **System-facing:** Resource Allocation, Accounting/Logging, Protection and Security.

### Categories of System Calls
- **Process Control:** `fork()`, `exec()`, `exit()`, `wait()`
- **File Management:** `open()`, `read()`, `write()`, `close()`
- **Device Management:** `ioctl()`, `read()`, `write()`
- **Information Maintenance:** `getpid()`, `time()`, `sleep()`
- **Communications:** `pipe()`, `shmget()`, `socket()`

---

## 5. OS Structures, Kernels & Virtual Machines

| OS Structure / Kernel | Architecture | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Simple / Monolithic** | Entire OS (FS, memory, drivers, IPC) runs in kernel space | High performance (direct function calls) | Hard to maintain; one driver bug can crash the OS |
| **Layered** | Divided into hierarchical layers ($Layer\ 0$ = hardware, $Layer\ N$ = UI) | Modularity, easy debugging | Overhead of crossing multiple layers |
| **Microkernel** | Only minimal services (IPC, basic scheduling) in kernel; rest in user space | High reliability, security, extensibility | Message-passing overhead |
| **Modular (Loadable)** | Core kernel + dynamically loadable kernel modules (LKMs) | Combines monolithic speed with modularity | Module dependency management |
| **Hybrid** | Combines monolithic performance with microkernel modularity | Balanced speed and stability | Complex design (e.g., Windows NT, macOS XNU) |

### Virtual Machines (VMs)
A **Virtual Machine** abstracts hardware into isolated execution environments using a **Hypervisor** (VMM):
- **Type 1 (Bare-Metal):** Runs directly on hardware (e.g., VMware ESXi, KVM, Xen).
- **Type 2 (Hosted):** Runs on top of a host OS (e.g., VirtualBox, VMware Workstation).

---

## 6. Tizen OS & Tizen in IoT
- **Tizen OS:** An open-source, Linux-based operating system hosted by the **Linux Foundation** and governed by Samsung/Intel (Tizen Association).
- **Architecture:** Linux Kernel + Tizen Core Services (EFL/HTML5 web runtime, connectivity, sensor framework).
- **Implementation in IoT:** Designed with a lightweight footprint (**Tizen RT** for microcontrollers without MMU, standard Tizen for smart TVs, wearables, smart appliances). Provides built-in **IoTivity / OCF** connectivity, low power consumption, and edge-device security.

---

## Quick Revision Checklist
- [ ] Explain User View vs. System View and Dual-Mode Operation (`mode bit`).
- [ ] Distinguish Multiprogramming vs. Multitasking and SMP vs. AMP.
- [ ] Compare Monolithic, Layered, Microkernel, and Modular OS structures.
- [ ] Summarize Tizen OS architecture and why Tizen RT fits IoT devices.
