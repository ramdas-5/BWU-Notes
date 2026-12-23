# Module V: File & Disk Management (5 Hours)

## 1. File Concepts & Access Methods
- **File:** A named collection of related information recorded on secondary storage.
- **Access Methods:**
  - **Sequential Access:** Read/write records in order (e.g., text files, tape).
  - **Direct (Random) Access:** Jump directly to block $n$ in $O(1)$ (e.g., databases).
  - **Indexed Access:** Maintain an index of pointers to blocks for fast key lookup.

### Directory Structures
Single-Level $\to$ Two-Level $\to$ **Tree-Structured** (standard in OS) $\to$ Acyclic-Graph (supports shared files via links) $\to$ General Graph.

---

## 2. File Allocation & Free-Space Management

| Allocation Method | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Contiguous** | File occupies consecutive disk blocks | Fast sequential & direct access | External fragmentation; hard to grow files |
| **Linked** | Each block points to the next block (FAT improves random access) | No external fragmentation; easy growth | Slow direct access; pointer overhead |
| **Indexed** | An **index block** holds pointers to all data blocks | Fast direct access; no external fragmentation | Index block overhead |

### UNIX I-Node (Index Node)
Stores file metadata (permissions, size, timestamps) and pointers: typically **12 direct pointers**, **1 single-indirect**, **1 double-indirect**, and **1 triple-indirect** pointer — supporting both tiny and multi-gigabyte files efficiently.

### Free-Space Management
1. **Bit Vector (Bitmap):** 1 bit per block (`1` = free, `0` = allocated). Easy to find contiguous blocks.
2. **Linked List:** Links all free blocks together (no wasted space, slow traversal).
3. **Grouping / Counting:** Store addresses of $n$ free blocks in the first free block (or `(start_block, count)` pairs).

---

## 3. Disk Structure & Disk Scheduling
A magnetic disk consists of **platters, tracks, sectors, and cylinders**.  
Total Disk Access Time $= \text{Seek Time} + \text{Rotational Latency} + \text{Transfer Time}$.  
**Seek time** (moving the read/write head to the target cylinder) dominates, so disk scheduling minimizes total head movement.

![Disk Scheduling Comparison](./images/m5_disk_scheduling_comparison.png)

### Disk Scheduling Algorithms (Queue: `98, 183, 37, 122, 14, 124, 65, 67`, Head at `53`, Cylinders `0–199`)

| Algorithm | Behavior | Total Head Movement |
| :--- | :--- | :---: |
| **FCFS** | Serves requests in arrival order (`53→98→183→37→122→14→124→65→67`) | **640 cylinders** |
| **SSTF** | Shortest Seek Time First (`53→65→67→37→14→98→122→124→183`) | **236 cylinders** |
| **SCAN (Elevator)** | Moves to one end (`0`), then reverses (`53→37→14→0→65→67→98→122→124→183`) | **236 cylinders** |
| **C-SCAN** | Moves to `199`, jumps to `0` without serving, continues (`53→65→...→183→199→0→14→37`) | **382 cylinders** (more uniform wait time) |
| **C-LOOK** | Like C-SCAN, but reverses at the last request (`183→14→37`) instead of `199/0` | **322 cylinders** |

### Disk Formatting, Boot-Block & Bad Blocks
- **Low-Level (Physical) Formatting:** Divides disk into sectors with headers/trailers/ECC.
- **Boot Block:** Contains the bootstrap loader (MBR/GPT) to load the OS kernel on startup.
- **Bad Blocks:** Defective sectors mapped out during formatting or replaced via **sector sparing** (forwarding to spare sectors).

---

## Quick Revision Checklist
- [ ] Compare Contiguous, Linked, and Indexed file allocation and explain UNIX I-Nodes.
- [ ] Calculate total cylinder head movement for FCFS, SSTF, SCAN, C-SCAN, and C-LOOK.
