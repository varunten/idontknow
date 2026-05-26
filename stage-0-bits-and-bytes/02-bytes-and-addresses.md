# 0.02 — Bytes and Addresses

## The Problem This File Solves

You can now convert bits to numbers and back. But hardware does not work in bits — it works in **bytes**. This file explains why, what an address is precisely, and how big the address space is on the machines you actually use.

By the end of this file, you must be able to answer: "If a pointer is 64 bits, what is the largest address it can hold?" without hesitation, and explain why the actual answer your operating system uses is smaller.

---

## A Byte Is Eight Bits

A **byte** is 8 bits grouped together and treated as a single unit. The hardware reads memory in byte-sized chunks (or larger — 2 bytes, 4 bytes, 8 bytes — but never less). You cannot ask the CPU "give me bit 3 of the byte at address 100." You ask for the whole byte and use bitwise operations (Stage 1) to isolate the bit you want.

A byte holds one of 2⁸ = **256** distinct values. As an unsigned integer, this is the range 0 through 255.

### Why 8?

There is no physical or mathematical reason a byte must be 8 bits. Early machines used 4-bit bytes (called "nibbles" today), 6-bit bytes, 7-bit bytes, and 9-bit bytes. The IBM System/360 (1964) standardized on 8-bit bytes, the early microprocessors followed, and 8-bit bytes became the universal de-facto unit.

The C standard does not require a byte to be 8 bits — it says `CHAR_BIT >= 8`. In practice, every system you will encounter has `CHAR_BIT == 8`. The exotic exceptions (some DSP chips with 16-bit or 32-bit "bytes") are rare enough that this series assumes 8-bit bytes throughout. If you ever encounter a 16-bit-byte system, you will be told explicitly.

Three convenient consequences of choosing 8:

1. **8 = 2³**, so 8 bits map cleanly to 2 hex digits (each hex digit is 4 bits — see `03-hexadecimal.md`).
2. **256 distinct values** is enough to encode the ASCII character set (which only needs 128) and the extended ASCII / Latin-1 sets (which use the upper 128).
3. **8 bits is a power of 2**, which simplifies multi-byte arithmetic and alignment (Stage 6).

The choice of 8 was historical; the engineering benefits of staying with 8 are real.

---

## An Address Is a Number

Every byte in RAM has an **address** — a non-negative integer that identifies its position. If you have N bytes of RAM, the addresses are `0, 1, 2, ..., N-1`. The address is the position; the byte at that position holds 8 bits of data.

A useful mental image: RAM as an enormous array of bytes, indexed from 0.

```
            Memory
            ┌───────────────┐
Address 0   │   01010101    │  ← 8 bits at address 0
            ├───────────────┤
Address 1   │   11110000    │
            ├───────────────┤
Address 2   │   00000000    │
            ├───────────────┤
Address 3   │   00101010    │
            ├───────────────┤
   ...      │     ...       │
            ├───────────────┤
Address N-1 │   ????????    │
            └───────────────┘
```

In C, you would write this array's type as `unsigned char memory[N]`. That is exactly what RAM looks like to a program. The data type at each position is "one byte"; the address type is "an integer large enough to count up to N-1."

### The Address Is Not Stored in the Byte

The address is not part of the byte's content. It is the *position*. The byte at address 47 contains some 8 bits of data; the number 47 is not stored anywhere — it is implicit in where the byte sits.

When you write `int *p = &x` and later `*p`, the variable `p` contains an address as its *value* — but the address `p` refers to is the position of `x`'s bytes, not data stored alongside those bytes. The address space is a flat indexed array, and pointers (Stage 4) are just integers used as indexes into it.

---

## The Address Space

The **address space** is the set of all possible addresses on a system. Its size is determined by how many bits an address contains, which is determined by the CPU's pointer width.

- **32-bit system**: addresses are 32 bits wide. Address space size: 2³² bytes = 4,294,967,296 bytes ≈ 4 GB.
- **64-bit system**: addresses are 64 bits wide. Address space size: 2⁶⁴ bytes ≈ 1.8 × 10¹⁹ bytes ≈ 16 exabytes.

This is why 32-bit operating systems could not directly address more than 4 GB of memory: there were no more addresses available. The transition to 64-bit was driven by RAM growth pushing past 4 GB in the mid-2000s.

### Usable Address Space Is Smaller

Here is a subtlety worth stating clearly: on real 64-bit hardware, the *theoretical* address space is 2⁶⁴, but the *usable* address space is much smaller. Current x86-64 processors implement only 48 bits of virtual address (some recent chips have 57 bits with optional extensions). The high 16 bits of every pointer are required to be a sign-extension of bit 47 — addresses with arbitrary high bits are illegal and trigger a fault.

So on x86-64 Linux:

```
Theoretical:  2⁶⁴ = 18,446,744,073,709,551,616 addresses
Practical:    2⁴⁸ = 281,474,976,710,656 addresses ≈ 256 TB
```

Of that 256 TB, the operating system claims roughly half for kernel space, leaving ~128 TB available to user programs. This is more than any user program will ever need; the limit is not currently a practical problem. But it means **a 64-bit pointer is 64 bits wide but only 48 of those bits are meaningful** on current hardware. The other 16 are wasted (or, in some architectures, repurposed for pointer tagging by the OS).

> **[IMPLEMENTATION DEFINED]**
>
> The size of a pointer and the number of meaningful address bits depend on the CPU architecture and operating system. x86-64 Linux: 64-bit pointers, 48 meaningful bits. ARM64 Linux: 64-bit pointers, 48 or 52 meaningful bits depending on configuration. 32-bit ARM Linux: 32-bit pointers, all 32 meaningful. The C standard does not specify any of this — it only requires that `sizeof(void *)` is consistent within a single program. Cross-platform code must never assume a specific pointer size.

---

## Common Memory Sizes in Powers of 2

You will see these constants everywhere. Memorize them, because they appear in error messages, configuration files, and system limits without explanation.

| Term      | Bytes        | Power of 2 | Notes                    |
|-----------|--------------|------------|--------------------------|
| 1 KiB     | 1,024        | 2¹⁰        | "Kibibyte" — the binary thousand |
| 1 MiB     | 1,048,576    | 2²⁰        | "Mebibyte"               |
| 1 GiB     | 1,073,741,824| 2³⁰        | "Gibibyte"               |
| 1 TiB     | 2⁴⁰          | 2⁴⁰        | "Tebibyte"               |

The decimal-prefixed terms (KB, MB, GB) technically refer to powers of 10 (1 KB = 1000 bytes), but in everyday usage they are routinely used for the binary versions. Storage manufacturers advertise in decimal (a "1 TB" SSD has 10¹² bytes, ~9.3% less than 2⁴⁰ bytes). RAM is always sold in binary multiples. This series uses KB/MB/GB to mean the binary versions unless explicitly noted.

---

## Worked Example: How Far Apart Are Two Variables?

You have two `int` variables (4 bytes each) at addresses `0x7ffe0040` and `0x7ffe0050`. How many bytes apart are they? How many `int`s would fit between them?

```
0x7ffe0050 - 0x7ffe0040 = 0x10 = 16 (decimal)
```

They are 16 bytes apart. Between them (not counting the first variable's bytes), there is room for `16 / 4 = 4` ints (the gap of 16 bytes, divided by the 4 bytes each int occupies). Or, counting from one variable's start to the other's start: there are 4 int-slots, where slot 0 starts at `0x7ffe0040` and the second variable starts at slot 4 (`0x7ffe0040 + 4*4 = 0x7ffe0050`).

This kind of byte/element arithmetic is the foundation of pointer arithmetic (Stage 5).

---

## What This Buys You

After this file:

- "Memory" is concretely an array of bytes indexed by addresses.
- An address is a non-negative integer whose width is determined by the architecture.
- A 64-bit machine has 64-bit pointers but only ~48 bits of usable address — the rest is mandated to be a specific pattern.
- KiB / MiB / GiB are not arbitrary marketing units; they are powers of 1024 = 2¹⁰.

These are facts you should be able to recall without checking a reference.

---

## Exercises

**Exercise 0.2.1** — Draw a 16-byte memory diagram starting at address `0x2000`. Label each row with its address (in decimal *and* hex — you may use the next file's hex tables if you wish). Now place four 4-byte `int` values at addresses `0x2000`, `0x2004`, `0x2008`, and `0x200C`. For each int, write which bytes it occupies.

**Exercise 0.2.2** — A 32-bit system uses 32-bit pointers. How many bytes can it address? Compute by hand: 2³² in decimal. Compare your answer to the value of `UINT32_MAX` (look this up; you should know it by the end of Stage 1).

**Exercise 0.2.3** — An embedded microcontroller has a 16-bit address bus and 8-bit bytes. What is its address space size in bytes? How many bits would you need in a pointer to address every byte?

**Exercise 0.2.4** — Two pointers to `int` on a 64-bit Linux system contain the values `0x00007fff12340000` and `0x00007fff12340040`. They are pointers to the same array. How many `int` elements apart are these two pointers? (Assume `sizeof(int) == 4`.)

**Exercise 0.2.5** — Explain in one paragraph, in your own words, why the address space of x86-64 is only 2⁴⁸ even though pointers are 64 bits. What enforces the rule? What happens if you store an arbitrary 64-bit value in a pointer and try to dereference it?

---

Next: `03-hexadecimal.md` — why programmers write addresses and byte values in hex, the conversion rules between hex/binary/decimal, and the `0x` notation.
