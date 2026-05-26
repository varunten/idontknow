# 3.01 — Virtual Memory

## The Problem This File Solves

Per-process address spaces require that each process's pointers refer to its own private memory. But there is only one physical RAM chip. How does the same address `0x1000` in two processes refer to different bytes? The answer is **virtual memory**: a hardware-assisted address translation mechanism that maps each process's virtual addresses to physical RAM (or to nothing, or to disk-backed pages). This file explains the model without yet getting into the page-table details.

---

## The Core Idea: Translation

Every memory access your program performs uses a **virtual address**. The CPU's Memory Management Unit (MMU), guided by tables that the operating system sets up, **translates** the virtual address to a **physical address** before the access reaches RAM.

```
Your code says: "load 4 bytes from address 0x7ffeabcd1234"
       │
       ▼
       CPU sends virtual address 0x7ffeabcd1234 to MMU
       │
       ▼
       MMU looks up the page table for this process
       Finds that virtual page 0x7ffeabcd1 maps to physical page 0x00038F4A2
       Computes physical address 0x00038F4A2234
       │
       ▼
       Memory bus accesses physical RAM at 0x00038F4A2234
```

The translation happens on every memory access. The cost is amortized by the **TLB** (Translation Lookaside Buffer), a small cache of recent translations, which we will cover in `02-pages-and-the-mmu.md`.

Three properties of this translation:

1. **Per-process**: each process has its own page table. Process A's virtual `0x1000` and process B's virtual `0x1000` can map to different physical addresses.
2. **Sparse**: most virtual addresses in a 64-bit process are unmapped. Only the regions in use (text, data, stack, heap, libraries) have mappings.
3. **Dynamic**: the OS can change mappings at any time. It can move a page to disk, then bring it back later at a different physical address. The virtual address your program uses stays the same; only the underlying physical mapping changes.

---

## What Virtual Memory Buys You

### Isolation

Process A cannot access process B's memory by guessing addresses. Process A's `0x1000` maps to physical page `0x55F`; process B's `0x1000` maps to physical page `0xA73`. They are separate; neither can "see" the other.

For two processes to share memory deliberately (e.g., for inter-process communication), they ask the OS to map the same physical pages into both their address spaces. This is what `shm_open` and `MAP_SHARED` do on POSIX systems.

### Simpler Programs

A compiler does not have to know about other programs. It picks addresses for symbols, code, and the heap based on the program's needs alone. The OS handles fitting it all into physical RAM.

### More Memory Than RAM (Swap)

When physical RAM is full, the OS can move pages to disk (the **swap area**). The virtual address still maps to "this page," but the page is on disk. When the program accesses it, the MMU faults (the page-table entry is marked "not present"), the OS catches the fault, reads the page from disk back to RAM, updates the page table, and resumes the program. The program is unaware — it just experiences a slow access.

This lets programs use more memory than the machine has RAM. Performance degrades dramatically when this happens (disk is millions of times slower than RAM), but the program runs.

In modern systems with abundant RAM, swap is rarely active during normal operation. It is still important to understand because some Linux servers do use swap, and the mechanism that enables swap is the same one that enables `mmap`-backed files and many other features.

### Lazy Allocation

When you `malloc(1 GB)`, the OS doesn't immediately allocate 1 GB of physical RAM. It allocates virtual address range — a range of virtual addresses with no physical backing yet. When your program first writes to a page in that range, the MMU faults, the OS allocates a physical page, maps it in, and resumes. Pages you never touch never get physical backing.

This is called **demand paging** or **lazy allocation**. It's why `malloc(1 TB)` on a machine with 16 GB of RAM "works" — until you actually try to write to most of it.

### Memory-Mapped Files

The OS can map a file into your address space with `mmap`. Reading the mapped region reads bytes from the file (the OS pages them in on demand); writing modifies the file. This is faster than `read`/`write` for many access patterns because the kernel doesn't have to copy bytes between buffers — the OS just maps the file's disk blocks into your address space and lets the MMU do the rest.

`mmap` is also used for shared libraries: when a program starts, the dynamic loader `mmap`s the shared libraries into the address space. Multiple processes sharing the same library all `mmap` it, and the kernel maps the same physical pages into each process. This is why running 100 instances of `bash` doesn't use 100× the memory — the code pages are shared.

---

## What Virtual Memory Costs

### Translation Overhead

Every memory access requires translation. Without the TLB, this would mean an extra memory access (to read the page table) for every load and store, doubling memory traffic. The TLB caches recent translations, but TLB misses are expensive (~50 cycles). Workloads with poor locality (random access patterns over large memory regions) can suffer from TLB pressure.

### Page Fault Latency

When the MMU finds a page-table entry marked "not present," it raises a **page fault**. The OS catches the fault, decides what to do, and resumes the program. If the page is in RAM (just not mapped yet — common in lazy allocation), this takes ~1 microsecond. If the page is on disk (swap or a memory-mapped file), it takes ~milliseconds. The program is paused for the duration.

For interactive workloads (UIs, real-time control), page faults are visible as stalls. Server workloads often pre-touch their working set at startup to avoid mid-operation faults.

### Fragmentation in the Virtual Address Space

Even though virtual address space is huge (~128 TB), it can become fragmented. After many `mmap` and `munmap` calls of varying sizes, the address space has gaps that may be too small for some allocations. This is rare in practice (because allocators batch their `mmap` calls), but it can matter for long-running processes with many distinct memory needs.

---

## How the OS Sets Up the Translation

The kernel maintains a **page table** for each process — a data structure that describes the mappings from virtual pages to physical pages. The exact format depends on the architecture; on x86-64, the page table is a 4-level (or 5-level) tree with each entry pointing to the next level.

When the OS schedules a process to run, it loads the page table's root address into the CPU's CR3 register (on x86). The MMU uses this register to find the right page table when translating addresses.

We will not need to know the exact page-table format. The high-level model is enough: there's a per-process table, the MMU consults it on every access, and the OS modifies it when allocating, deallocating, or moving pages.

We will look at pages and TLB in more detail in the next file.

---

## The "Many to One" and "One to Many" Mappings

Virtual memory enables flexible mappings between virtual and physical addresses:

- **One virtual page to one physical page** (the typical case): a normal allocation.
- **Many virtual pages to one physical page** (sharing): a shared library or `MAP_SHARED` segment is mapped into multiple processes' address spaces, all pointing to the same physical page.
- **One virtual page to no physical page** (unmapped): an address that has no backing. Accessing it causes a segfault.
- **One virtual page to a disk block** (swap or `mmap` file): the page is currently on disk; accessing it triggers a fault that pages it back in.

The same mechanism handles all these cases. The page-table entry has flags indicating "present in RAM," "swapped to disk," "copy-on-write," "executable," "read-only," and so on. The MMU consults these flags on every access.

---

## Copy-on-Write: A Worked Pattern

A useful illustration of the mechanism's flexibility. When you call `fork()` on Linux, the child process gets a copy of the parent's address space. A naive implementation would copy every byte of the parent's memory. Real `fork` is much smarter:

1. The kernel copies the parent's page table to the child's.
2. Every page is marked **read-only** in both page tables.
3. Both processes share the same physical pages.

When either process tries to write to a page, the MMU faults (the page is read-only). The kernel handles the fault by:

1. Allocating a new physical page.
2. Copying the old page's contents to the new one.
3. Mapping the new page into the *writing* process, marked read-write.
4. Resuming the program.

The other process still has the old page (also marked read-only at this point, but now the original physical page only has one user). Eventually, when both processes have written to all pages, all the copies have happened. But most processes only write to a small fraction of their pages, so the copy work is much less than copying everything upfront.

This is **copy-on-write** (COW). It is used for `fork`, `mmap` with `MAP_PRIVATE`, and many other situations. The mechanism is invisible to the program — it just sees a writable address space — but it lets the OS share physical memory until the moment it can't.

---

## A Note on Userspace Page Faults

The first time your program writes to a page from `malloc(1 GB)`, the page fault is a normal, expected event. The OS handles it in microseconds. Your code is unaware.

If your code accesses an address that has no mapping at all — `0x0` (null), or `0xCAFEBABE` (garbage in a pointer), or anywhere outside the valid regions — the OS sends your process the signal `SIGSEGV` (segmentation fault). The default handler crashes the process with the message "Segmentation fault."

The distinction matters: most page faults are handled silently. The dramatic "segfault" is the specific case where there is no valid mapping at all.

---

## Exercises

**Exercise 3.1.1** — On Linux, run `cat /proc/self/maps`. Each line is a virtual memory region. Identify, for at least one line, the start and end virtual addresses, the permissions (`rwxp`), and what the region contains.

**Exercise 3.1.2** — Two processes both have a variable at virtual address `0x7fffabcd0000`. Explain in one paragraph why this does not cause a conflict, referring to the role of the page table and the CR3 register.

**Exercise 3.1.3** — A program calls `malloc(1024 * 1024 * 1024)` (1 GB). Immediately after, only ~5 MB of physical RAM is used by the process. After looping over the allocation and touching one byte in each 4-KB page, RAM usage jumps to ~1 GB. Explain why, using the concept of demand paging.

**Exercise 3.1.4** — Read the man page for `mmap(2)`. Identify what each of the flags `MAP_PRIVATE`, `MAP_SHARED`, `MAP_ANONYMOUS` does. Predict what each produces in terms of virtual-to-physical mappings.

**Exercise 3.1.5** — A program runs for hours and gradually slows to a crawl. `top` shows the process at 100% CPU but mostly waiting on I/O. Memory usage is at 99% of RAM with swap fully utilized. What is happening, in terms of page faults?

---

Next: `02-pages-and-the-mmu.md` — the actual unit of virtual memory (the page) and the hardware that performs the translation.
