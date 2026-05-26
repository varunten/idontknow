# 0.04 — How CPUs Read Memory

## The Problem This File Solves

You now know what a byte is and how it gets an address. The next question: how does the CPU actually *use* a byte? When your program runs `x = y + z`, what happens electrically?

This file explains the **load–store model**: the small set of operations the CPU performs against RAM, the role of registers, and the existence of cache (briefly, so the word does not surprise you in later files). After this file, you have the complete substrate needed to build integer representation in Stage 1.

---

## Registers: A Small Set of Named Cells Inside the CPU

The CPU is a chip. Most of its silicon is dedicated to circuits that perform arithmetic, decode instructions, and manage memory access. A small portion of it is occupied by **registers**: a handful of named storage locations, each holding a small fixed number of bytes.

On x86-64, the CPU has 16 general-purpose registers, each 8 bytes (64 bits) wide. They have names like `rax`, `rbx`, `rcx`, `rdx`, `rsi`, `rdi`, `rbp`, `rsp`, and `r8` through `r15`. There are additional registers for floating-point and SIMD operations, plus special-purpose registers (the instruction pointer, flags register, segment registers), but for now think of the 16 general-purpose registers as the CPU's scratchpad.

```
            CPU
   ┌─────────────────────────┐
   │   ┌─────┐  ┌─────┐      │
   │   │ rax │  │ rbx │      │
   │   ├─────┤  ├─────┤      │
   │   │ rcx │  │ rdx │      │
   │   ├─────┤  ├─────┤      │     ← Registers: ~16 cells,
   │   │ rsi │  │ rdi │      │       each 8 bytes wide,
   │   ├─────┤  ├─────┤      │       inside the CPU silicon
   │   │ rsp │  │ rbp │      │
   │   ├─────┤  ├─────┤      │
   │   │ r8  │  │ r9  │      │
   │   ├─────┤  ├─────┤      │
   │   │ ... │  │ ... │      │
   │   └─────┘  └─────┘      │
   │                         │
   │   [Arithmetic unit]     │
   │   [Decoder]             │
   │   [Cache] ──────────────┼──┐
   └─────────────────────────┘  │
                                │  Memory bus
                                ▼
                            ┌───────────────┐
                            │      RAM      │
                            │ (billions of  │
                            │  bytes)       │
                            └───────────────┘
```

Registers are **fundamentally different from RAM**, even though both store bytes:

| Property            | Register                       | RAM                             |
|---------------------|--------------------------------|---------------------------------|
| Location            | Inside the CPU silicon          | Separate chip, connected by bus |
| Count               | ~16 general-purpose (on x86-64) | Billions of bytes               |
| Identifier          | A name like `rax`               | A numeric address               |
| Access time         | 1 cycle (~0.3 ns)               | ~100 ns (~300 cycles)           |
| Size                | 8 bytes each                    | Arbitrarily many bytes          |

Three orders of magnitude separate register and RAM access speed. This gap is the reason the entire load–store model exists.

---

## The Load–Store Model

The CPU's machine-code instruction set is built around three primitive operations:

1. **Load**: copy bytes from a given RAM address into a register.
2. **Operate**: perform arithmetic, logic, or comparison on register contents. Result lands in a register.
3. **Store**: copy bytes from a register to a given RAM address.

That's essentially the entire architecture. Everything else — function calls, control flow, system calls — composes from these primitives plus instructions to update the instruction pointer (which determines which bytes the CPU executes next).

### A Worked Example

Consider this C code:

```c
int x = 5;
int y = 7;
int z = x + y;
```

Assume the compiler has placed:
- `x` at RAM address `0x1000`
- `y` at RAM address `0x1004`
- `z` at RAM address `0x1008`

(Each `int` is 4 bytes, so they sit at addresses 4 apart.)

The compiled machine code (in informal pseudo-assembly) looks like:

```
LOAD  rax, [0x1000]      ; read 4 bytes at 0x1000 into rax. rax now holds 5.
LOAD  rbx, [0x1004]      ; read 4 bytes at 0x1004 into rbx. rbx now holds 7.
ADD   rax, rbx           ; rax := rax + rbx. rax now holds 12.
STORE [0x1008], rax      ; write 4 bytes from rax to address 0x1008.
```

Four instructions. Two loads, one arithmetic op, one store. The CPU did not "compute on memory" — it brought the operands to registers, did the arithmetic in registers, and pushed the result back. The names `x`, `y`, `z` do not appear; only the addresses.

This is what every program — every loop, every function, every line of code — decomposes to. The compiler's job is to translate from your source code into sequences like this.

---

## Why the CPU Cannot Operate on Memory Directly

A natural beginner question: why doesn't the CPU just have an instruction like `ADD [0x1000], [0x1004], [0x1008]` that performs the whole add-from-memory-to-memory in one step? Two reasons.

1. **The arithmetic circuits are wired to registers.** The CPU's adder, multiplier, and logic units have physical wires connecting them to the register cells. They do not have wires to RAM. To use the adder, the operands have to be in registers. This is not a software choice — it is the chip's physical layout.

2. **Memory is slow.** A RAM access takes ~100 ns; a register-to-register operation takes ~0.3 ns. Forcing every arithmetic instruction to also touch RAM would slow down arithmetic by a factor of 300. Even if the wires existed, you would not want to use them.

Some instruction set architectures (the older CISC designs, like x86 in its original 32-bit form) *appear* to allow memory operands in arithmetic instructions — you can write `add [0x1000], eax` and the assembler accepts it. But internally, the CPU breaks this into a load, an add, and a store. The instruction is a convenience for the assembler programmer; the hardware still performs the load–store sequence. Modern RISC architectures (ARM, RISC-V) are more honest: arithmetic instructions take only register operands, and loads/stores are separate instructions.

For this series, treat the load–store model as the ground truth. It is accurate at the level we care about.

---

## The Memory Bus and Bus Width

When the CPU executes a load or store, it sends signals across the **memory bus** to the RAM chip. The bus is a set of physical wires carrying:

- The **address** to read or write (on the address bus — currently 48 wires on x86-64).
- The **data** itself (on the data bus — typically 64 wires, transferring 8 bytes per cycle).
- Control signals (read vs write, byte count, etc.).

The data bus width determines how many bytes are physically transferred per RAM access. On x86-64, that is 8 bytes (64 bits). If you load a single byte, the CPU still transfers 8 bytes from RAM and discards the 7 it didn't need. Loading 8 bytes costs the same as loading 1 byte. Loading 16 bytes takes two transfers — twice the cost.

A practical consequence: **read and write data in large chunks when you can**. Looping byte-by-byte over a large buffer is slower than processing 8 bytes at a time, even though the work looks proportional in the source code, because each iteration triggers a bus transaction. This is a performance topic that we will only mention in passing through this series; the point for now is that the CPU and RAM are connected by physical wires with measurable width.

---

## Cache: A Brief Mention

Modern CPUs do not actually go to RAM on every load. They have a hierarchy of **caches** — small, fast memory regions on or near the CPU silicon. The typical layout:

| Level | Size       | Access time   | Location          |
|-------|------------|---------------|-------------------|
| L1    | 32–64 KB   | ~1 ns         | Per CPU core      |
| L2    | 256 KB–1 MB| ~3 ns         | Per CPU core      |
| L3    | 4 MB–64 MB | ~10 ns        | Shared across cores |
| RAM   | GBs        | ~100 ns       | Off-chip          |

When the CPU executes a load, it first checks L1. If the requested address is present (a **cache hit**), the byte comes from L1 in ~1 ns. If not (a **cache miss**), the CPU checks L2, then L3, then finally RAM. Stores work similarly: writing into L1 is fast, with the change eventually propagating back to RAM.

The cache is invisible to the program. The address you load from is the same whether the byte was in cache or in RAM; only the speed differs. **For the mental model used in this series, you can ignore cache entirely**: assume every load goes to RAM at the given address, every store goes to RAM at the given address. The cache is the hardware's transparent speed optimization. We will not return to it until performance discussions in much later stages.

> **[WHAT BEGINNERS ASSUME]**
>
> "Cache is a separate place where things live; I have to put data in cache somehow."
>
> **[WHAT IS ACTUALLY HAPPENING]**
>
> Cache is automatic and invisible. You do not "put" anything in cache. When the CPU loads address X, the hardware copies the byte at X (and adjacent bytes) into cache. Next time you load X, it's already there. You write code as if cache did not exist; it makes your code faster without changing its behavior. The only thing programs can do about cache is access memory in patterns that the cache handles well (sequential access, small working sets) — but the cache decisions themselves are made by hardware.

---

## Instructions Are Also in RAM

A point worth pausing on. The CPU's instructions — the machine code of your program — also live in RAM. They are bytes at numbered addresses, just like data.

The CPU has a special register called the **instruction pointer** (`rip` on x86-64). It holds the address of the next instruction to execute. The execution cycle is:

1. Read bytes at the address in `rip`. Decode them as an instruction.
2. Execute that instruction.
3. Advance `rip` past the instruction (so it points to the next one).
4. Repeat.

A branch or jump instruction works by writing a new address into `rip`. A function call pushes the current `rip` onto the stack (Stage 7) and writes the function's address into `rip`. A return reverses that.

The CPU does not distinguish data bytes from instruction bytes by some inherent tag. The same byte at the same address can be data if you load it into a register, or an instruction if `rip` points to it. The distinction is in *how the CPU accesses it*, not in the byte itself.

This is a key implication of the thesis: **bytes are bytes**. Their meaning is determined by interpretation, not by any property of the storage. A function pointer (Stage 4) is the address of code; dereferencing it loads instruction bytes that the CPU then executes. There is nothing magical about code memory — it is just memory the CPU happens to read with the `rip` register instead of a data load.

(In practice, the operating system marks code pages as read-only and executable, and data pages as read-write but not executable. These are protection rules enforced by the MMU — Stage 3 — not anything intrinsic to the bytes. A program with the right privileges can ask the OS to make data pages executable, which is exactly what just-in-time compilers do.)

---

## Putting It All Together

The complete physical picture you now have:

- RAM is a chip holding billions of bytes, each at a numbered address.
- Each byte is 8 bits, each bit is a voltage level in a memory cell.
- The CPU is a separate chip with ~16 named registers.
- The CPU's instruction set is built around load, operate, and store.
- The CPU and RAM communicate over a bus, transferring multiple bytes per cycle.
- A cache hierarchy speeds up repeated memory access transparently.
- Both data and code are bytes in RAM; the CPU reads them with separate registers.

Everything in the rest of this series is built on this picture. Integers (Stage 1) are interpretations of bit patterns stored as bytes. Pointers (Stage 4) are register-or-memory values that the CPU uses as RAM addresses. The stack and heap (Stages 7–8) are regions of RAM with specific layout conventions. Function calls (Stage 7) are sequences of loads, stores, and `rip` updates.

If at any point a concept feels mystical, return here and ask: "What bytes are at what addresses, what registers hold what, and what loads/stores/jumps does the CPU execute?" Every answer in this series can be reduced to that question.

---

## Exercises

**Exercise 0.4.1** — Translate the following C code into a pseudo-assembly load/operate/store sequence, using register names of your choice. Assume each variable is at a known address; pick addresses yourself.

```c
int a = 3;
int b = 4;
int c = a * b;
int d = c + a;
```

State explicitly what each register holds before and after each instruction.

**Exercise 0.4.2** — Suppose a CPU has only 2 general-purpose registers. Translate the same code from 0.4.1 into a sequence of loads/stores/operates. You will need to store and re-load intermediate values because you cannot keep them all in registers at once. Count the number of memory accesses you used. Compare to the original 16-register version.

**Exercise 0.4.3** — A cache has L1 access time 1 ns and RAM access time 100 ns. A program performs 1 million loads. If 95% are L1 hits and 5% miss to RAM, what is the average load time? What if the hit rate is 99%? This illustrates the leverage of cache: small changes in hit rate produce large changes in performance.

**Exercise 0.4.4** — Explain in your own words, in 3–5 sentences, why the CPU cannot just add two bytes in RAM directly without using registers. Both the physical reason and the performance reason should appear.

**Exercise 0.4.5** — The instruction pointer (`rip`) is itself a register. What happens if a bug causes the bytes that `rip` points to to be invalid (e.g., not the start of a valid instruction)? Predict the behavior. (You'll see this for real if you ever overflow a buffer onto the return address — Stage 7.)

---

## End of Stage 0

You now have the physical and notational foundation for the rest of the series. The model you should be carrying forward:

> Memory is a flat array of bytes. Bytes are 8-bit groups. Each byte sits at a numbered address. The CPU's registers are a small set of cells inside the CPU. To do anything to a byte, the CPU loads it into a register, operates, and stores it back. Hex is just a compact notation for binary, with one hex digit per 4 bits and two hex digits per byte. The cache is an invisible speed optimization the hardware applies for you.

Stage 1 builds on this directly: an integer is just a specific interpretation of a contiguous sequence of bytes. Two's complement, signed/unsigned arithmetic, and bitwise operations are all reductions to bit-level operations on those bytes. You will never need to revisit Stage 0 — but it must be solid.
