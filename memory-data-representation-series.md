# Memory and Data Representation
## Instructions for Generating a Complete Learning Series

---

## Who This Is For

The learner:

- Has written code in at least one language (Python, JavaScript, or basic C is fine)
- Understands what a variable is and has written a loop
- Has **never** thought about what a variable physically is in memory
- Cannot explain what a bit is in terms of hardware voltage
- Cannot explain why `0.1 + 0.2 != 0.3` in floating point
- Cannot explain what a pointer actually holds
- Cannot explain why `int` overflow is undefined behavior in C but defined in C++
- Does not know what a stack frame is or where it lives
- Has heard the words "heap" and "stack" but treats them as magic compartments

The goal is not to teach C syntax.
The goal is not to teach data structures.

The goal is to build a complete, accurate mental model of what memory is, how the machine represents every category of value, and what the program's execution actually looks like inside RAM at every moment.

After completing this series, the learner should be able to:

- Draw from memory the byte layout of any integer, float, struct, or pointer they write
- Explain exactly what happens in RAM during a function call and return
- Explain why `malloc` is not magic, and roughly what it does to satisfy an allocation request
- Identify undefined behavior and explain what the compiler is legally allowed to do when it encounters it
- Read a hexdump of memory and identify what they are looking at

---

## Core Mental Model

Every file in the series must reinforce this model. It is not background context — it is the thesis:

> Everything in a program is bytes in RAM. There are no strings, integers, floats, structs, or pointers at the hardware level. There are only sequences of bits grouped into bytes, stored at numbered addresses. The types your language exposes are interpretations your program imposes on those bytes. The hardware does not know or care.

> Memory is flat. The address space is a giant array of bytes, each with a unique number (address) starting from 0. Every variable, every stack frame, every heap allocation, every function — all of it lives at some address in this array.

> The CPU does not know what a function is. It knows how to: load bytes from an address into a register, perform arithmetic on register values, store register values to an address, and jump to an address and begin executing bytes there as instructions.

> Undefined behavior means the compiler is allowed to assume the condition never occurs. It does not mean "probably crashes." It means the optimizer may silently transform the code into something the programmer did not intend, with no warning.

---

## Non-Negotiable Writing Requirements

Every generated file must satisfy all of these. Violations are errors, not stylistic choices.

### Explanatory Order

For every new concept:

1. State the problem that made this concept necessary
2. Show the naive or historical approach and exactly why it failed
3. Introduce the real mechanism as the solution to that specific problem
4. Demonstrate with the smallest possible concrete example
5. Generalize to the rule
6. State the failure modes and edge cases

Never introduce a rule before the problem it solves.

### Code Introduction Rules

- No function, operator, or construct appears without a preceding explanation of what it does to registers, memory, or the file descriptor table
- Every new piece of code is introduced one line at a time, with a diagram or explanation of the memory effect of that line
- If a line has undefined behavior, the line must be marked `[UNDEFINED BEHAVIOR]` and the explanation must include what a real compiler does with it under optimization
- Introduce at most one new mechanism per code block
- Code blocks must be short enough that the learner can hold the entire thing in working memory

### Diagram Requirements

These diagram types are mandatory in the files where they are relevant. "Relevant" is not optional — if the concept has a visual representation, the diagram is required.

**Bit layout diagram:** Required for every integer type, every flag value, every IEEE-754 field, and every bitmask operation. Format:

```
Bit:   7   6   5   4   3   2   1   0
       0   1   0   0   0   1   0   1   = 0x45 = 69 decimal
```

**Byte layout diagram:** Required for every multi-byte integer, float, struct, and pointer. Show address on the left, byte value on the right. Show both decimal and hex values.

```
Address    Byte (hex)   Byte (decimal)
0x1000     0x00         0
0x1001     0x00         0
0x1002     0x00         0
0x1003     0x2A         42
```

**Memory map diagram:** Required for any concept involving address space layout, stack frames, heap blocks, or the relationship between a pointer and what it points to. Show addresses increasing downward or upward consistently and label the direction.

**Stack frame diagram:** Required for every discussion of function calls, local variables, return addresses, and recursion. Show the stack pointer's position before and after each operation.

**Before/after memory diagram:** Required for any operation that mutates memory. Show the state of every affected address before the operation and after it.

### Explicit Callout Boxes

Use these labels consistently throughout the series. They must appear as their own clearly marked block, not buried in prose.

- `[WHAT BEGINNERS ASSUME]` — State the incorrect model explicitly. Do not just say "beginners often think..." and move on. State exactly what the wrong model predicts, so the learner can recognize it in their own thinking.
- `[WHAT IS ACTUALLY HAPPENING]` — State the correct mechanism at the level of bytes, addresses, or hardware state.
- `[UNDEFINED BEHAVIOR]` — Quote or paraphrase the relevant section of the C standard. State what a specific real compiler (GCC or Clang with `-O2`) actually does with this code.
- `[IMPLEMENTATION DEFINED]` — State that the behavior varies and name the axes of variation (32-bit vs 64-bit, signed vs unsigned, platform ABI).
- `[COMMON MISTAKE]` — A specific, real mistake with real consequences. Not "be careful with this." A concrete wrong program, what it produces, and why.

### Tone and Density

- Write as a systems programming textbook, not a tutorial. Every sentence must carry information.
- No filler phrases: "it's important to note", "as we can see", "simply", "just", "of course", "obviously"
- When a claim depends on a specific standard, ABI, or architecture, say so. Claims that are true on x86-64 Linux but not universal must be labeled as such.
- When two legitimate approaches exist with real tradeoffs, present both. Do not pick one and hide the other.
- Exercises at the end of each file must require the learner to produce a concrete artifact: a diagram, a byte sequence, a prediction about program output, or a written explanation of a mechanism. Not "think about..." — produce something verifiable.

---

## Folder and File Structure

```
memory-and-data-representation/
│
├── stage-0-bits-and-bytes/
│   ├── 00-what-is-memory.md
│   ├── 01-bits-and-binary.md
│   ├── 02-bytes-and-addresses.md
│   ├── 03-hexadecimal.md
│   └── 04-how-cpus-read-memory.md
│
├── stage-1-integer-representation/
│   ├── 00-unsigned-integers.md
│   ├── 01-the-problem-with-negative-numbers.md
│   ├── 02-sign-magnitude-and-why-it-failed.md
│   ├── 03-ones-complement-and-why-it-failed.md
│   ├── 04-twos-complement.md
│   ├── 05-twos-complement-arithmetic.md
│   ├── 06-integer-ranges-and-overflow.md
│   ├── 07-unsigned-overflow-is-defined.md
│   ├── 08-signed-overflow-is-undefined.md
│   └── 09-bitwise-operations.md
│
├── stage-2-floating-point/
│   ├── 00-why-integers-are-not-enough.md
│   ├── 01-fixed-point-representation.md
│   ├── 02-scientific-notation-in-binary.md
│   ├── 03-ieee-754-layout.md
│   ├── 04-the-sign-bit.md
│   ├── 05-the-exponent-field-and-bias.md
│   ├── 06-the-mantissa-and-implicit-leading-one.md
│   ├── 07-decoding-a-float-by-hand.md
│   ├── 08-special-values-nan-infinity-zero.md
│   ├── 09-denormal-numbers.md
│   ├── 10-precision-and-rounding.md
│   ├── 11-float-comparison-traps.md
│   └── 12-double-vs-float-layout.md
│
├── stage-3-memory-model/
│   ├── 00-the-address-space.md
│   ├── 01-virtual-memory.md
│   ├── 02-pages-and-the-mmu.md
│   ├── 03-address-space-layout.md
│   ├── 04-segments-text-data-bss-stack-heap.md
│   └── 05-what-the-os-does-when-your-program-starts.md
│
├── stage-4-pointers/
│   ├── 00-a-pointer-is-an-address.md
│   ├── 01-declaring-and-dereferencing.md
│   ├── 02-pointer-types-and-what-they-mean.md
│   ├── 03-the-address-of-operator.md
│   ├── 04-null-pointers.md
│   ├── 05-pointer-arithmetic.md
│   ├── 06-pointer-to-pointer.md
│   ├── 07-const-and-pointers.md
│   ├── 08-void-pointers.md
│   ├── 09-function-pointers.md
│   ├── 10-dangling-pointers.md
│   └── 11-pointer-bugs-and-sanitizers.md
│
├── stage-5-arrays-and-pointer-arithmetic/
│   ├── 00-arrays-as-contiguous-memory.md
│   ├── 01-array-indexing-as-pointer-arithmetic.md
│   ├── 02-array-decay.md
│   ├── 03-arrays-are-not-pointers.md
│   ├── 04-multidimensional-arrays.md
│   └── 05-pointer-based-array-traversal.md
│
├── stage-6-structs-and-layout/
│   ├── 00-structs-as-memory-recipes.md
│   ├── 01-struct-field-offsets.md
│   ├── 02-alignment-rules.md
│   ├── 03-padding-inserted-by-the-compiler.md
│   ├── 04-why-field-order-matters.md
│   ├── 05-packed-structs-and-their-cost.md
│   ├── 06-offsetof-and-sizeof.md
│   ├── 07-unions.md
│   └── 08-struct-as-a-binary-format.md
│
├── stage-7-stack-and-function-calls/
│   ├── 00-the-call-stack.md
│   ├── 01-stack-frames.md
│   ├── 02-the-stack-pointer-and-frame-pointer.md
│   ├── 03-what-happens-during-a-call.md
│   ├── 04-arguments-and-return-values.md
│   ├── 05-local-variables-in-the-frame.md
│   ├── 06-the-return-address.md
│   ├── 07-what-happens-during-a-return.md
│   ├── 08-recursion-in-memory.md
│   ├── 09-tail-calls.md
│   └── 10-stack-overflow.md
│
├── stage-8-heap-and-allocation/
│   ├── 00-why-the-stack-is-not-enough.md
│   ├── 01-the-heap-as-a-region.md
│   ├── 02-sbrk-and-mmap.md
│   ├── 03-what-malloc-does.md
│   ├── 04-free-lists-and-block-headers.md
│   ├── 05-splitting-and-coalescing-blocks.md
│   ├── 06-fragmentation.md
│   ├── 07-what-free-does.md
│   ├── 08-calloc-and-realloc.md
│   ├── 09-common-heap-bugs.md
│   └── 10-allocator-strategies.md
│
└── stage-9-undefined-behavior/
    ├── 00-what-undefined-behavior-means.md
    ├── 01-ub-is-not-crash-it-is-permission.md
    ├── 02-signed-overflow-ub.md
    ├── 03-out-of-bounds-access-ub.md
    ├── 04-use-after-free-ub.md
    ├── 05-strict-aliasing.md
    ├── 06-uninitialized-reads.md
    ├── 07-what-compilers-do-with-ub.md
    └── 08-sanitizers-and-detection.md

projects/
├── hex-viewer/
├── memory-inspector/
├── custom-malloc/
├── stack-visualizer/
├── struct-layout-analyzer/
└── pointer-dynamic-array/
```

---

## Description of Every Stage

---

### Stage 0 — Bits and Bytes

**Goal:** Build the physical and mathematical foundation before any C-level abstraction is introduced. The learner must understand what a bit is, why bytes are the addressable unit, and why hexadecimal exists, before any variable or type is discussed.

| File | What It Establishes |
|---|---|
| `00-what-is-memory.md` | Memory as physical hardware: a large array of cells, each capable of holding one of two voltages. The mapping from voltage → bit. RAM vs storage. The concept of an address as an index into this array. Why memory is byte-addressed and not bit-addressed (bus width and hardware design). The intuition: memory is a giant flat array of numbered boxes, each holding one byte. |
| `01-bits-and-binary.md` | A bit as the smallest unit of information: one of two states. Binary as positional notation with base 2, the same way decimal is positional notation with base 10. Converting between binary and decimal by hand, column by column. Why computers use binary and not decimal (physical implementation: two stable voltage levels vs ten). Common beginner trap: confusing the number of bits with the number of values (N bits = 2^N values, not 2*N). |
| `02-bytes-and-addresses.md` | A byte as 8 bits: the unit of addressability. Why 8 bits became standard (historical consolidation, not physical necessity). An address as a number that identifies exactly one byte in RAM. The address space as the range of all valid addresses for a given pointer width (2^32 on 32-bit, 2^64 on 64-bit, though actual usable space is smaller). Diagram of a small memory array showing addresses and contents side by side. |
| `03-hexadecimal.md` | Hex as a compact representation for binary: 4 bits → 1 hex digit, 8 bits → 2 hex digits. The hex digit table. Converting between hex, binary, and decimal. Why programmers use hex: a 32-bit address in decimal is unwieldy, in hex it is 8 digits, and you can read the individual bytes directly. The `0x` prefix convention. Byte boundaries are always visible in hex (every 2 hex digits = 1 byte). |
| `04-how-cpus-read-memory.md` | The CPU's load/store model: to operate on data, load it from RAM into a register; perform arithmetic in registers; store back to RAM if needed. Registers are not memory — they are a small number of named cells inside the CPU itself, orders of magnitude faster than RAM. The memory bus and why loading 8 bytes at once costs the same as loading 1 byte on modern hardware (bus width). Cache as the layer between registers and RAM — introduced here only as a concept to prevent confusion, detailed treatment deferred. |

---

### Stage 1 — Integer Representation

**Goal:** Explain every choice in how integers are represented as bits. The learner must understand that two's complement is not arbitrary — it is the unique encoding that makes unsigned and signed addition use the same hardware circuit. Every failed historical alternative must be shown and broken before two's complement is introduced.

| File | What It Establishes |
|---|---|
| `00-unsigned-integers.md` | An unsigned integer as a direct binary number. The range of an N-bit unsigned integer: 0 to 2^N - 1. Byte layout for `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t` — bit layout diagram for each. What "value" means in terms of bit positions. The formula: value = sum of (bit_i * 2^i). |
| `01-the-problem-with-negative-numbers.md` | The problem statement: we need to represent negative numbers in binary. Requirements: the representation must be unambiguous, and addition must work using the same hardware that already handles unsigned addition (no separate circuit). Show why naively reusing the existing bit pattern fails — without a convention, `-5` and `+5` would be indistinguishable. |
| `02-sign-magnitude-and-why-it-failed.md` | Sign-magnitude: use the high bit as a sign flag, the remaining bits as the magnitude. Show the layout. The two problems: (1) two representations of zero (`+0` and `-0`), breaking equality checks; (2) addition no longer works for mixed-sign operands — the hardware would need to check the sign and branch, requiring a separate circuit. Demonstrate with an addition example that produces the wrong answer. |
| `03-ones-complement-and-why-it-failed.md` | One's complement: negate by flipping all bits. Show the layout. The same problem: still two zeros. Addition almost works but requires an "end-around carry" correction. Show the addition correction step and why it adds hardware complexity. Used in some early machines; mostly abandoned. |
| `04-twos-complement.md` | Two's complement: negate by flipping all bits and adding 1. Show the derivation — this is not a definition, it is a consequence of the requirement that `n + (-n) = 0` using standard binary addition. Prove it works: `0101` + `1011` = `10000`, drop the carry, get `0000`. One representation of zero. The range: -2^(N-1) to 2^(N-1) - 1. Why the minimum is asymmetric: `-128` exists as a valid `int8_t` but `+128` does not. |
| `05-twos-complement-arithmetic.md` | Walk through addition, subtraction, and multiplication using two's complement, showing that the hardware instruction is identical whether operands are treated as signed or unsigned. The semantic interpretation (signed or unsigned) is in the program, not the hardware. |
| `06-integer-ranges-and-overflow.md` | The range of `int8_t`, `uint8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t`, `int64_t`, `uint64_t`. What overflow means: the mathematical result cannot be represented in N bits. The bit-level outcome: the bits that fit are stored, the high bits are dropped. |
| `07-unsigned-overflow-is-defined.md` | C standard: unsigned arithmetic is modular (wraps). `UINT_MAX + 1 == 0`. This is defined behavior, guaranteed by the standard. The compiler cannot optimize it away or assume it does not happen. |
| `08-signed-overflow-is-undefined.md` | C standard (C17 §6.5): signed integer overflow is undefined behavior. Not "wraps on x86" — undefined. Show a real GCC `-O2` transformation where the compiler eliminates a loop termination condition because it assumes `i + 1 > i` is always true (because overflow is assumed not to occur). The lesson: undefined behavior is a compiler optimization permission, not a crash guarantee. |
| `09-bitwise-operations.md` | AND, OR, XOR, NOT, left shift, right shift. Bit layout diagram for each. The distinction between logical shift and arithmetic shift (sign extension) for right shift on signed types. Why right shift of a signed negative value is `[IMPLEMENTATION DEFINED]` in C. Common patterns: isolating a bit with a mask, setting a bit, clearing a bit, toggling a bit. |

---

### Stage 2 — Floating Point (IEEE-754)

**Goal:** Explain IEEE-754 single-precision (`float`) and double-precision (`double`) formats from the requirement that the format must represent a very wide range of magnitudes with limited bits. The learner must decode a real `float` by hand before any C API is discussed.

| File | What It Establishes |
|---|---|
| `00-why-integers-are-not-enough.md` | Problems integers cannot solve: representing fractions, representing very large or very small numbers simultaneously. Scientific and engineering values: `6.022e23`, `1.6e-19`. A 64-bit integer maxes out at ~9.2e18. No integer type can represent `1.5`. The requirement: represent a wide range of real-valued quantities with acceptable but not exact precision. |
| `01-fixed-point-representation.md` | Fixed-point as a halfway solution: agree that the binary point sits at a fixed position. Example: a 16.16 fixed-point number — 16 bits for the integer part, 16 bits for the fractional part. Show the layout. Show the encoding of `3.14` in 16.16 fixed point. The problem: the range is fixed. You cannot represent both `0.0001` and `1000000.0` in the same fixed-point format. |
| `02-scientific-notation-in-binary.md` | Scientific notation in decimal: significand × 10^exponent. Applying the same idea in binary: significand × 2^exponent. This lets you trade off range for precision dynamically. The insight: with N bits, you can either have fixed precision (integers, fixed-point) or dynamic range (floating-point). You cannot have both perfectly. |
| `03-ieee-754-layout.md` | The three fields of a 32-bit `float`: 1 sign bit, 8 exponent bits, 23 mantissa bits. Total: 32 bits. Bit layout diagram showing the field boundaries. The field positions: sign is bit 31, exponent is bits 30–23, mantissa is bits 22–0. The same layout is mandatory for all IEEE-754 compliant systems — it is not architecture-dependent. |
| `04-the-sign-bit.md` | The sign bit is the simplest field. `0` = positive, `1` = negative. Unlike two's complement, the sign bit in IEEE-754 is literally a flag. Consequence: there are two encodings of zero: `+0.0` (all bits zero) and `-0.0` (sign bit 1, everything else zero). IEEE-754 requires `+0.0 == -0.0` to be true but `1/(+0.0) != 1/(-0.0)` (one is `+inf`, the other `-inf`). |
| `05-the-exponent-field-and-bias.md` | The exponent is stored with a bias of 127 (for 32-bit float). Stored exponent value `E` represents actual exponent `E - 127`. Why bias instead of two's complement: comparison of two floats using integer comparison works correctly with biased exponents (no sign bit confusion). Range of actual exponents: `1 - 127 = -126` to `254 - 127 = +127`. Exponent values `0` and `255` are reserved for special values. |
| `06-the-mantissa-and-implicit-leading-one.md` | In normalized form, every binary scientific notation number has the form `1.xxxx × 2^e` — the leading bit is always 1, so it is not stored. The 23 mantissa bits encode the fractional part after the implicit `1.`. This effectively gives 24 bits of significand precision. The precision of a 32-bit float is therefore approximately 7 decimal digits. |
| `07-decoding-a-float-by-hand.md` | Take the hex value `0x40490FDB` (which is `π` approximated as a `float`). Extract the three fields by hand. Compute the actual exponent. Reconstruct the value: `1.mantissa × 2^exponent`. Verify against the known value. This exercise is required to demonstrate that floating-point is not magic — it is mechanical bit manipulation. |
| `08-special-values-nan-infinity-zero.md` | Exponent all ones (`0xFF`), mantissa zero: ±Infinity. Exponent all ones, mantissa nonzero: NaN. `NaN != NaN` is true — the only value not equal to itself. `isnan()` exists for this reason. Positive and negative zero. Exponent all zeros: either zero (mantissa zero) or denormal (mantissa nonzero). A table of all special patterns. |
| `09-denormal-numbers.md` | Denormals (also: subnormals) fill the gap between zero and the smallest normalized float. Exponent field zero, mantissa nonzero: the implicit leading bit becomes `0.` instead of `1.`. This allows gradual underflow: the precision decreases as values approach zero instead of jumping straight to zero. The performance cost: many CPUs take a large penalty on denormal arithmetic. The `FTZ` (flush-to-zero) mode that disables them for performance. |
| `10-precision-and-rounding.md` | A `float` has 24 bits of significand: roughly 7 significant decimal digits. A `double` has 53 bits: roughly 15-16 decimal digits. Numbers that cannot be represented exactly are rounded to the nearest representable value. `0.1` in binary is a repeating fraction — it cannot be represented exactly. Show the actual stored approximation. This is why `0.1 + 0.2 != 0.3`. |
| `11-float-comparison-traps.md` | Never use `==` to compare floats. The tolerance (epsilon) comparison: `fabs(a - b) < epsilon`. The choice of epsilon is application-dependent. ULP (units in the last place) as a better measure of floating-point proximity. When integer comparison is safe for floats: sorted order is preserved if you interpret IEEE-754 bits as unsigned integers (with a sign adjustment). |
| `12-double-vs-float-layout.md` | A `double` is 64 bits: 1 sign bit, 11 exponent bits (bias 1023), 52 mantissa bits. Side-by-side layout diagram with `float`. The tradeoff: `double` uses twice the memory and may be slower on SIMD-heavy workloads, but is the default floating-point type in C for a reason. `long double` is architecture-dependent (80-bit extended on x86, 128-bit on some others) `[IMPLEMENTATION DEFINED]`. |

---

### Stage 3 — Memory Model

**Goal:** Explain virtual memory and address space layout before pointers are introduced. The learner must understand that the addresses they work with in a program are not physical RAM addresses, and that the address space is divided into regions with distinct purposes.

| File | What It Establishes |
|---|---|
| `00-the-address-space.md` | The address space as the range of addresses a process can use: 0 to 2^64 - 1 on a 64-bit system (though only a subset is usable). Memory is flat — there is no inherent structure; the structure is imposed by convention and the OS. The address space is per-process: two processes can use address `0x7fff1234` simultaneously and they refer to different physical memory. |
| `01-virtual-memory.md` | The core idea: the address your program uses (virtual address) is not the address in physical RAM (physical address). The MMU (Memory Management Unit) translates between them for every memory access. Why this exists: isolation between processes, ability to use more address space than physical RAM, ability to place the OS kernel in every process's address space without conflict. |
| `02-pages-and-the-mmu.md` | Memory is divided into pages (typically 4 KB). The page table maps virtual pages to physical frames. The TLB (Translation Lookaside Buffer) as a cache of recent translations. A page fault: the virtual page has no physical frame mapped — the OS handles it (load from disk, allocate a new frame, or kill the process). |
| `03-address-space-layout.md` | The canonical layout of a 64-bit Linux process address space. Diagram with labeled regions. From low to high addresses: null guard page, text (code) segment, initialized data segment, BSS (uninitialized data), heap (grows upward), memory-mapped region, stack (grows downward), kernel space (inaccessible). ASLR (Address Space Layout Randomization) randomizes the base addresses of these regions at load time. |
| `04-segments-text-data-bss-stack-heap.md` | What lives in each segment. Text: compiled machine code, read-only. Data: initialized global and static variables. BSS: uninitialized global and static variables — the kernel zero-fills this region, which is why uninitialized globals are zero in C. Stack: local variables, function call frames. Heap: dynamically allocated memory. Where does `const char *s = "hello"` live? In the text segment (string literals are stored there and are read-only). |
| `05-what-the-os-does-when-your-program-starts.md` | The exec syscall: kernel loads the ELF binary, maps the text and data segments, allocates an initial stack, sets up `argc`/`argv`/`envp` on the stack, and jumps to the program's entry point (`_start`, not `main`). `_start` sets up the C runtime, calls `main`, and calls `exit` with the return value. |

---

### Stage 4 — Pointers

**Goal:** Build pointers from the ground up as addresses — nothing more. The learner must be able to draw the memory diagram for any pointer expression before advancing to pointer arithmetic.

| File | What It Establishes |
|---|---|
| `00-a-pointer-is-an-address.md` | A pointer is a variable that holds a memory address. It is not a special language construct — it is an integer whose value is interpreted as a location in the address space. On a 64-bit system, a pointer is 8 bytes, holding a 64-bit address. On a 32-bit system, 4 bytes. The size of the pointer is independent of the type it points to. |
| `01-declaring-and-dereferencing.md` | `int *p` declares `p` as a variable that holds the address of an `int`. `*p` dereferences: go to the address stored in `p`, read the bytes there, and interpret them as an `int`. Introduce the two-step mental model: (1) what is the value of `p`? (2) what is at that address? Every pointer operation requires both questions. |
| `02-pointer-types-and-what-they-mean.md` | The type of a pointer (`int *`, `char *`, `double *`) does not affect how the address is stored. It affects how many bytes are read when the pointer is dereferenced and how pointer arithmetic is scaled. `int *p` + 1 advances by `sizeof(int)` bytes, not 1 byte. The type is an instruction to the compiler, not an attribute of the address itself. |
| `03-the-address-of-operator.md` | `&x` produces the address of variable `x` — the address in RAM where the first byte of `x` is stored. For a local variable, this is a stack address. Memory diagram: the variable, its address, and the pointer variable holding that address, all three shown simultaneously. |
| `04-null-pointers.md` | Null is address zero. The OS ensures address zero is never a valid mapping in a user process (the null guard page), so dereferencing it causes a segmentation fault — a hardware trap. `NULL` in C is a macro for `(void *)0`. Why null exists: a sentinel value meaning "this pointer points to nothing." Always initialize pointers. `[COMMON MISTAKE]`: using an uninitialized pointer (which holds whatever garbage was on the stack) instead of a null pointer. |
| `05-pointer-arithmetic.md` | Adding an integer `n` to a pointer of type `T *` advances the address by `n * sizeof(T)` bytes. Why: the assumption is that the pointer points into an array of `T`, and `+n` means "move n elements forward." Show the byte-level computation for `int *p; p + 3` where `p` holds `0x1000` and `sizeof(int) == 4`: result is `0x100C`. Subtraction of two pointers of the same type yields the number of elements between them (`ptrdiff_t`). |
| `06-pointer-to-pointer.md` | `int **pp` holds the address of a variable that holds the address of an `int`. Three-level diagram: the `int` value, the `int *` variable holding its address, the `int **` variable holding the address of the pointer. Why this exists: to let a function modify a pointer variable in the caller (pass the pointer by pointer). `[COMMON MISTAKE]`: confusing the level of indirection. |
| `07-const-and-pointers.md` | Four combinations and what each means: `int *p` (mutable pointer, mutable data), `const int *p` (mutable pointer, immutable data — the pointer can be reseated, but `*p = x` is a compile error), `int * const p` (immutable pointer, mutable data — the pointer cannot be reseated), `const int * const p` (both immutable). Read pointer declarations right-to-left. |
| `08-void-pointers.md` | `void *` holds an address without a type. It cannot be dereferenced directly — you must cast it to a typed pointer first. Why it exists: `malloc` returns `void *` because it does not know what type the memory will be used for. `memcpy` takes `void *` arguments because it operates on raw bytes. Implicit conversion between `void *` and any pointer type in C (not in C++). |
| `09-function-pointers.md` | Functions have addresses too: the address of the first instruction in the function's compiled code, in the text segment. A function pointer stores that address. Syntax: `int (*fp)(int, int)` — a pointer to a function taking two `int` parameters and returning `int`. Calling through a function pointer: `(*fp)(3, 4)` or `fp(3, 4)`. Use cases: callbacks, dispatch tables, implementing polymorphism in C. |
| `10-dangling-pointers.md` | A dangling pointer holds the address of memory that is no longer valid: a freed heap allocation, or a local variable whose stack frame has been popped. Dereferencing a dangling pointer is `[UNDEFINED BEHAVIOR]`. The memory may have been reallocated; the values may have changed; the access may appear to work silently. Diagram: before free (valid), after free (address still in pointer, memory reused by allocator), dereference (reads unrelated data). |
| `11-pointer-bugs-and-sanitizers.md` | The four canonical pointer bugs: null dereference, dangling pointer, out-of-bounds access, uninitialized pointer. AddressSanitizer (ASan): a compiler instrumentation tool that detects these at runtime by inserting shadow memory checks. How to enable: `-fsanitize=address`. What it reports. The performance cost (~2x slowdown). UndefinedBehaviorSanitizer (UBSan) for catching UB at runtime. These are not optional tools — they should be on during development. |

---

### Stage 5 — Arrays and Pointer Arithmetic

**Goal:** Clarify the exact relationship between arrays and pointers: they are related but not identical. Array decay is a conversion, not an identity.

| File | What It Establishes |
|---|---|
| `00-arrays-as-contiguous-memory.md` | An array is a contiguous sequence of elements of the same type in memory. `int arr[4]` allocates 4 * sizeof(int) bytes at a single address, all adjacent. Diagram: the four elements at addresses `base`, `base+4`, `base+8`, `base+12` (for 4-byte `int`). `sizeof(arr)` is the total size in bytes, not the element count. |
| `01-array-indexing-as-pointer-arithmetic.md` | `arr[i]` is exactly equivalent to `*(arr + i)`. The compiler generates identical code. This is not a convenience — it is the definition. Show both expressions and the emitted assembly (or describe the register operations) to confirm they are the same. `arr[i]` is syntactic sugar, not a separate operation. |
| `02-array-decay.md` | In most expression contexts, an array "decays" to a pointer to its first element. `int arr[4]` in an expression becomes `int *` pointing to `arr[0]`. This happens automatically in function arguments, assignments, and arithmetic. What decay loses: the size information. A function receiving `int *arr` has no way to know the array's length — that information was destroyed by decay. |
| `03-arrays-are-not-pointers.md` | `sizeof(arr)` where `arr` is an array gives the total byte size. `sizeof(ptr)` where `ptr` is a pointer to the same array gives the pointer size (8 bytes on 64-bit). This is the definitive proof that an array and a pointer are different types. `&arr` has type `int (*)[4]` (pointer to array of 4 ints), not `int **`. `&arr[0]` has type `int *`. These are numerically equal but typed differently — pointer arithmetic on them behaves differently. |
| `04-multidimensional-arrays.md` | A 2D array `int m[3][4]` is stored in row-major order: all 4 elements of row 0, then all 4 of row 1, then all 4 of row 2 — 12 contiguous ints. `m[r][c]` is equivalent to `*(*(m + r) + c)` which is equivalent to `*((int *)m + r*4 + c)`. Diagram of the flat memory layout with row and column indices annotated. |
| `05-pointer-based-array-traversal.md` | Two equivalent traversal patterns: index-based (`for i` with `arr[i]`) and pointer-based (`for p` with `*p`, advancing `p++`). Show both compiling to the same machine code under optimization. The idiom `int *end = arr + n; for (int *p = arr; p < end; p++)`. When each style is clearer. |

---

### Stage 6 — Structs and Memory Layout

**Goal:** Teach struct layout as a deterministic but compiler-controlled mapping from field declarations to byte offsets. The learner must be able to draw the exact byte layout of any struct, including all padding.

| File | What It Establishes |
|---|---|
| `00-structs-as-memory-recipes.md` | A struct declaration is not data — it is a recipe. `sizeof(struct Foo)` tells you how many bytes the recipe requires. Declaring a struct variable allocates that many bytes at some address. Each field occupies a contiguous range of bytes at a specific offset from the struct's base address. |
| `01-struct-field-offsets.md` | `offsetof(struct Foo, field)` gives the byte offset of `field` from the start of the struct. Show the values for a simple struct with `char`, `int`, `double` fields. The learner should not be surprised by these values yet — padding is explained in the next files. |
| `02-alignment-rules.md` | A type of size N bytes must be stored at an address divisible by N (its natural alignment). `char`: 1-byte alignment. `short`: 2-byte alignment. `int`: 4-byte alignment. `double`: 8-byte alignment. Why: the CPU may require or strongly prefer that multi-byte values start at aligned addresses. Misalignment can cause a hardware trap (on ARM) or a performance penalty (on x86). |
| `03-padding-inserted-by-the-compiler.md` | To satisfy alignment requirements, the compiler inserts unused padding bytes between fields and after the last field. The rule: each field's offset must be a multiple of that field's alignment. The struct's total size must be a multiple of the largest member's alignment (so arrays of structs are also aligned). Diagram: `struct { char a; int b; char c; }` — show the 3 bytes of padding after `a` and the 3 bytes after `c`. |
| `04-why-field-order-matters.md` | Reordering fields to eliminate padding: `struct { char a; char c; int b; }` — no padding needed. Same three fields, different order, smaller total size. Rule of thumb: order fields from largest alignment requirement to smallest. Compare `sizeof` before and after reordering. A real-world consequence: in embedded systems or high-density data structures, poor field ordering wastes measurable memory. |
| `05-packed-structs-and-their-cost.md` | `__attribute__((packed))` (GCC/Clang) removes all padding. `sizeof` decreases. The cost: the CPU may need to issue multiple load instructions to read a misaligned field, or on strict-alignment architectures, the access faults. Undefined behavior in C when you take a pointer to a misaligned field and dereference it through a non-`__packed__` pointer type. When packed structs are legitimate: binary format parsing where you control the data layout from an external spec. |
| `06-offsetof-and-sizeof.md` | `offsetof` is a standard macro (from `<stddef.h>`). `sizeof` is a compile-time operator, not a function — it evaluates the size without executing the argument expression. `sizeof` applied to a struct gives the padded total size. `sizeof` applied to a field gives the field's own size. Using these to navigate a struct's memory layout programmatically. |
| `07-unions.md` | A union allocates enough memory for its largest member. All fields share the same starting address. Writing to one field and reading from another is type punning — `[UNDEFINED BEHAVIOR]` in C++ but explicitly permitted in C (C17 §6.5.2.3). The `sizeof` a union is the size of the largest member plus padding to the required alignment. Use case: variant types (tagged unions). |
| `08-struct-as-a-binary-format.md` | Reading an on-disk binary record directly into a struct with `fread`. The three failure modes: padding makes the struct larger than the record, endianness differs between writer and reader, alignment of the struct's base address differs. The only safe approach: read into a byte array, then extract each field manually with known offsets. This connects to the binary file I/O series. |

---

### Stage 7 — Stack and Function Calls

**Goal:** Make function calls concrete at the machine level. The learner must be able to draw the stack frame layout for any function they write and trace the stack pointer through a call sequence.

| File | What It Establishes |
|---|---|
| `00-the-call-stack.md` | The stack as a region of memory that grows and shrinks with function calls. It grows downward in address space on x86-64 (toward lower addresses). The stack pointer register (`rsp` on x86-64) always holds the address of the top of the stack (the lowest used address). Pushing onto the stack decrements `rsp`; popping increments it. Diagram of the stack region in the address space and the direction of growth. |
| `01-stack-frames.md` | A stack frame (also: activation record) is the block of stack memory allocated for one function invocation. It contains: the function's local variables, saved registers, the return address, and (sometimes) the frame pointer. Each function call pushes a new frame; each return pops it. Diagram of two nested function frames on the stack simultaneously. |
| `02-the-stack-pointer-and-frame-pointer.md` | `rsp`: the stack pointer, always points to the current top of the stack. `rbp` (on x86-64): the frame pointer (also called base pointer), points to a fixed location within the current frame, used as a stable anchor for accessing local variables and arguments. Some code omits the frame pointer under optimization (`-fomit-frame-pointer`) to free a register — this makes debugging harder. |
| `03-what-happens-during-a-call.md` | The `call` instruction: push the return address (address of the instruction after `call`) onto the stack, then jump to the target function. Inside the callee prologue: push the caller's frame pointer, set the frame pointer to the current stack pointer, subtract from the stack pointer to make room for local variables. Diagram: stack state before call, after call instruction, after prologue. |
| `04-arguments-and-return-values.md` | The calling convention (ABI) determines how arguments are passed and return values returned. On x86-64 Linux (System V AMD64 ABI): first 6 integer/pointer arguments in registers `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`; additional arguments on the stack; return value in `rax`. This is `[IMPLEMENTATION DEFINED]` (ABI-specific). Why calling conventions exist: separate compilation requires a contract between caller and callee. |
| `05-local-variables-in-the-frame.md` | Local variables are allocated in the stack frame. The compiler assigns each local variable a fixed offset from the frame pointer. `int x` in a function might be at `rbp - 4`. Diagram of a function's frame with named variables and their offsets labeled. These are not "created" or "destroyed" — they are just bytes in the frame, valid for the frame's lifetime. |
| `06-the-return-address.md` | The return address on the stack is the address the CPU will jump to when the function returns. It is pushed by the `call` instruction and stored at a known offset in the frame. Buffer overflows that overwrite the return address are the basis of the classic stack smashing attack. Stack canaries exist to detect this: a random value written between the local variables and the return address, checked before the function returns. |
| `07-what-happens-during-a-return.md` | The function epilogue: move the frame pointer back to the stack pointer (discarding the locals), pop the saved frame pointer, execute `ret` (pop the return address and jump to it). The stack is now exactly as it was before the `call`. Diagram: stack state before epilogue, after epilogue, after `ret`. |
| `08-recursion-in-memory.md` | Each recursive call pushes a new frame. `factorial(5)` creates 5 frames, each holding its own copy of `n` and the return address for the next level up. Diagram showing all 5 frames simultaneously on the stack, with their `n` values. The key insight: recursion does not "jump back" — it returns normally through the chain of frames in reverse. The call tree vs the stack as two views of the same execution. |
| `09-tail-calls.md` | A tail call is a call that is the last operation in a function — the caller has nothing to do after the callee returns. A tail-call-optimized function reuses the current frame instead of pushing a new one: it replaces `call`+`ret` with `jmp`. Tail recursion with TCO does not consume additional stack per call. Whether the compiler applies TCO is `[IMPLEMENTATION DEFINED]`; it is not guaranteed by the C standard. |
| `10-stack-overflow.md` | The stack has a fixed maximum size (typically 8 MB on Linux, configurable with `ulimit -s`). Deep or infinite recursion exhausts the stack: `rsp` decreases past the guard page at the bottom of the stack region, triggering a segmentation fault. Infinite recursion always causes a stack overflow — there is no recovery. Common mistake: large arrays as local variables (`int buf[1000000]`) — they live on the stack and can exhaust it silently. |

---

### Stage 8 — Heap and Memory Allocation

**Goal:** Explain `malloc` and `free` as a userspace library built on top of two OS primitives (`sbrk`/`mmap`). The learner must understand what a free list is and why fragmentation occurs.

| File | What It Establishes |
|---|---|
| `00-why-the-stack-is-not-enough.md` | Three things the stack cannot do: allocate memory whose size is not known at compile time, allocate memory that outlives the function that created it, allocate large amounts of memory (limited stack size). These three requirements motivate the heap. |
| `01-the-heap-as-a-region.md` | The heap is a region of the process address space managed by the allocator library (`malloc`/`free`). It starts just above the BSS segment and grows upward as the allocator requests more memory from the OS. It is not a fixed size — it expands on demand. |
| `02-sbrk-and-mmap.md` | The two OS primitives the allocator uses. `sbrk(n)`: extend the heap by `n` bytes (increment the program break pointer). Deprecated but historically central. `mmap(NULL, size, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0)`: map an anonymous page. Modern allocators use `mmap` for large allocations. The allocator makes one OS call to get a large chunk, then parcels it out through `malloc`. |
| `03-what-malloc-does.md` | `malloc(n)` returns a pointer to at least `n` usable bytes, or `NULL` on failure. Internally: search the free list for a block large enough to satisfy the request. If found, remove it from the free list and return it. If not found, request more memory from the OS. Diagram: the heap as a sequence of allocated and free blocks. |
| `04-free-lists-and-block-headers.md` | Each heap block has a header stored immediately before the returned pointer. The header contains: the block's size and a flag indicating whether it is allocated or free. Free blocks additionally contain pointers to the next and previous free block, forming a doubly-linked free list. Diagram: the bytes in memory: `[header][usable bytes]`, with the returned pointer pointing to the first usable byte. The learner must understand that `malloc` returns a pointer to the byte after the header. |
| `05-splitting-and-coalescing-blocks.md` | Splitting: if a free block is larger than requested, split it into an allocated block of the requested size and a new free block containing the remainder. Coalescing: when a block is freed, if its neighbors are also free, merge them into one larger free block. Without coalescing, the heap accumulates many small fragments that cannot satisfy large requests. |
| `06-fragmentation.md` | External fragmentation: the heap has enough total free bytes, but no single free block is large enough for the request. Caused by interleaved allocations and frees of different sizes. Internal fragmentation: a block is larger than the request (due to alignment or splitting policy), and the extra bytes are wasted. Neither can be eliminated entirely; allocator design is about minimizing both. |
| `07-what-free-does.md` | `free(ptr)` marks the block pointed to by `ptr` as free, writes the free-block structure into its header, and inserts it into the free list. `free` does not zero the memory. `free` does not shrink the heap. `free(NULL)` is defined as a no-op. `[COMMON MISTAKE]`: double-free — freeing a pointer twice. The second `free` corrupts the allocator's free list data structure, causing undefined behavior that often manifests as a crash much later. |
| `08-calloc-and-realloc.md` | `calloc(n, size)`: allocate `n * size` bytes, zero-initialized. The zero-initialization is real: the memory is actually written. Contrast with `malloc`: the bytes contain whatever the allocator's free-list bookkeeping last wrote there. `realloc(ptr, new_size)`: resize an existing allocation. If the block can be expanded in place, the same pointer is returned. Otherwise, a new block is allocated, the data is copied, the old block is freed, and the new pointer is returned. `[COMMON MISTAKE]`: `ptr = realloc(ptr, size)` — if `realloc` returns `NULL`, the old allocation is leaked. Always use a temporary. |
| `09-common-heap-bugs.md` | Six bugs with diagrams and consequences: use-after-free, double-free, heap buffer overflow, memory leak (allocation with no corresponding free), freeing a stack address, freeing a pointer that was not the start of an allocation. Each bug is shown as a concrete code snippet followed by the exact allocator state corruption it causes. |
| `10-allocator-strategies.md` | First fit: scan the free list from the beginning, return the first block that fits. Next fit: continue scanning from where the last search ended. Best fit: scan the entire list, return the smallest block that fits. Why best fit does not always reduce fragmentation (it creates many small fragments). Segregated free lists: maintain separate lists for different size classes. This is what modern allocators (jemalloc, tcmalloc, musl's malloc) do. |

---

### Stage 9 — Undefined Behavior

**Goal:** Make undefined behavior concrete and threatening rather than abstract. The learner must understand that UB gives the compiler permission to assume the condition never occurs, enabling optimizations that silently produce wrong results.

| File | What It Establishes |
|---|---|
| `00-what-undefined-behavior-means.md` | The C standard's definition: behavior for which the standard imposes no requirements. This is a statement about the standard, not about hardware. The compiler assumes UB does not occur; if it does, the program's behavior is not constrained by the language. Three categories: undefined behavior (no requirements), unspecified behavior (multiple valid outcomes, implementation doesn't have to document which), implementation-defined behavior (valid outcomes, implementation must document which). |
| `01-ub-is-not-crash-it-is-permission.md` | The dangerous misconception: "undefined behavior means it crashes." It means the compiler is free to do anything — including generate code that appears to work correctly, that silently produces the wrong answer, or that deletes files. Show the `-O2` optimization that assumes signed overflow never occurs and eliminates the guard condition: `if (x + 1 > x)` becomes `if (true)`. This is legal because the compiler is allowed to assume `x + 1` does not overflow. |
| `02-signed-overflow-ub.md` | Signed integer overflow is undefined (C17 §6.5). Real example: a loop `for (int i = 0; i <= INT_MAX; i++)` that GCC with `-O2` compiles to an infinite loop — because the compiler assumes the condition `i <= INT_MAX` is always true (since `i` overflowing would be UB, and UB is assumed not to happen). |
| `03-out-of-bounds-access-ub.md` | Accessing memory outside an array's bounds is undefined. The compiler is allowed to assume all array accesses are in-bounds. Under optimization, this can eliminate bounds checks inserted by the programmer and vectorize loops in ways that read or write beyond the array. Show an out-of-bounds write corrupting an adjacent variable on the stack. |
| `04-use-after-free-ub.md` | Using memory after it has been freed is undefined. The allocator may have reallocated the block and overwritten it. More insidiously, the compiler may have cached the value in a register before the free and use the cached value after, producing results that don't reflect any coherent program state. |
| `05-strict-aliasing.md` | The strict aliasing rule: the compiler assumes that pointers of different types do not point to the same memory, except for `char *` which may alias anything. This allows the optimizer to keep values in registers without reloading from memory. Violation: `int x; float *fp = (float *)&x; *fp = 1.0f; return x;` — the compiler is allowed to assume `x` has not changed because `fp` is a `float *` and `x` is an `int`. Use `memcpy` for type punning; use `union` in C. |
| `06-uninitialized-reads.md` | Reading an uninitialized local variable is undefined. The compiler is allowed to assume the value is anything it needs for optimization — a register that was last used for something else. Show a concrete case where the optimizer propagates an "unknown" value through branches in a way that looks correct but is not. Contrast with global variables (zero-initialized) and `calloc` (zero-initialized). |
| `07-what-compilers-do-with-ub.md` | Four documented real GCC/Clang optimizations that exploit UB: (1) removal of overflow guards, (2) loop-unrolling past array bounds, (3) elimination of null checks after a pointer is dereferenced, (4) dead store elimination of security-critical zeroing code. Each shown as a before/after with actual assembly output. Cite the relevant `-O2` transformations. |
| `08-sanitizers-and-detection.md` | AddressSanitizer: detects out-of-bounds, use-after-free, double-free, use-after-return. Enable: `-fsanitize=address`. UndefinedBehaviorSanitizer: detects signed overflow, misaligned access, null dereference, integer overflow. Enable: `-fsanitize=undefined`. MemorySanitizer: detects uninitialized reads. Performance cost of each. Why sanitizers should be on in development and CI but not production. `valgrind` as an alternative that works without recompilation. |

---

## Projects

### Design Constraints Applying to All Projects

1. The first file in each project is always a requirements and mental-model file: no C code, just the design problem, the data structures needed, and the memory layout diagrams
2. Every function is built incrementally: requirements → interface → implementation of one operation → testing → next operation
3. Error handling is first-class from the first function, not added later
4. No file contains a complete working program. Each file ends with one more piece that compiles and does one thing correctly
5. Every struct must have a memory layout diagram before the first line of code that uses it
6. Every project must include a debugging section where an intentional bug is introduced, the sanitizer output is shown, and the fix is explained

---

### Project: Hex Viewer

**Scope:** A program that reads a file (or stdin) and prints its bytes in hex dump format: offset column, 16 hex-value columns, and a printable-ASCII column. The core challenge is the three-column formatting and handling non-printable bytes.

**What it teaches:** File I/O, buffer management, printf format strings, byte-by-byte processing, the difference between a byte's value and its printable representation.

| File | Content |
|---|---|
| `00-what-a-hex-viewer-does.md` | What hexdump output looks like — a full annotated example. Identify every column: the file offset (in hex), 16 bytes of data (in hex), a printable-ASCII view of the same 16 bytes with non-printable bytes shown as `.`. Why this format exists: it makes the raw byte content of any file human-readable. Show the hex dump of a 5-byte file containing `hello` — identify every byte, confirm `0x68 0x65 0x6C 0x6C 0x6F`. |
| `01-reading-bytes-from-a-file.md` | `fopen` in binary mode. `fread` into a buffer. Reading in 16-byte chunks. Handling partial reads at the end of file. The return value of `fread` and what it means. Error handling: `ferror` vs `feof`. Diagram: the file cursor advancing by 16 bytes per `fread` call. |
| `02-printing-hex-values.md` | `printf("%02X", byte)` — explain every character of the format specifier: `%` introduces a format, `0` pads with zeros, `2` sets minimum width to 2, `X` formats as uppercase hex. Why `%02X` and not `%X`: single-digit hex values must be zero-padded to 2 digits to keep columns aligned. Print a row of 16 hex values with space separators. |
| `03-the-printable-ascii-column.md` | A byte is printable if its value is in the range `0x20`–`0x7E` (space through tilde, inclusive). All others (control characters, values above 127) print as `.`. Implement `is_printable(unsigned char b)`. Why `unsigned char`: to ensure the range check works correctly — if `char` is signed, values above 127 would be negative and the comparison would be wrong. |
| `04-the-offset-column.md` | The offset is the byte index of the first byte in the current row, printed as an 8-digit zero-padded hex number: `printf("%08X  ", offset)`. Two spaces after the offset to visually separate it from the hex values. The offset increases by 16 each row. |
| `05-aligning-partial-rows.md` | The last row of a file may have fewer than 16 bytes. The hex columns for missing bytes must be filled with spaces (3 spaces each: two for the hex digits and one for the separator) so the ASCII column remains aligned. Implement the padding logic. |
| `06-integration-and-edge-cases.md` | Wire together all components. Test cases: empty file, 1-byte file, exactly-16-byte file, 17-byte file, a binary file with all byte values 0–255, a text file. Add command-line argument handling for filename vs stdin. Compare output against `hexdump -C` on the same file — they should match. |

---

### Project: Memory Inspector

**Scope:** A program that, given a pointer and a size, prints the raw bytes at that address along with type interpretations: as `uint8_t` array, as `uint32_t` (little-endian and big-endian), as IEEE-754 `float`, as a null-terminated string if valid. The goal is to make the relationship between raw bytes and typed values visible at runtime.

**What it teaches:** Pointer casting, type punning via `memcpy`, endianness, the difference between a value's bits and its typed interpretation, and the dangers of strict aliasing.

| File | Content |
|---|---|
| `00-what-the-memory-inspector-does.md` | Motivation: when debugging low-level code, you need to see the raw bytes at a location and understand every possible interpretation of those bytes. Design the interface: `inspect(const void *ptr, size_t len)` prints a table of interpretations. Manual example: for the bytes `0x41 0x42 0x43 0x00`, the interpretations are: `uint8_t` array `{65, 66, 67, 0}`, ASCII string `"ABC"`, `uint32_t` little-endian `0x00434241`, float (same bits interpreted as IEEE-754). |
| `01-casting-pointers-to-bytes.md` | `const unsigned char *bytes = (const unsigned char *)ptr`. Why `unsigned char *`: it is the only pointer type for which the strict aliasing rule does not apply. Accessing any object through `unsigned char *` is always defined. Print the raw bytes in hex. |
| `02-interpreting-bytes-as-integers.md` | The correct way to read N bytes as a `uint32_t` without strict aliasing UB: `uint32_t val; memcpy(&val, ptr, 4)`. Show why `*(uint32_t *)ptr` is UB unless `ptr` is known to hold a `uint32_t` (alignment and strict aliasing). Implement both little-endian and big-endian reconstruction: manually shift and OR the bytes together for a portable result. |
| `03-interpreting-bytes-as-a-float.md` | Read 4 bytes into a `uint32_t` with `memcpy`, then read those same bytes into a `float` with another `memcpy`. Decode the float's fields manually: extract sign, exponent, and mantissa using bit shifts and masks. Print the field values. Compare against the `float`'s printed value. |
| `04-string-interpretation.md` | Check if the bytes form a valid null-terminated string: every byte before the null terminator must be in the printable range (or acceptable control characters). Walk the bytes looking for a null terminator within `len` bytes. If found and all bytes are printable, print the string interpretation. If not found: report "no null terminator within range." |
| `05-struct-introspection.md` | Use the inspector on a struct: define a struct with mixed field types, take `&mystruct` and `sizeof(mystruct)`, pass to `inspect`. Identify which bytes correspond to which fields. Identify the padding bytes (they will have unpredictable values). Connect to the alignment rules from Stage 6. |
| `06-integration-and-live-demonstration.md` | Demonstrate the inspector on: a stack-allocated `int`, a heap-allocated `double`, a string literal (shows the bytes in the text segment), the struct from the previous file, and an array of `float`. For each, predict the byte values before running, then verify. |

---

### Project: Custom `malloc`

**Scope:** Implement a working heap allocator that supports `malloc`, `free`, and `realloc`. The allocator manages a fixed-size arena obtained with `mmap`. Uses an explicit doubly-linked free list with first-fit placement, block splitting, and immediate coalescing.

**What it teaches:** Free list mechanics, block header design, pointer arithmetic inside a memory region, coalescing logic, fragmentation, and the invariants that must hold for the allocator to be correct.

| File | Content |
|---|---|
| `00-design-before-code.md` | The requirements: `my_malloc(size)`, `my_free(ptr)`, `my_realloc(ptr, size)`. The arena: a 1 MB region obtained with a single `mmap` call at startup. The constraints: no recursion (the allocator cannot call itself), no use of the system `malloc`. Design every data structure before writing a line of code. |
| `01-the-block-header-struct.md` | Define `block_header`: `size_t size` (total block size including header), `int is_free`, `block_header *next`, `block_header *prev`. Compute `sizeof(block_header)`. Diagram of a block in memory: the header bytes, then the usable bytes, then the next block's header immediately adjacent. The "payload pointer" is `(char *)block + sizeof(block_header)`. The invariant: `(block_header *)((char *)payload - sizeof(block_header))` recovers the header from the payload pointer. |
| `02-initializing-the-arena.md` | `mmap` the arena. Write one free block header covering the entire arena minus one header's worth of overhead. The initial state: one free block, the doubly-linked free list with one node. Diagram. The sentinel approach: a zero-size allocated block at the very end of the arena to simplify boundary conditions. |
| `03-implementing-malloc.md` | First-fit search: walk the free list. For each free block, check if its size is large enough (requested size + header size). If not, continue. If yes: split the block if the remainder is large enough to form a useful free block (minimum: header size + 1 byte). Mark the block as allocated. Remove it from the free list. Return the payload pointer. Diagram each step. |
| `04-implementing-free.md` | Recover the header from the payload pointer. Mark the block as free. Insert it into the free list. Coalesce: check the physically adjacent block on the right — is it free? If so, merge: add its size to the current block and remove it from the free list. Check the block on the left — is it free? If so, let the left block absorb the current block. Diagram each coalescing case. |
| `05-implementing-realloc.md` | `my_realloc(ptr, new_size)`: get the current block's size. If `new_size` fits in the current block, return the same pointer. If the block immediately to the right is free and their combined size is sufficient, extend in place: merge the right block into the current block, split if needed. Otherwise: `my_malloc(new_size)`, `memcpy` the data, `my_free(ptr)`, return the new pointer. The correct temporary-pointer pattern to avoid leaking on NULL return. |
| `06-heap-invariants-and-testing.md` | The allocator's invariants: every byte in the arena is covered by exactly one block header; adjacent free blocks never exist without coalescing (immediate coalescing invariant); the free list contains exactly the free blocks. Write a `heap_check()` function that walks the arena and verifies all invariants. Run it after every `malloc` and `free` in tests. |
| `07-fragmentation-demonstration.md` | Construct a sequence of allocations and frees that maximally fragments the heap: allocate 100 blocks of alternating sizes, free every other block, then attempt to allocate a large block that would fit if the heap were contiguous but does not fit in any single fragment. Show the heap state before and after. Discuss the fix: coalescing only helps adjacent blocks; non-adjacent fragmentation is inherent. |
| `08-debugging-and-sanitizing.md` | Introduce three intentional bugs: a double-free, an off-by-one in the split condition, and a missing coalescing case. Run the heap checker after each bug-triggering operation. Show the exact failure output. Fix each bug and explain why it occurred. Enable ASan on the test binary and show the overlap with what the heap checker caught. |

---

### Project: Stack Visualizer

**Scope:** A program that inspects and prints its own call stack at runtime by walking stack frames using the frame pointer. Prints each frame's address, the return address, the function name (via `dladdr`), and the values of local variables at known offsets.

**What it teaches:** Stack frame layout in practice, frame pointer chaining, the relationship between C source and machine code, `dladdr` for symbol resolution, and the real cost of `-fomit-frame-pointer`.

| File | Content |
|---|---|
| `00-design-and-goals.md` | What the visualizer will produce: for each frame on the call stack, print the frame's base address, the return address, the function name, and any local variables we can identify. Show example output. The limitations: we can only walk frames if the program was compiled with frame pointers (`-fno-omit-frame-pointer`). Without them, frame pointer chaining does not work. |
| `01-reading-the-frame-pointer.md` | On x86-64, `rbp` holds the current frame pointer. Reading it in C: `register unsigned long rbp; asm("mov %%rbp, %0" : "=r"(rbp));` or `__builtin_frame_address(0)`. The frame pointer points to the saved previous frame pointer. The return address is stored at `rbp + 8` (the 8 bytes above the saved frame pointer). Diagram of the frame layout. |
| `02-walking-the-frame-chain.md` | The frame chain: `rbp → [saved rbp | return address | locals]`. The next frame's `rbp` is the value stored at the current `rbp`. Walk the chain in a loop until `rbp` is null or below the stack's base address. Print the frame pointer and return address at each level. |
| `03-resolving-function-names.md` | `dladdr(return_address, &info)` (from `<dlfcn.h>`, requires linking with `-ldl`) fills a `Dl_info` struct with the nearest symbol name and its address. Print `info.dli_sname` (the function name) for each return address. The caveat: only works for symbols in shared libraries or the main executable if it was compiled with `-rdynamic`. |
| `04-printing-local-variables.md` | For a specific known function (one we write ourselves), we know the offsets of local variables in the frame from the frame pointer. Add an annotation mechanism: a function registers its variable offsets at entry by writing them into a thread-local array. The visualizer reads this array when it encounters that frame. Print each variable's name, offset, and current value. |
| `05-demonstrating-recursion.md` | Call the visualizer from inside a recursive function at depth 5. Show 5 stack frames for the same function, each with a different value of `n`. Confirm that each frame is at a different address and holds independent state. |
| `06-comparing-with-and-without-frame-pointer.md` | Compile the same test program twice: once with `-fno-omit-frame-pointer` (the default for `-O0`), once with `-O2` (which may omit the frame pointer). Show the frame chain walk failing in the second case. Explain why production binaries are harder to debug and why debug builds restore the frame pointer. |

---

### Project: Struct Layout Analyzer

**Scope:** A program that, given a struct definition (represented as a metadata array at runtime), computes and prints the compiler's actual layout: each field's offset, size, alignment requirement, padding before and after, and the struct's total padded size. Predicts the layout from first principles and verifies against `offsetof` and `sizeof`.

**What it teaches:** Applying the alignment rules mechanically, computing padding from first principles, connecting `offsetof` to the alignment algorithm, and developing intuition for field reordering.

| File | Content |
|---|---|
| `00-design-and-goals.md` | The analyzer takes an array of `{field_name, type_size, type_alignment}` tuples and produces a layout table. Show example output: a table with columns for field name, offset, size, alignment, and padding. The analyzer also computes the optimal field order (minimal total size) and the space savings from reordering. |
| `01-the-alignment-algorithm.md` | Implement the algorithm that the compiler uses: for each field, if the current offset is not a multiple of the field's alignment, add padding bytes until it is. The total struct size must be padded to a multiple of the maximum alignment in the struct. Implement this as a function that takes the field list and returns a layout. |
| `02-predicting-vs-measuring.md` | For a set of test structs, run the prediction algorithm, then verify against the actual `offsetof` values using a macro-generated table. Show the comparison. Any mismatch indicates either a bug in the algorithm or a compiler extension (packed struct, `__aligned__`, etc.). |
| `03-the-field-reorder-optimizer.md` | Implement a greedy algorithm for reordering fields to minimize total size: sort fields by alignment requirement in descending order. This is not always optimal (NP-hard in the general case) but is a good heuristic. Show the optimal layout and the space savings compared to the original order. |
| `04-visualizing-padding-bytes.md` | Print a byte-by-byte diagram of the struct layout where each field occupies labeled columns and padding bytes are shown explicitly as `[pad]`. Make the visualization clear enough that the learner can see at a glance where waste occurs. |
| `05-integration-with-real-structs.md` | Apply the analyzer to five real-world struct definitions: a network packet header, a file descriptor table entry, a typical linked list node, a color (RGBA) struct, and a struct from a real C project. For each, report the actual vs optimal size and the percentage savings from reordering. |

---

### Project: Pointer-Based Dynamic Array

**Scope:** Implement a type-erased dynamic array (like C++'s `std::vector`) in C using `void *` for the element buffer, manual size tracking, and `realloc` for growth. Provide `push_back`, `get`, `set`, `remove_at`, and `destroy` operations. The implementation must handle arbitrary element sizes.

**What it teaches:** Dynamic resizing, the doubling growth strategy and its amortized cost, type-erased pointer arithmetic, `memmove` for element shifting, and safe `realloc` patterns.

| File | Content |
|---|---|
| `00-design-before-code.md` | The interface: `DynArray *da_create(size_t elem_size)`, `void da_push(DynArray *da, const void *elem)`, `void *da_get(DynArray *da, size_t index)`, `void da_set(DynArray *da, size_t index, const void *elem)`, `void da_remove(DynArray *da, size_t index)`, `void da_destroy(DynArray *da)`. The `DynArray` struct fields: `void *data`, `size_t elem_size`, `size_t len`, `size_t cap`. Memory layout diagram. |
| `01-creating-and-destroying.md` | `da_create`: allocate the struct, set `len = 0`, `cap = INITIAL_CAP` (8), `malloc` `cap * elem_size` bytes for `data`. `da_destroy`: `free(data)`, `free(da)`. The invariant: `data` points to a valid allocation of at least `cap * elem_size` bytes. |
| `02-push-and-growth.md` | `da_push`: if `len == cap`, grow. Growth: double `cap`, `tmp = realloc(data, new_cap * elem_size)`, check for NULL before assigning to `data`. After potential growth, copy the new element into `data + len * elem_size` using `memcpy`. Increment `len`. The amortized O(1) analysis: show the total copy count for N pushes is 2N (geometric series). |
| `03-get-and-set.md` | `da_get(da, i)`: return `da->data + i * da->elem_size`. The returned `void *` points directly into the buffer. Bounds check: if `i >= da->len`, return NULL or abort. `da_set(da, i, elem)`: bounds check, then `memcpy` `elem_size` bytes from `elem` into `da->data + i * da->elem_size`. Why `memcpy` and not assignment: the array is type-erased; the compiler does not know the element type. |
| `04-remove-at.md` | `da_remove(da, i)`: to preserve order, shift all elements after index `i` one position left. `memmove(da->data + i * da->elem_size, da->data + (i+1) * da->elem_size, (da->len - i - 1) * da->elem_size)`. Why `memmove` and not `memcpy`: the source and destination regions overlap when elements are shifted left within the same buffer. Decrement `len`. Diagram the before/after memory state. |
| `05-type-safe-wrapper-macros.md` | The type-erased interface requires casts at every call site. Define macros that add a thin type-safe layer: `#define DA_PUSH(da, T, val) do { T _tmp = (val); da_push(da, &_tmp); } while(0)` and `#define DA_GET(da, T, i) (*(T *)da_get(da, i))`. Show how the macros eliminate the cast noise while preserving the type-erased implementation. |
| `06-testing-and-sanitizing.md` | Test suite: push 1000 integers, verify values and indices; remove every even-indexed element, verify the remaining elements; push elements up to 5 resize events, verify the capacity doubles correctly; out-of-bounds get returns NULL; `da_destroy` with ASan enabled shows no leaks. Show ASan clean output. Introduce one intentional use-after-`da_destroy` access and show the ASan report. |

---

## Learning Progression Rationale

The stage order is determined by one constraint: each stage must be fully explainable using only concepts from prior stages.

**Stage 0** (Bits and Bytes) establishes the physical substrate. Nothing in this series can be understood without it: integers are bit patterns, floats are bit patterns, pointers are bit patterns. The learner must be comfortable reading and writing hex before any typed value is introduced.

**Stage 1** (Integers) uses only bits and addresses. It introduces the problem of negative representation and solves it three ways, keeping only the correct solution. It ends with bitwise operations — the primitive tools for field extraction, used in every subsequent stage.

**Stage 2** (Floating Point) depends on binary representation and bitwise operations. The exponent field extraction is a direct application of bitmasks. The mantissa reconstruction is binary fixed-point. No pointers are needed yet.

**Stage 3** (Memory Model) is placed before pointers because a pointer is meaningless without an address space to point into. The learner must understand virtual addressing, page mapping, and address space layout before "what does this pointer point to" has a complete answer.

**Stage 4** (Pointers) can now be built entirely from addresses. A pointer is an integer whose value is a virtual address in the process's address space. Dereferencing reads bytes from that address.

**Stage 5** (Arrays and Pointer Arithmetic) requires pointers. It is placed after pointers rather than before them, contrary to many textbooks, because teaching arrays first encourages the misconception that `arr` and `&arr[0]` are the same thing.

**Stage 6** (Structs and Layout) requires understanding alignment (from Stage 0), sizeof for primitive types (from Stage 1), and pointer arithmetic (from Stage 4–5). The padding calculation is mechanical application of alignment rules to sequential field offsets.

**Stage 7** (Stack and Function Calls) requires pointers (the stack pointer and frame pointer are pointers), address space layout (the stack is a region of the address space), and struct layout (a stack frame is a struct laid out by the ABI). It is not placed earlier because the ABI calling convention references register usage, which requires some comfort with machine-level concepts built in prior stages.

**Stage 8** (Heap and Allocation) requires everything before it: the block header is a struct, the free list is a linked list accessed through pointers, the arena is a region in the address space, alignment applies to returned pointers (malloc guarantees max-align alignment).

**Stage 9** (Undefined Behavior) is placed last because UB only makes sense in context. Signed overflow UB requires understanding two's complement and integer ranges. Strict aliasing UB requires understanding pointer types. Out-of-bounds UB requires understanding array layout. Use-after-free UB requires understanding heap allocation. Each UB type becomes concrete only after its prerequisites are established.

---

## Reference Material

Every claim in the series that is standard-defined, ABI-specific, or architecture-specific must cite one of these:

| Topic | Source |
|---|---|
| C language (integers, UB, types) | C17 standard draft (N2176): https://www.open-std.org/jtc1/sc22/wg14/www/docs/n2176.pdf |
| Integer arithmetic, overflow | cppreference: https://en.cppreference.com/w/c/language/arithmetic_types |
| IEEE-754 floating point | IEEE Std 754-2019: https://ieeexplore.ieee.org/document/8766229 |
| IEEE-754 accessible reference | What Every Computer Scientist Should Know About Floating-Point Arithmetic (Goldberg): https://docs.oracle.com/cd/E19957-01/806-3568/ncg_goldberg.html |
| x86-64 calling convention | System V AMD64 ABI: https://gitlab.com/x86-psABIs/x86-64-ABI |
| Linux memory layout | Linux man-pages, proc(5): https://man7.org/linux/man-pages/man5/proc.5.html |
| Virtual memory, mmap | Linux man-pages: https://man7.org/linux/man-pages/man2/mmap.2.html |
| malloc/free semantics | cppreference: https://en.cppreference.com/w/c/memory/malloc |
| Struct layout, offsetof | cppreference: https://en.cppreference.com/w/c/types/offsetof |
| AddressSanitizer | https://clang.llvm.org/docs/AddressSanitizer.html |
| UBSan | https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html |
| Allocator design | Doug Lea's malloc: http://gee.cs.oswego.edu/dl/html/malloc.html |
| Deep treatment of memory | "The Linux Programming Interface" (Kerrisk), Chapters 6, 7, 48 |
| Two's complement | "Hacker's Delight" (Warren), Chapter 2 |

---

## What Not to Generate

These are disqualifying errors in any generated file. Treat them as hard failures, not style issues.

- A struct appears without a byte-level memory layout diagram
- A function that can return an error has its return value unchecked in the examples
- Signed integer overflow is described as "wrapping" without the UB label
- A pointer is described as "pointing to a variable" without clarifying that it holds an address and dereferencing reads bytes at that address
- The words "simply", "just", "obviously", "of course", or "it's easy to" appear anywhere
- A stage introduces a concept without first establishing the problem it solves
- A project file drops a working implementation without prior files building each component
- A float is described as "approximately" storing a value without explaining that the approximation is the nearest IEEE-754 representable value and showing the actual stored bit pattern
- UB is described as "implementation-defined" (they are different categories with different meanings — conflating them is an error)
- Any claim about ABI layout (struct sizes, calling conventions) is stated as universal rather than as specific to a named platform

---

## First File to Generate

Generate the following file first:

`stage-0-bits-and-bytes/00-what-is-memory.md`

This file must establish the physical and conceptual foundation for everything that follows. It must contain:

- A description of RAM as physical hardware: cells, voltages, and the mapping to bits
- Why the number two matters (two stable voltage levels, not ten)
- The address as an index: RAM as a giant flat array of bytes, each byte at a numbered location
- An ASCII diagram of a small memory array showing address and byte content side by side
- The distinction between RAM (volatile, fast, temporary) and storage (non-volatile, slow, persistent)
- The CPU's relationship with RAM: load bytes into registers, operate, store results back
- Why the CPU cannot operate on memory directly — only on register contents
- Cache as a layer between registers and RAM: defined here only well enough to prevent confusion, not deeply explored
- `[WHAT BEGINNERS ASSUME]`: "variables are named boxes the computer keeps track of" — the correct model: variables are source-level names; the compiled program only sees addresses
- A worked example: `int x = 42;` — what address it gets (some stack address, illustrated symbolically), what bytes are written there (four bytes for a 32-bit int), what their values are (0x2A 0x00 0x00 0x00 on a little-endian machine — the value 42 in hex is 0x2A), and why the bytes are in that order (endianness, forward-referenced to Stage 1)
- Three exercises that require the learner to draw memory diagrams, not just answer conceptual questions
