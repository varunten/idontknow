# 3.02 — Pages and the MMU

## The Problem This File Solves

Virtual memory translates virtual addresses to physical addresses. But the translation is not per-byte — that would require a table mapping every single byte to its physical location, which is impossible. The translation is per-**page**: fixed-size chunks of memory (typically 4 KB) that are mapped as a unit. This file explains pages, the Memory Management Unit (MMU) that performs the translation, and the TLB (Translation Lookaside Buffer) that caches recent translations.

---

## What a Page Is

A **page** is a fixed-size chunk of virtual memory whose translation to physical memory is described by a single page-table entry. On x86-64 Linux, the default page size is **4 KB (4,096 bytes)**.

Pages partition the address space. Virtual address `0x12345000` to `0x12345FFF` (4,096 bytes) is one page; the next page starts at `0x12346000`. The address `0x12345ABC` is byte `0xABC = 2748` *within* the page starting at `0x12345000`.

Every virtual address decomposes into two parts:

```
0x12345ABC
= 0x12345        (the virtual page number — high bits)
  0x000ABC       (the offset within the page — low 12 bits)
```

For 4-KB pages, the offset is 12 bits (since `2^12 = 4096`). For 64-bit virtual addresses on x86-64 (48 meaningful bits), the page number is the high 36 bits.

---

## Pages Are the Unit of Translation

The page table maps **virtual page numbers** to **physical page numbers** (called **physical frames** or just **frames**). For each virtual page, the table stores:

- The physical frame number it maps to.
- Permission bits (read, write, execute, user-vs-kernel).
- "Present" bit (is this page actually in RAM?).
- "Dirty" bit (has it been written to since the OS last cleared the bit?).
- "Accessed" bit (has it been read recently?).
- A few other architecture-specific flags.

To translate a virtual address:

1. Extract the virtual page number (high 36 bits on x86-64 with 4-KB pages).
2. Look up the corresponding physical frame number in the page table.
3. Construct the physical address: physical frame number + offset within page.

For example: virtual address `0x12345ABC` decomposes to virtual page `0x12345` and offset `0xABC`. If the page table maps `0x12345` to physical frame `0xF8C2A`, the physical address is `0xF8C2AABC`.

The offset is unchanged by translation — only the page-frame number changes. So the byte at offset 0xABC within the virtual page goes to the same offset in the physical frame.

---

## Why Pages and Not Bytes

If translation were per-byte, the page table would need 2^48 entries on x86-64 — one per addressable byte. Each entry would be ~8 bytes, so the page table itself would be 2^51 bytes = 2,048 TB. Impossible.

With 4-KB pages, the table needs only 2^36 entries: ~64 billion. Still huge, but manageable. And the multi-level structure (next section) makes most of the table absent for sparse address spaces.

The cost of page-sized granularity is **internal fragmentation**: if you need 100 bytes of memory, the OS still allocates a full 4-KB page (when it must back the memory with physical RAM). For most programs, this overhead is small in aggregate.

---

## The Page Table (Briefly)

The page table is a **multi-level tree**. On x86-64 with 4-KB pages and 48-bit addresses, it has 4 levels:

```
Virtual address bits: [47..39] [38..30] [29..21] [20..12] [11..0]
                       L4 idx   L3 idx   L2 idx   L1 idx   offset
```

Each of the 4 indexed levels is a table of 512 entries (each entry 8 bytes, so each level is exactly one 4-KB page). The L4 table's entries point to L3 tables; L3 entries point to L2 tables; L2 entries point to L1 tables; L1 entries point to physical frames.

The CPU's CR3 register holds the physical address of the L4 table for the current process. To translate an address, the MMU starts at L4 and walks down 4 levels, indexing each table with the appropriate bits of the virtual address.

This is a **page walk**. Each step is a memory access. A naive page walk takes 4 memory accesses, plus the final access to the actual data — 5 RAM accesses per memory operation. That would be devastating.

The TLB exists to avoid this.

---

## The TLB: Cache of Translations

The **Translation Lookaside Buffer (TLB)** is a small, specialized cache built into the CPU. It stores recent virtual-to-physical translations. When the CPU translates an address:

1. **TLB hit**: the translation is in the TLB. Used directly — no page-table access needed. Takes ~1 cycle.
2. **TLB miss**: the translation is not in the TLB. The MMU performs the page walk (~50 cycles), then inserts the result into the TLB so the next access to a nearby address is faster.

A typical TLB has 64–512 entries. Each entry covers one page (4 KB). So a fully-populated TLB covers `512 × 4 KB = 2 MB` of memory.

**Implication for performance**: if your program's working set fits in 2 MB, TLB misses are rare. If it spans much more (and you access pages randomly), every memory access can become a TLB miss with a page walk, multiplying memory cost by ~50×.

This is one reason **memory access patterns matter for performance**. Sequential access (stride 1) hits the TLB and cache well. Random access over a large region can stress both.

---

## Page Faults

When the MMU looks up a page-table entry and finds the "present" bit clear (the page is not in physical RAM), it raises a **page fault**. This is a CPU exception — the running program is paused, control transfers to the OS, and the OS examines the situation.

Possible causes:

1. **The page is in swap on disk.** OS reads the page from disk into a free physical frame, updates the page table, resumes the program.
2. **The page is in a memory-mapped file.** OS reads from the file as needed.
3. **Demand-allocated page.** The page was reserved (e.g., by `malloc`) but never physically allocated. OS allocates a zero-filled physical frame, maps it, resumes.
4. **Copy-on-write page.** The page is shared with another process and was marked read-only. OS allocates a new frame, copies, maps as writable, resumes.
5. **No mapping at all.** The address is not valid. OS sends `SIGSEGV` to the process.

Most page faults (1–4) are **minor faults**: they are handled by the OS and resume the program. Only case 5 (no mapping) is a **major fault** that causes a crash.

The `getrusage` system call on Linux returns counts of minor and major faults for a process — useful for diagnosing memory-pressure issues.

---

## Page Sizes Other Than 4 KB

Modern CPUs support **huge pages** (or **superpages**): pages larger than 4 KB. On x86-64:

- **4 KB pages**: the default.
- **2 MB pages**: "large pages" — 512× the default. Reduce TLB pressure for large allocations.
- **1 GB pages**: "huge pages" — 262,144× the default. Used by database servers and HPC applications.

Larger pages have a single TLB entry covering more memory. A program working on a 1 GB dataset with 4-KB pages needs 262,144 TLB entries to cover its data; with 1-GB pages, just one entry. The benefit is significant for memory-bound workloads.

The cost: larger pages waste more memory due to internal fragmentation. An application that allocates a small structure on a huge page wastes most of the page.

Most programs use 4-KB pages by default. Specialized applications opt into huge pages explicitly with `madvise(MADV_HUGEPAGE)` or by allocating from a "huge page" filesystem.

---

## Permissions per Page

Each page-table entry has permission bits. The MMU checks these on every access:

- **R**: readable.
- **W**: writable.
- **X**: executable (can the CPU fetch instructions from this page?).
- **U**: user-accessible (vs kernel-only).

Mismatches cause a fault. Writing to a read-only page (text segment, copy-on-write page, mapped file with `PROT_READ` only) faults. Executing code in a non-executable region (data, heap, stack) faults. This is **non-executable stack** (NX bit on x86-64), the hardware feature that prevents code injection attacks where an attacker writes shellcode to the stack and tries to jump to it.

The OS sets these permissions when creating mappings. The text segment is mapped R-X (read/execute, no write). The data segment is mapped RW (no execute). The stack is mapped RW (no execute, with the NX bit). A program that overflows a buffer to overwrite the return address can no longer execute attacker-supplied code from the stack — modern attacks use ROP (return-oriented programming) to chain together existing executable bytes instead.

---

## Multi-Page Allocations

When you `malloc(1 MB)`, the allocator may:

- If it has 1 MB of free space in its existing arena: return it without touching the OS.
- Otherwise: call `mmap` (or `sbrk`) for new pages from the OS. The OS reserves a 1-MB range of virtual addresses, decides not to physically back any of it yet (lazy allocation), and returns. The first time your program writes to a page in that range, the OS lazily allocates a physical frame.

So `malloc(1 MB)` is fast, but the first write to each page may incur a minor fault. Programs that need predictable timing pre-touch their working set at startup.

---

## Exercises

**Exercise 3.2.1** — A program has a virtual address `0xABCDEF1234`. With 4-KB pages, what is the virtual page number? What is the offset within the page?

**Exercise 3.2.2** — Suppose a CPU has a TLB with 64 entries covering 4-KB pages each. How many bytes of memory can the TLB cover at maximum?

**Exercise 3.2.3** — A program iterates over a 1-GB array sequentially. Estimate how many TLB misses it incurs (using 4-KB pages). Now suppose it iterates over the same array in random order. Estimate again. Comment on the performance difference.

**Exercise 3.2.4** — A program calls `mmap(NULL, 1024 * 1024 * 1024, ...)`. The call returns almost immediately. The program then writes to one byte in each 4-KB page of the mapping. Estimate the total wall-clock time, assuming page faults take ~1 microsecond each. (Hint: there are 1024×1024×1024 / 4096 = 262,144 pages.)

**Exercise 3.2.5** — Why is the text segment of a program mapped with the R-X-no-W permissions instead of just RWX? Speculate on the security and stability benefits.

---

Next: `03-address-space-layout.md` — the concrete layout of a 64-bit Linux process's address space.
