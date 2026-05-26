# 6.01 — Struct Field Offsets

## The Problem This File Solves

Each field in a struct is at a specific byte offset from the struct's start. The `offsetof` macro reports this offset. Understanding offsets is the foundation for understanding padding (next file), and for writing code that reads or writes binary formats directly. This file establishes the concept and shows the values for some simple structs (without yet explaining the padding values, which will be derived in `02` and `03`).

---

## What `offsetof` Does

```c
#include <stddef.h>

struct Point {
    int x;
    int y;
};

offsetof(struct Point, x);     // 0
offsetof(struct Point, y);     // 4
```

`offsetof(type, field)` is a compile-time constant: the byte offset of `field` within `type`. The first field is always at offset 0. Subsequent fields are at offsets determined by the layout rules.

`offsetof` is a macro defined in `<stddef.h>`. It works on any struct type and any field name.

---

## Why Offsets Matter

The compiler uses offsets to translate field access into pointer arithmetic:

```c
struct Point pt;
pt.y = 10;
```

The compiler emits roughly: "store 10 at address `&pt + 4`." The `+ 4` is the offset of `y`, baked in at compile time.

Field access is therefore a single memory operation at a known offset. No runtime lookup of field names.

This is also why struct access can be optimized aggressively. The compiler knows every field's offset and size; it can reorder, combine, or eliminate accesses freely (within strict aliasing rules — Stage 9.05).

---

## Worked Example: A Simple Struct

```c
struct Triple {
    int a;
    int b;
    int c;
};
```

Three 4-byte ints, all aligned to 4 bytes. No padding needed. Layout:

```
Offset  Size  Field
0       4     a
4       4     b
8       4     c
```

`sizeof(struct Triple) = 12`. `offsetof(struct Triple, a) = 0`. `offsetof(struct Triple, b) = 4`. `offsetof(struct Triple, c) = 8`.

For a variable `struct Triple t` at address `0x1000`:

```
Address    Bytes (little-endian)        Field
0x1000     03 00 00 00                   t.a = 3
0x1004     04 00 00 00                   t.b = 4
0x1008     05 00 00 00                   t.c = 5
```

The bytes of each field are adjacent. No gaps. This is what we want when all fields have the same alignment.

---

## A Mixed Struct (Surprise Padding)

```c
struct Mixed {
    char  a;
    int   b;
    char  c;
};
```

Three fields: a 1-byte `char`, a 4-byte `int`, a 1-byte `char`. Total size of the fields: 6 bytes. But:

```
sizeof(struct Mixed);        // 12 on x86-64, not 6!
offsetof(struct Mixed, a);   // 0
offsetof(struct Mixed, b);   // 4 (not 1)
offsetof(struct Mixed, c);   // 8
```

There are **3 bytes of padding** between `a` and `b`, and **3 more bytes of padding** after `c`. Total size is 12.

Why? Because the int `b` requires 4-byte alignment, and at offset 1 (just after the byte `a`), it would be misaligned. The compiler inserts padding to align it to offset 4. And the total struct size must be a multiple of the largest alignment requirement (4), so 3 more bytes of padding bring it to 12.

The next file derives these rules. For now, just observe: `offsetof` doesn't lie. The compiler inserts padding to satisfy alignment, and `offsetof` reflects the actual layout.

---

## `offsetof` Is Compile-Time

You can use `offsetof` in `static_assert`s, switch cases, or array sizes:

```c
static_assert(offsetof(struct Mixed, b) == 4, "struct layout changed");
```

This is useful when you depend on a particular layout (e.g., when interfacing with hardware or a binary format) and want to catch unintended changes.

---

## Practical Use: Casting Within Structs

If you have a pointer to a field, you can compute the address of the containing struct:

```c
struct Item {
    int id;
    char name[32];
    int value;
};

int *p = &item.value;
struct Item *container = (struct Item *)((char *)p - offsetof(struct Item, value));
```

This is the **container-of** pattern, used in the Linux kernel as the `container_of` macro:

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

It lets you embed a struct (or a struct-shaped header) inside another and recover the outer struct from a pointer to its field. Used heavily in intrusive data structures (linked lists where the link is a field of the contained type).

---

## Field Offsets and Memory Layout: One More Look

```c
struct Record {
    int    id;
    double timestamp;
    char   tag;
};
```

Predicted layout on x86-64 (we'll derive in the next files):

```
Offset  Size  Field
0       4     id
4       4     (padding)
8       8     timestamp
16      1     tag
17      7     (padding to make sizeof a multiple of 8)
```

`sizeof(struct Record) = 24`. Yes — 24, not 13.

The `int id` is 4 bytes. `double timestamp` needs 8-byte alignment, so 4 padding bytes are inserted at offset 4 to bring `timestamp` to offset 8. After `timestamp` (at offset 16), the `char tag` is 1 byte. The total so far is 17 bytes, but the struct must be aligned to the largest member's alignment (8 bytes for double), so 7 more bytes of padding bring the total to 24.

`offsetof(struct Record, tag) == 16`. The compiler skipped over the padding.

---

## Why Not Just Use Numbers?

You might be tempted to compute offsets manually:

```c
char *p = (char *)&record;
*(int *)(p + 4) = 99;        // bypass the "id" field name, use offset directly
```

This works in principle but:

- It's brittle: if the struct's layout changes, the hardcoded offset is wrong.
- The compiler can't optimize as freely.
- It violates strict aliasing rules in some cases.

Always use field access (`record.id` or `record->id`) when you have a struct in scope. Use `offsetof` when you need to compute the offset symbolically (e.g., for `container_of`).

---

## Reading Offsets with a Macro

A diagnostic macro:

```c
#define PRINT_OFFSET(type, field) \
    printf("offsetof(%s, %s) = %zu, size = %zu\n", \
           #type, #field, offsetof(type, field), sizeof(((type *)0)->field))
```

Use:

```c
PRINT_OFFSET(struct Mixed, a);
PRINT_OFFSET(struct Mixed, b);
PRINT_OFFSET(struct Mixed, c);
```

Output (on x86-64):

```
offsetof(struct Mixed, a) = 0, size = 1
offsetof(struct Mixed, b) = 4, size = 4
offsetof(struct Mixed, c) = 8, size = 1
```

The `sizeof(((type *)0)->field)` trick gives you the size of a field without needing an instance. The `(type *)0` is a "fake" null pointer; the `->field` is never dereferenced (only its sizeof is taken).

---

## Field Offsets Are Implementation-Defined

The C standard requires:

- The first field is at offset 0.
- Fields are laid out in declaration order.
- The compiler may insert padding between fields and after the last field.

The standard does *not* require:

- The padding amounts (the compiler decides based on alignment rules; Stage 6.02).
- The total size (depends on padding).

In practice, all C compilers on x86-64 Linux follow the System V AMD64 ABI, which mandates specific alignment rules. So layouts are predictable on this platform.

> **[IMPLEMENTATION DEFINED]**
>
> Struct layout details (specifically padding amounts and alignment) are governed by the platform's ABI, not the C standard. x86-64 Linux follows System V AMD64; Windows x64 follows the Microsoft ABI (slightly different); ARM has its own. Code that depends on a specific layout should use `static_assert` to verify offsets.

---

## Exercises

**Exercise 6.1.1** — For each struct, predict `sizeof` and `offsetof` of each field. Verify with code:

```c
struct A { int x; };
struct B { char a; char b; char c; };
struct C { int x; int y; };
struct D { char a; int b; };
struct E { int a; char b; };
struct F { char a; double b; };
```

**Exercise 6.1.2** — Write a `PRINT_LAYOUT(type, field1, field2, ...)` macro that prints the layout of a struct. (Hint: you may need variadic macros from C99.)

**Exercise 6.1.3** — Implement `container_of` (or copy from above) and demonstrate it: define `struct List { int x; struct ListNode link; }`, then given a pointer to a `link`, recover a pointer to the containing `List`.

**Exercise 6.1.4** — Compute by hand the layout of:

```c
struct Big {
    char    a;
    int     b;
    char    c;
    double  d;
    char    e;
};
```

State the offsets, padding amounts, and total size. Then verify with code.

**Exercise 6.1.5** — Why does the compiler use `offsetof(struct Foo, field)` rather than just remembering the field's offset at runtime? Explain in terms of compile-time constants and code generation.

---

Next: `02-alignment-rules.md` — the per-type alignment requirements that drive padding.
