# 0.00 — What Is Memory

## The Problem This File Solves

You have written programs. You have declared variables. You have probably never asked: when I write `int x = 42;`, where does the `42` go? What does "goes there" even mean physically?

This file answers that question at the level of hardware, and then introduces the mental model that the rest of this series is built on.

---

## RAM Is Hardware, Not a Concept

Random-Access Memory (RAM) is a physical chip soldered to your computer's motherboard. Open the case of a desktop machine and you can pick it up. It is made of millions to billions of tiny circuits called **memory cells**. Each cell can hold one of two electrical states:

- A low voltage (call it ~0 volts)
- A high voltage (call it ~1 volt, though exact values depend on the technology)

That is the whole story at the bottom. A memory cell is a device that holds a voltage. The voltage is either low or high. There is no third option built into the hardware.

A single cell's state is called a **bit**. The mapping is by convention:

```
voltage low   →   bit value 0
voltage high  →   bit value 1
```

The hardware does not store the digit `0` or the digit `1`. It stores a voltage. Programs read that voltage out and interpret it as the symbol `0` or `1`. The interpretation lives in your head and in software; the voltage lives in the cell.

### Why Two States, Not Ten

A natural beginner question: why don't computers use ten voltage levels and store decimal digits directly?

You can build such a circuit. The problem is reliability. To reliably distinguish ten voltage levels, the boundaries between them must be precise, and the circuit must reject electrical noise that would push a level across a boundary. Two levels — clearly low and clearly high, with a forbidden gap between them — are stable across temperature, manufacturing variation, and noise.

This is an engineering choice, not a mathematical necessity. Early experimental computers tried other bases (ternary, decimal). Binary won because two-state circuits scale better. Every layer of abstraction above the cell inherits this choice: numbers, characters, instructions — all eventually become bit patterns.

---

## Bits, Bytes, and Addresses

A single bit is rarely useful on its own. The hardware groups eight bits into a **byte**. A byte is the smallest unit of memory the CPU can read or write in a single operation. You cannot ask the hardware to "read me bit 3 of cell 47" — the bus does not work that way. You ask for byte 47; you receive 8 bits.

Each byte in RAM has an **address**: a unique non-negative integer that identifies it. Think of RAM as a gigantic one-dimensional array of bytes:

```
Address     Byte contents
---------   -------------
0           ????????   (some 8 bits)
1           ????????
2           ????????
3           ????????
...         ...
N-1         ????????
```

If your machine has 16 GB of RAM, then `N` is approximately 16 × 2^30 ≈ 1.7 × 10^10. There are that many bytes, each at its own numbered location. The address is not stored in the byte; it is the position. The same way `arr[5]` does not store the number 5 — it lives at index 5.

> **[WHAT BEGINNERS ASSUME]**
>
> "Variables are named boxes the computer keeps track of. When I write `int x`, the computer creates a box called `x` and remembers the name."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> The name `x` exists only in your source code and in the compiler. After the program is compiled, the name is gone. What remains in the running program is an address — a number — that identifies the byte (or bytes) where `x`'s value is stored. When your code reads `x`, the machine code reads bytes from that address. The compiler is a translator from "names humans wrote" to "addresses the CPU uses."

---

## RAM vs Storage

RAM is not the only place data lives. Two physical categories matter:

| Property        | RAM                        | Storage (SSD/HDD)             |
|-----------------|----------------------------|-------------------------------|
| Persistence     | Volatile (loses content when power is off) | Non-volatile (keeps content) |
| Access time     | ~100 nanoseconds            | ~50,000 ns (SSD) to ~10,000,000 ns (HDD) |
| Capacity        | Gigabytes                   | Terabytes                     |
| Random access   | Yes, uniform cost           | Yes for SSD, no for HDD (seek time) |
| CPU can use directly | Yes                    | No — must be loaded into RAM first |

When you double-click a program, the operating system copies its bytes from storage into RAM. The CPU then runs the program from RAM. The program may read and write more bytes in RAM as it runs. When you save a file, bytes go from RAM back to storage.

For the rest of this series, "memory" means RAM. Storage is mentioned only when the distinction matters.

---

## The CPU's Relationship With RAM

The CPU is a separate physical chip. It does not "live in" RAM. It contains a small number of named cells called **registers** (typically 16 general-purpose registers on x86-64, each holding 8 bytes). Registers are inside the CPU silicon — they are not RAM.

The CPU's instruction set is built around three primitive operations:

1. **Load**: copy bytes from a given address in RAM into a register.
2. **Operate**: perform arithmetic, logic, or comparison on register contents. Produce a result in a register.
3. **Store**: copy bytes from a register back to a given address in RAM.

That is essentially the entire architecture. Every program — every variable assignment, every loop, every function call — decomposes into sequences of loads, operations, and stores.

The CPU cannot add two values that live in RAM directly. The instruction set has no "add the byte at address X to the byte at address Y" form. To add them, you must:

1. Load the byte at X into a register.
2. Load the byte at Y into another register.
3. Execute the add instruction on those two registers.
4. Store the result somewhere (back to RAM, or leave it in a register if you'll use it again).

This is called a **load–store architecture**. It is not universal — older CISC machines (and even modern x86) have instructions that look like they operate on memory directly, but internally the CPU still performs a load, an operation, and a store. The abstraction is identical.

### Cache, Briefly

A note to prevent confusion. Modern CPUs do not actually go all the way to RAM on every load. They have a hierarchy of **caches** (L1, L2, L3) — small, fast memory regions on or near the CPU silicon. When you load an address, the CPU checks if it is already in cache, and if so, uses the cached copy. When you store, the CPU may write to the cache and only later push the change back to RAM.

The cache is invisible to the program. Caches do not change addresses or byte values; they only change *speed*. For the conceptual model used in this series, you can ignore cache entirely. The only correct mental model is: every load comes from RAM at the given address, every store goes to RAM at the given address. The cache is an optimization the hardware applies behind your back.

Cache will not be discussed again until it becomes relevant to performance analysis.

---

## Worked Example: `int x = 42;`

Consider this single line of C, compiled and running on a 64-bit x86 Linux machine.

```c
int x = 42;
```

When the program reaches this statement:

1. The compiler has decided where `x` lives. For a local variable, this is some address inside the current function's **stack frame** (Stage 7). Call it address `0x7ffeb3a4c1d4`. The exact address depends on runtime state, so treat it as symbolic. What matters is that an address was chosen.

2. The compiler decided how many bytes `x` occupies. An `int` on x86-64 Linux is 4 bytes (32 bits). So `x` occupies four consecutive byte addresses: `0x7ffeb3a4c1d4`, `0x7ffeb3a4c1d5`, `0x7ffeb3a4c1d6`, `0x7ffeb3a4c1d7`.

3. The compiled instruction is roughly: store the 32-bit value `42` at address `0x7ffeb3a4c1d4`.

4. After the store, those four bytes contain:

```
Address          Byte (hex)   Byte (decimal)
0x7ffeb3a4c1d4   0x2A         42
0x7ffeb3a4c1d5   0x00         0
0x7ffeb3a4c1d6   0x00         0
0x7ffeb3a4c1d7   0x00         0
```

The decimal value `42` is `0x2A` in hex (we will derive this in `03-hexadecimal.md`). The remaining three bytes are zero because `42` fits in 8 bits with the upper 24 bits unused.

Notice the byte *order*: the low-order byte (`0x2A`) is at the *lowest* address. This is called **little-endian** byte ordering. x86-64 is little-endian. Other architectures (some network protocols, some embedded systems) are big-endian, where the high-order byte comes first. We will derive this in detail in Stage 1; for now, accept that the bytes are stored low-to-high on this machine.

After the assignment, the name `x` no longer exists in the machine code. There is only "the four bytes starting at `0x7ffeb3a4c1d4`." Every later use of `x` in your code became a load from (or store to) that address.

---

## The Thesis of This Series

Three claims, each will be reinforced in every later file:

> **Everything in a program is bytes in RAM.** There are no strings, integers, floats, structs, or pointers at the hardware level. There are only sequences of bits grouped into bytes, stored at numbered addresses. Types are interpretations your program imposes on those bytes. The hardware does not know or care.

> **Memory is flat.** The address space is one giant array of bytes. Every variable, every function, every allocation lives at some address in this array. There are no compartments enforced by the hardware — only conventions enforced by the operating system and the compiler.

> **The CPU does not know what a variable is.** It only knows: load from an address, operate on register values, store to an address, and (for instructions) jump to an address and execute the bytes there as instructions.

If you keep these three claims in mind through every later file, the rest of the series will not surprise you.

---

## Exercises

Produce a written or drawn artifact for each. Do not skip — these exercises are calibration checks that you have built the model, not just read about it.

**Exercise 0.0.1** — On graph paper or in plain text, draw an 8-byte memory region starting at address `0x1000`. Label each row with its address and leave the byte contents blank. Now place the 32-bit integer `42` at address `0x1004` on a little-endian machine. Fill in the four bytes that store it and leave the others blank. Indicate which byte is the low-order byte.

**Exercise 0.0.2** — Suppose a CPU has only three instructions: LOAD, ADD, STORE. Describe in plain English the sequence of operations the CPU must perform to compute `c = a + b` where `a`, `b`, and `c` are three variables in RAM. Be explicit about which register holds what at each step. Do not skip any load or store.

**Exercise 0.0.3** — A machine has 4 GB of RAM. What is the address of the *last* byte? Express your answer in both decimal and hex. (Hint: 4 GB = 4 × 2^30 bytes. The first byte is at address 0.) You will use this kind of arithmetic constantly in later stages.

---

Next: `01-bits-and-binary.md` — what a bit really is mathematically, why binary is positional notation, and the conversion rules between binary and decimal you will need to do mechanically by the end of Stage 1.
