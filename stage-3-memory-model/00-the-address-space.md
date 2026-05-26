# 3.00 — The Address Space

## The Problem This File Solves

You have seen "address" referenced repeatedly: an address is a number that identifies a byte. But where do these numbers come from? Why does your program's `&x` produce `0x7ffe...` rather than something close to 0? Why can two programs running simultaneously both have a variable at address `0x7ffe1234abcd`? This file establishes the concept of an **address space** and sets up the rest of Stage 3.

---

## A Process Has Its Own Private Address Space

Every running program — every **process** — has its own private address space. This is a per-process flat array of bytes, indexed from `0` to `2^N - 1`, where N is the system's pointer width (64 on x86-64).

When your code says `int *p = &x`, the value stored in `p` is an address in **this process's address space**, not a physical RAM address. Two processes can both have a variable at address `0x7ffe1234abcd`, and those addresses refer to entirely different bytes. The operating system, with help from the CPU's Memory Management Unit (MMU), keeps each process's address space isolated.

This is **virtual memory**. The address your program sees (the **virtual address**) is translated by hardware to a **physical address** in the RAM chip. We will cover the mechanism in `01-virtual-memory.md`. For now, accept the model: each process gets a private 64-bit-indexed array of bytes, even though the machine has nowhere near 2^64 bytes of physical RAM.

---

## How Big Is The Address Space?

In theory, a 64-bit process has a 64-bit address space: `2^64 ≈ 1.8 × 10^19` bytes. That is ten orders of magnitude more than any RAM chip has ever held.

In practice, current x86-64 CPUs implement only 48 bits of address (or 57 bits with recent CPU extensions). The high 16 bits of every pointer must equal bit 47 — they are the sign extension. So the usable address space is:

- **`2^48 ≈ 281 TB`** in total.
- Half is conventionally reserved for the operating system kernel.
- **~128 TB** is available to the user program.

This is far more address space than any user program will ever consume. But the limit *is* enforced by the hardware: if you put garbage in the high bits of a pointer and try to dereference it, the CPU traps.

> **[IMPLEMENTATION DEFINED]**
>
> The address space size depends on the CPU and operating system. x86-64 Linux: 48-bit canonical addresses, ~128 TB user. ARM64 Linux: 48-bit by default, optionally 52-bit. 32-bit systems: 32-bit addresses, 4 GB total. Pointer size in C (`sizeof(void *)`) reflects the pointer width but not the meaningful address range.

---

## The Layout: Regions Within the Address Space

The address space is flat — the hardware sees only one giant array of bytes. But the operating system imposes structure on it for any given process. A typical 64-bit Linux process address space:

```
                       (high addresses)
0xFFFFFFFFFFFFFFFF  ┌──────────────────────────┐
                    │       Kernel space       │
                    │   (off-limits to user    │
                    │      processes)          │
0xFFFF800000000000  ├──────────────────────────┤
                    │       (forbidden gap)    │
                    │ Canonical address rule:  │
                    │ bits 63..48 must be      │
                    │ sign-extended from bit 47│
0x00007FFFFFFFFFFF  ├──────────────────────────┤
                    │                          │
                    │       Stack              │  ← grows downward
                    │                          │
                    │       ↓                  │
                    │                          │
                    │  (large unused middle)   │
                    │                          │
                    │       ↑                  │
                    │       Memory-mapped      │  ← libraries, files, mmap'd regions
                    │       regions            │
                    │                          │
                    │       ↑                  │
                    │       Heap               │  ← grows upward
                    │                          │
                    ├──────────────────────────┤
                    │   BSS (uninit globals)   │
                    │   Data (init globals)    │
                    │   Text (code, read-only) │
                    ├──────────────────────────┤
0x0000000000400000  │   (null guard region;    │
                    │    dereferencing here    │
                    │    causes segfault)      │
0x0000000000000000  └──────────────────────────┘
                       (low addresses)
```

The exact addresses vary by Linux distribution, kernel version, and ASLR (Address Space Layout Randomization, which randomizes the base addresses of each region). But the structure is the same:

- **Low addresses**: code and globals.
- **Middle**: heap (growing upward), shared libraries, memory-mapped files.
- **High addresses**: stack (growing downward).
- **Kernel**: above user space, accessible only via system calls.
- **Null guard**: the bottom page is unmapped, so dereferencing `NULL` (`(void *)0`) faults.

We cover the segments in detail in `03-address-space-layout.md` and `04-segments-...`.

---

## Why Per-Process Address Spaces?

Three reasons:

### 1. Isolation

Without per-process address spaces, two programs running simultaneously could read and overwrite each other's memory. Any program could corrupt or read any other program. This is unacceptable for security and unacceptable for stability — a buggy program could crash the system.

With virtual memory, each process's pointers refer to its own address space. Process A's pointer `0x1000` and process B's pointer `0x1000` are translated to different physical RAM. A cannot access B's memory by guessing addresses.

### 2. Simplicity for Programs

Without virtual memory, every program would need to know which physical addresses were free and avoid the addresses other programs were using. The address `0x1000` would be the *same physical byte* regardless of which program executed, so program A and program B would have to coordinate or use program-specific address assignments.

Virtual memory eliminates this. Every program can pretend it has the entire address space to itself. The compiler can pick addresses for variables, code, and the heap without knowing anything about other programs.

### 3. More Address Space Than Physical RAM

A 64-bit virtual address space can contain ~128 TB of memory regions. A machine has, say, 32 GB of physical RAM. The OS can map a process's virtual addresses to physical RAM on demand — and even swap parts of the process to disk when RAM is full, faulting them back in when needed. Programs that "need" more memory than fits in RAM can run, slowly, by paging to disk.

In modern computing, the swap mechanism is rarely the active memory use — most programs fit in RAM. But the *option* exists, and the virtual-memory mechanism that supports it is the same one that supports isolation.

---

## What Bytes Live at What Address?

Within a process's address space, certain regions hold certain kinds of bytes:

- The **text segment** holds the compiled instructions of the program. The CPU's instruction pointer reads bytes here. The region is read-only and executable.
- The **data segment** holds global variables initialized with non-zero values. Read-write but not executable.
- The **BSS segment** holds global variables initialized to zero (or uninitialized — same thing, by C semantics). Same as data, but zero-filled by the kernel.
- The **heap** holds memory allocated with `malloc` and similar functions. Grows toward higher addresses.
- The **stack** holds function call frames and local variables. Grows toward lower addresses.
- **Memory-mapped regions** hold shared libraries (the C runtime, math library, etc.) and any files explicitly mapped with `mmap`.

We will visit each in detail.

The point for now: **the address tells you the type of memory**. A pointer with value `0x401234` is in the text segment, probably pointing at code. A pointer at `0x7fffabcdef00` is on the stack. A pointer at `0x55fa12345000` is on the heap. With practice, you will guess the segment from the address.

---

## The Address Space Is Not Static

The address space grows and shrinks during execution:

- The **stack** grows as functions are called and shrinks as they return.
- The **heap** grows as `malloc` requests more memory and (rarely) shrinks as memory is freed and the allocator returns pages to the OS.
- **Memory mappings** are created when shared libraries are loaded, when programs `mmap` files, and when threads are created.

The text and data segments are fixed in size after the program loads (modulo the dynamic loader for shared libraries).

This dynamism is invisible to your code most of the time. You call `malloc` and get a pointer; you call `free` and forget about it; the heap manages itself. But understanding that the address space is alive — that addresses come and go as the program runs — explains many phenomena: why two consecutive `malloc` calls might return adjacent or far-apart pointers, why a freed pointer might still appear valid for a while (it points to a region that hasn't been reused yet), why ASLR matters for security.

---

## Exercises

**Exercise 3.0.1** — Write a small C program that prints the address of:
- A global variable (initialized to a non-zero value).
- A global variable initialized to zero (or uninitialized).
- A local variable in `main`.
- A pointer returned by `malloc`.
- The address of `main` itself (`(void *)main`).

Compile and run the program twice. Compare the addresses across runs — what stays the same, what changes? (Hint: ASLR.)

**Exercise 3.0.2** — On Linux, run `cat /proc/self/maps` and study the output. Each line is one mapped region of your shell's address space. Identify: the text segment of the shell, the heap, the stack, at least one shared library.

**Exercise 3.0.3** — Why does dereferencing `NULL` always cause a crash on Linux? Explain in terms of the address space layout. (Hint: page 0 is unmapped.)

**Exercise 3.0.4** — Two simultaneously running processes can both have a variable at address `0x7ffeabcd1234`. Explain in 3 sentences why this does not cause a conflict.

**Exercise 3.0.5** — A program reads a pointer value `0x00007fff12340000` from a configuration file and tries to dereference it. The program crashes. Why? (Hint: the pointer is from a different process's address space.)

---

Next: `01-virtual-memory.md` — the mechanism that makes per-process address spaces possible.
