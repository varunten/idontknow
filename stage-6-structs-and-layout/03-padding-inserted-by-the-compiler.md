# 6.03 — Padding Inserted by the Compiler

## The Problem This File Solves

The previous file stated the alignment rule. Now we apply it: walk through the compiler's algorithm for inserting padding bytes between fields and at the end of the struct. After this file, you can predict the exact byte layout of any struct on x86-64 Linux from inspection.

---

## The Algorithm

```
offset = 0
struct_alignment = 1
for each field in declaration order:
    field_alignment = alignof(field.type)
    struct_alignment = max(struct_alignment, field_alignment)

    # Insert padding if current offset is not aligned for this field
    if offset % field_alignment != 0:
        padding = field_alignment - (offset % field_alignment)
        offset += padding   # padding bytes are now between previous field and this one

    # Place the field
    field.offset = offset
    offset += sizeof(field.type)

# Trailing padding so the total size is a multiple of struct_alignment
if offset % struct_alignment != 0:
    offset += struct_alignment - (offset % struct_alignment)

struct_size = offset
```

Three steps per field: figure out the alignment, possibly add padding, place the field. After all fields, add trailing padding.

---

## Worked Example 1: `struct Mixed`

```c
struct Mixed {
    char  a;
    int   b;
    char  c;
};
```

Step through:

```
offset = 0, struct_alignment = 1

Field a:
    field_alignment = 1
    struct_alignment = max(1, 1) = 1
    0 % 1 == 0, no padding
    a is at offset 0
    offset = 0 + 1 = 1

Field b:
    field_alignment = 4
    struct_alignment = max(1, 4) = 4
    1 % 4 == 1, need padding = 4 - 1 = 3
    insert 3 bytes of padding; offset = 4
    b is at offset 4
    offset = 4 + 4 = 8

Field c:
    field_alignment = 1
    struct_alignment = max(4, 1) = 4
    8 % 1 == 0, no padding
    c is at offset 8
    offset = 8 + 1 = 9

Trailing padding:
    9 % 4 == 1, need padding = 4 - 1 = 3
    offset = 12

struct_size = 12
```

Layout diagram:

```
Offset 0   1   2   3   4   5   6   7   8   9   10  11
       a  pad pad pad  b   b   b   b   c  pad pad pad
       └ char ─┘ └pad┘ └────── int ────┘ └ch┘ └pad┘
```

Total: 12 bytes. 4 bytes of "actual data" (a + b + c = 6 bytes), but with 3 + 3 = 6 bytes of padding.

`sizeof(struct Mixed) = 12`. `offsetof(struct Mixed, a) = 0`. `offsetof(struct Mixed, b) = 4`. `offsetof(struct Mixed, c) = 8`.

---

## Worked Example 2: `struct Bad`

```c
struct Bad {
    char    a;
    double  b;
    int     c;
    char    d;
};
```

Step through:

```
offset = 0, struct_alignment = 1

Field a:
    field_alignment = 1, struct_alignment = 1
    0 % 1 == 0, no padding
    a at offset 0, offset = 1

Field b:
    field_alignment = 8, struct_alignment = 8
    1 % 8 == 1, padding = 8 - 1 = 7
    offset = 8
    b at offset 8, offset = 16

Field c:
    field_alignment = 4, struct_alignment = 8
    16 % 4 == 0, no padding
    c at offset 16, offset = 20

Field d:
    field_alignment = 1, struct_alignment = 8
    20 % 1 == 0, no padding
    d at offset 20, offset = 21

Trailing padding:
    21 % 8 == 5, padding = 8 - 5 = 3
    offset = 24

struct_size = 24
```

Layout: 24 bytes. Data: 1 + 8 + 4 + 1 = 14 bytes. Padding: 7 + 0 + 0 + 3 = 10 bytes. Almost half the struct is padding.

---

## Worked Example 3: Same Fields, Better Order

Same fields as `struct Bad`, ordered from largest alignment to smallest:

```c
struct Good {
    double  b;
    int     c;
    char    a;
    char    d;
};
```

Step through:

```
offset = 0, struct_alignment = 1

Field b:
    field_alignment = 8, struct_alignment = 8
    0 % 8 == 0, no padding
    b at offset 0, offset = 8

Field c:
    field_alignment = 4, struct_alignment = 8
    8 % 4 == 0, no padding
    c at offset 8, offset = 12

Field a:
    field_alignment = 1
    12 % 1 == 0, no padding
    a at offset 12, offset = 13

Field d:
    field_alignment = 1
    13 % 1 == 0, no padding
    d at offset 13, offset = 14

Trailing padding:
    14 % 8 == 6, padding = 8 - 6 = 2
    offset = 16

struct_size = 16
```

`sizeof(struct Good) = 16`, vs `sizeof(struct Bad) = 24`. **Same fields, same data, 33% smaller.**

The savings come from eliminating the interior padding (7 bytes between `a` and `b` in `Bad`). The trailing padding is still there (now 2 bytes instead of 3) but smaller.

We'll cover field ordering optimization in detail in `04-why-field-order-matters.md`.

---

## The Trailing Padding: Why It Must Exist

Consider an array `struct Mixed arr[3]`:

```
arr[0] starts at offset 0
arr[1] starts at offset sizeof(struct Mixed) (= 12)
arr[2] starts at offset 24
```

For `arr[1].b` (the int) to be aligned, the struct's start (offset 12 within the array) plus the field's offset within the struct (4) must yield a multiple of 4. `12 + 4 = 16`, which is a multiple of 4. ✓.

If `sizeof(struct Mixed)` were 9 (no trailing padding), `arr[1]` would start at offset 9. `arr[1].b` would be at offset 9 + 4 = 13, not a multiple of 4. Misaligned.

The trailing padding ensures `sizeof` is a multiple of the struct's alignment, so every element in an array of structs is properly aligned.

---

## Worked Example 4: A Struct With a Struct Field

```c
struct Inner {
    int x;
};

struct Outer {
    char a;
    struct Inner inner;
    char b;
};
```

`struct Inner` has alignment 4 and size 4 (no padding within it). For the outer:

```
Field a (char):
    a at offset 0, offset = 1

Field inner (struct Inner):
    field_alignment = 4 (from Inner)
    struct_alignment = max(1, 4) = 4
    1 % 4 == 1, padding = 3
    inner at offset 4, offset = 8

Field b (char):
    b at offset 8, offset = 9

Trailing padding:
    9 % 4 == 1, padding = 3
    offset = 12

sizeof = 12
```

A struct inside a struct contributes its own alignment requirement. The outer struct is built around it.

---

## Padding Bytes Are Indeterminate

The compiler inserts padding to make alignment work, but **what's in the padding bytes is not specified**. They might be zero (if the struct is zero-initialized), or whatever was on the stack, or whatever the previous use left.

This matters when you:

1. Compare two struct instances byte-by-byte (`memcmp`). The padding bytes may differ even if the visible fields are equal.

   ```c
   struct Mixed a = {1, 2, 3};
   struct Mixed b = {1, 2, 3};
   memcmp(&a, &b, sizeof(struct Mixed));   // may return non-zero!
   ```

   The fields of `a` and `b` are equal, but the padding bytes (which are whatever was in the stack) likely differ.

   Always compare fields explicitly: `a.x == b.x && a.y == b.y && a.z == b.z`.

2. Hash a struct's bytes. Same issue: the hash would include padding garbage.

3. Send a struct over a network or write to a file. The padding bytes leak into the output. This can be a security issue (information leak) and a portability issue (different compilers may pad differently).

Solutions:

- Zero-init the struct (`struct Mixed m = {0};` or `memset(&m, 0, sizeof(m))`). Padding becomes zero, and `memcmp` works for value comparison.
- Use `__attribute__((packed))` (next file's discussion) to eliminate padding for binary I/O.
- Serialize field-by-field explicitly.

---

## Compiler-Specific Behavior

C standard requires:

- The first field is at offset 0.
- Fields are in declaration order.
- Padding may be inserted between and after fields.

C standard does **not** require:

- The exact padding amounts.
- The total `sizeof`.

In practice, all C compilers on a given platform follow the platform's ABI. On x86-64 Linux, this is System V AMD64; on Windows x64, it's the MS ABI. So layouts are predictable per platform, just not portable across platforms.

For portable code (binary file formats, network protocols), don't rely on struct layout — serialize each field with known endianness and size.

---

## Visualizing Padding

A useful diagnostic:

```c
#include <stdio.h>
#include <stddef.h>

#define SHOW(type, field) printf("  %-16s offset %2zu, size %2zu\n", \
    #field, offsetof(type, field), sizeof(((type *)0)->field))

#define LAYOUT(type) do { \
    printf("%s (sizeof = %zu, align = %zu):\n", #type, sizeof(type), _Alignof(type)); \
} while (0)

struct Mixed { char a; int b; char c; };
struct Bad   { char a; double b; int c; char d; };

int main(void) {
    LAYOUT(struct Mixed);
    SHOW(struct Mixed, a);
    SHOW(struct Mixed, b);
    SHOW(struct Mixed, c);

    LAYOUT(struct Bad);
    SHOW(struct Bad, a);
    SHOW(struct Bad, b);
    SHOW(struct Bad, c);
    SHOW(struct Bad, d);
}
```

Output:

```
struct Mixed (sizeof = 12, align = 4):
  a                offset  0, size  1
  b                offset  4, size  4
  c                offset  8, size  1
struct Bad (sizeof = 24, align = 8):
  a                offset  0, size  1
  b                offset  8, size  8
  c                offset 16, size  4
  d                offset 20, size  1
```

Gaps in offsets tell you where padding is.

---

## Exercises

**Exercise 6.3.1** — For each struct, walk through the layout algorithm by hand and predict the size. Verify with code.

```c
struct A { char a; char b; int c; };
struct B { int a; char b; char c; };
struct C { char a; short b; char c; int d; };
struct D { double a; char b; };
struct E { char a; double b; };
```

**Exercise 6.3.2** — Define `struct Worst { char a; double b; char c; double d; char e; double f; };`. Compute by hand its size. How much of that size is padding? Calculate the percentage.

**Exercise 6.3.3** — Construct a struct that has exactly 50% padding (data bytes equal padding bytes). Verify.

**Exercise 6.3.4** — Why does `memcmp(&a, &b, sizeof(struct Foo))` sometimes return non-zero even when `a` and `b` have equal field values? Construct a test case.

**Exercise 6.3.5** — A struct's first field is at offset 0. Why? Could the standard have allowed the first field to be at a non-zero offset?

---

Next: `04-why-field-order-matters.md` — the field-reordering optimization and the rule of thumb.
