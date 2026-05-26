# 6.02 — Alignment Rules

## The Problem This File Solves

A multi-byte value must be stored at an address that is a multiple of its **alignment** — its natural-size boundary. `int` (4 bytes) must be at an address divisible by 4. `double` (8 bytes) at an address divisible by 8. This rule, called **natural alignment**, is enforced by the hardware on some architectures and strongly preferred on all of them. It is the reason structs have padding. This file states the rules.

---

## Natural Alignment

For each primitive type, the alignment requirement is:

| Type        | Size | Alignment |
|-------------|------|-----------|
| `char`      | 1    | 1         |
| `short`     | 2    | 2         |
| `int`       | 4    | 4         |
| `long`      | 8 (Linux) / 4 (Windows) | same as size |
| `long long` | 8    | 8         |
| `float`     | 4    | 4         |
| `double`    | 8    | 8         |
| `void *`    | 8    | 8         |

The rule: **alignment equals size for primitive types up to 8 bytes**. For larger types (a 16-byte SIMD vector, a `__int128`), alignment may equal size or be capped at 8/16 depending on the ABI.

For a struct, the alignment is the **maximum alignment of any field**. For an array, the alignment equals the alignment of the element type.

You can query alignment with `_Alignof(type)`:

```c
_Alignof(char);          // 1
_Alignof(short);         // 2
_Alignof(int);           // 4
_Alignof(double);        // 8
_Alignof(struct Point);  // 4 (if Point has only ints)
```

---

## Why Alignment Matters

Two reasons:

### 1. Hardware Requirements

Some CPUs (older ARM, MIPS, SPARC) **trap** on misaligned access: reading a `int` from address `0x1001` causes a fault. The program crashes. Stricter alignment rules apply to vector operations (SIMD) even on x86.

x86-64 is more forgiving: misaligned access usually succeeds but is slower. The CPU performs two loads if a 4-byte value crosses an 8-byte cache line boundary, doubling memory cost.

### 2. Compiler Assumes Aligned

The compiler emits load and store instructions that *assume* alignment. On x86-64, the basic `mov` instruction works fine misaligned, but vectorized instructions (`movaps`, `movapd`) require aligned operands and fault otherwise. The compiler chooses these based on the type's alignment.

If you create a misaligned pointer (e.g., by casting `char *` to `int *` at an odd address) and dereference, the compiler may emit a fast-path aligned instruction that crashes.

> **[UNDEFINED BEHAVIOR]**
>
> Accessing a value through a pointer that does not satisfy the type's alignment requirement is undefined behavior in C. In practice, on x86-64 it usually works (with a performance penalty); on ARM strict-alignment, it can fault. UBSan detects this with `-fsanitize=alignment`.

---

## The Field Alignment Rule

Inside a struct, each field is placed at an offset that satisfies its alignment:

> **Each field's offset must be a multiple of that field's alignment.**

If the offset where a field would naturally go (after the previous field) is not a multiple of its alignment, the compiler inserts padding bytes to advance to the next valid offset.

Example:

```c
struct Mixed {
    char  a;       // offset 0, size 1.    next would be offset 1.
    int   b;       // alignment 4. offset 1 is not a multiple of 4. Insert 3 padding bytes.
                   //                       offset 4 is a multiple of 4. Place b here.
                   //                       size 4. next would be offset 8.
    char  c;       // alignment 1. offset 8 is a multiple of 1. Place c.
                   //                       size 1. next would be offset 9.
};
```

After the last field, the struct's total size must be a multiple of the struct's overall alignment (= the max alignment of any field, which is 4 here). Offset 9 is not a multiple of 4. Insert 3 padding bytes to advance to 12.

Final layout:

```
Offset  Size  Content
0       1     a
1       3     (padding)
4       4     b
8       1     c
9       3     (trailing padding)
```

`sizeof(struct Mixed) = 12`.

---

## The Trailing Padding Rule

> **The struct's total size must be a multiple of the struct's alignment (= max field alignment).**

Why: so that an array of structs has every element aligned correctly. If `sizeof(struct Mixed)` were 9 (no trailing padding), then `arr[0]` would be at offset 0, `arr[1]` at offset 9 — and the `int b` of `arr[1]` would be at offset 13, not a multiple of 4. Misaligned.

The trailing padding ensures that "next element" remains aligned for every type the struct contains. It's a global constraint on the size, not just on individual fields.

---

## Why Alignment Equals Size (For Most Types)

The natural-alignment rule has a clear hardware motivation: a memory access to a 4-byte value that doesn't cross an 8-byte boundary takes one bus transaction. If the value crosses a boundary, it takes two. Aligning to its size ensures it fits within one boundary.

For 8-byte values on a 64-bit system, the same applies — align to 8 to fit within one 64-bit memory access.

For values larger than the bus width (16-byte SIMD vectors, on a 64-bit bus), the alignment caps somewhere — typically at 16 on x86-64 (the cache line size, or the maximum that the CPU's load/store unit handles in one cycle).

---

## Computing Field Offsets

The algorithm the compiler uses:

```
offset = 0
for each field in declaration order:
    if offset is not a multiple of alignof(field.type):
        offset = round_up(offset, alignof(field.type))
    place field at offset
    offset += sizeof(field.type)
struct_alignment = max(alignof(every field.type))
struct_size = round_up(offset, struct_alignment)
```

Where `round_up(x, n) = ((x + n - 1) / n) * n` = smallest multiple of `n` that is `>= x`.

This is what the next file's project (the Struct Layout Analyzer) implements.

---

## A More Complex Example

```c
struct Mixed2 {
    char    a;     // offset 0, size 1
    double  b;     // align 8. offset 1 is not multiple of 8. Pad 7 bytes. Place at 8. Size 8.
    int     c;     // align 4. offset 16 is multiple of 4. Place at 16. Size 4.
    char    d;     // align 1. offset 20. Place at 20. Size 1.
};
```

After all fields: offset 21. Struct alignment = max(1, 8, 4, 1) = 8. Round up 21 to nearest multiple of 8: 24.

```
Offset  Size  Content
0       1     a
1       7     (padding)
8       8     b
16      4     c
20      1     d
21      3     (trailing padding)
```

`sizeof(struct Mixed2) = 24`. The 11 bytes of padding (7 + 3) outweigh the 14 bytes of data (1 + 8 + 4 + 1). Bad field ordering wastes space.

We'll see in `04-why-field-order-matters.md` how to fix this by reordering.

---

## Manual Alignment Specifications

C11 introduced `_Alignas` to request a specific alignment:

```c
struct Aligned {
    _Alignas(16) char buf[64];     // request 16-byte alignment for buf
};
```

This is useful when:

- Interfacing with SIMD code that requires 16- or 32-byte aligned buffers.
- Aligning to a cache line (typically 64 bytes) for performance.
- Matching hardware register layouts.

GCC and Clang also support `__attribute__((aligned(N)))`.

The compiler will satisfy at least the requested alignment; it may use a stricter one if needed for natural alignment.

---

## Querying Alignment

```c
_Alignof(type)          // alignment of the type
alignof(type)           // <stdalign.h>; same as _Alignof
```

For a struct, this is the maximum alignment of any field. For an array, it's the alignment of the element type. For a primitive, the natural alignment.

These are compile-time constants — usable in `static_assert`, switch cases, array sizes.

---

## Exercises

**Exercise 6.2.1** — State the alignment of each type on x86-64 Linux:

```
char, short, int, long, long long, float, double, void *, int *, char *
```

**Exercise 6.2.2** — For each struct, compute by hand the byte offset of each field, the trailing padding, and the total size:

```c
struct A { char a; short b; int c; };
struct B { short a; char b; int c; };
struct C { int a; char b; short c; };
struct D { double a; int b; char c; };
struct E { char a; char b; char c; char d; };
```

Verify each with `sizeof` and `offsetof`.

**Exercise 6.2.3** — Why does the trailing padding exist? Construct a struct where removing the trailing padding would cause misalignment in an array of those structs. Compute the offset of `arr[1].field` with and without trailing padding.

**Exercise 6.2.4** — Use `_Alignas` to force a struct to have 64-byte alignment. Print `_Alignof` and `sizeof` to verify.

**Exercise 6.2.5** — On Windows x64, `long` is 4 bytes (not 8 as on Linux). For the struct `struct Foo { int a; long b; }`, what is `sizeof` on Linux vs Windows? Why?

---

Next: `03-padding-inserted-by-the-compiler.md` — the exact padding rules in detail, with diagrams.
