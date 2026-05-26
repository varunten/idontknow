# 6.07 — Unions

## The Problem This File Solves

A **union** is a struct-like declaration whose fields share the same memory. The union occupies as many bytes as its largest member, and all members start at offset 0. Writing to one field and reading another is **type punning** — reinterpreting the same bytes as different types. This file explains the layout, the standard arithmetic, the C-specific permission for type punning, and the canonical use cases.

---

## Declaration

```c
union Number {
    int    as_int;
    float  as_float;
    char   as_bytes[4];
};

union Number n;
n.as_int = 0x40490FDB;
printf("%f\n", n.as_float);     // prints 3.14159274... (the float interpretation)
```

The fields `as_int`, `as_float`, and `as_bytes` all start at the same address. Writing to `as_int` and then reading `as_float` reinterprets the bytes.

`sizeof(union Number) = 4` — the size of the largest field. All fields share these 4 bytes.

---

## The Layout

```c
union U {
    char    a;       // 1 byte, starts at offset 0
    int     b;       // 4 bytes, starts at offset 0
    double  c;       // 8 bytes, starts at offset 0
};
```

All three fields share the same memory, starting at offset 0. The union's size is the largest field's size (8 bytes for `double`), plus any padding needed for its alignment (also 8 here). So `sizeof(union U) = 8`.

Diagram (assume `&u = 0x1000`):

```
Address    Bytes
0x1000     ?? ?? ?? ?? ?? ?? ?? ??

  ┌─ u.a (1 byte)
  ┌─ u.b (4 bytes, overlaps u.a)
  ┌─ u.c (8 bytes, overlaps u.a and u.b)
```

When you write `u.a = 0x12`, byte 0 becomes `0x12`; the other 7 bytes are unchanged.
When you write `u.b = 0x12345678`, all 4 bytes (offset 0–3) are written; bytes 4–7 are untouched.
When you write `u.c = 1.0`, all 8 bytes are written with the IEEE-754 bits of 1.0.

---

## Reading a Different Field Than You Wrote (Type Punning)

In **C** (not C++), reading a union field that was not the last one written is **explicitly permitted** — it reinterprets the bytes as the read field's type.

```c
union Number n;
n.as_int = 0x40490FDB;
printf("%f\n", n.as_float);     // OK in C: reinterprets bytes as a float
```

C17 §6.5.2.3p3, footnote 99:

> If the member used to read the contents of a union object is not the same as the member last used to store a value in the object, the appropriate part of the object representation of the value is reinterpreted as an object representation in the new type ... (a process sometimes called "type punning").

In **C++**, the rule is stricter: type punning through a union is **undefined behavior**. C++ requires you to use `std::bit_cast` (C++20) or `memcpy` for type punning.

For C code, union-based type punning is legal and widely used. For C++, use alternatives.

> **[IMPLEMENTATION DEFINED]**
>
> The bit pattern reinterpretation is defined by the C standard, but the *meaning* of that bit pattern depends on the platform's representation. Reinterpreting an `int`'s bytes as a `float` gives different floating-point values on systems with different endianness.

---

## Canonical Use 1: Variant Types (Tagged Unions)

```c
enum Tag { TAG_INT, TAG_FLOAT, TAG_STRING };

struct Variant {
    enum Tag tag;
    union {
        int          as_int;
        double       as_float;
        const char  *as_string;
    } data;
};

struct Variant make_int(int x) {
    return (struct Variant){ .tag = TAG_INT, .data.as_int = x };
}

struct Variant make_string(const char *s) {
    return (struct Variant){ .tag = TAG_STRING, .data.as_string = s };
}

void print(struct Variant v) {
    switch (v.tag) {
        case TAG_INT:    printf("int: %d\n", v.data.as_int); break;
        case TAG_FLOAT:  printf("float: %f\n", v.data.as_float); break;
        case TAG_STRING: printf("string: %s\n", v.data.as_string); break;
    }
}
```

The `tag` field tracks which member of the union is currently valid. The union itself takes only as much space as its largest member, not the sum of all members.

This is the C equivalent of "sum types" or "algebraic data types" in other languages (Rust enums, Haskell `data`, OCaml variants). The discipline of always checking `tag` before accessing the union is the programmer's responsibility — the compiler doesn't enforce it.

---

## Canonical Use 2: Manipulating Bit Layouts

```c
union RegBits {
    uint32_t raw;
    struct {
        uint32_t enabled       : 1;
        uint32_t priority      : 3;
        uint32_t reserved      : 4;
        uint32_t value         : 24;
    } fields;
};

union RegBits r;
r.raw = 0;
r.fields.enabled = 1;
r.fields.priority = 5;
r.fields.value = 0xABCDEF;

uint32_t encoded = r.raw;
```

Bit-fields inside a union give a convenient struct-like view of bits within a `uint32_t`. The layout of bit-fields is implementation-defined (byte order, bit order); use this idiom with caution and test on each target.

A more portable alternative: explicit shifts and masks (Stage 1.09).

---

## Canonical Use 3: Type Punning for Bit-Level Inspection

```c
union FloatBits {
    float as_float;
    uint32_t as_uint;
};

union FloatBits f;
f.as_float = 3.14f;
printf("0x%08X\n", f.as_uint);    // prints the IEEE-754 bit pattern
```

This is one way to inspect a float's bits without breaking strict aliasing. Recall from Stage 2: `*(uint32_t *)&f` is UB (strict aliasing); `memcpy(&u, &f, sizeof(f))` is safe. Union access is the third option, valid in C.

GCC and Clang document that the union-based approach is supported (even though the C standard's text is sometimes ambiguous about subtle cases). It is widely used in performance-sensitive code.

---

## Initialization

```c
union Number n = {.as_int = 42};      // initialize via the named field
union Number m = {42};                // initializes the first declared field (as_int)
```

The first declared field is initialized by a brace-enclosed value without a designator. Designated initializers (`.field = value`) work like in structs.

Only one field can be initialized at a time; setting one writes the bytes, and the others now contain reinterpreted bits.

---

## Memory Layout Examples

```c
union {
    char   a;        // 1 byte
    short  b;        // 2 bytes
    int    c;        // 4 bytes
    double d;        // 8 bytes
} u;
```

`sizeof(u) = 8`, `_Alignof(u) = 8`. All fields share offset 0:

- `u.a` is byte 0.
- `u.b` is bytes 0–1.
- `u.c` is bytes 0–3.
- `u.d` is bytes 0–7.

After `u.d = 3.14`:

```
Bytes 0–7: 0x1F 0x85 0xEB 0x51 0xB8 0x1E 0x09 0x40   (3.14 in double IEEE-754, little-endian)
```

`u.a` reads byte 0: `0x1F`.
`u.b` reads bytes 0–1: `0x851F` (little-endian short).
`u.c` reads bytes 0–3: `0x51EB851F` (little-endian int).

---

## When Unions Don't Save Space

```c
struct Header {
    char     type;
    union {
        int       i;
        double    d;
    } payload;
};
```

The union takes 8 bytes. The `type` is 1 byte; padding aligns the union to 8 (alignment of double), so the layout is:

```
Offset  Size  Field
0       1     type
1       7     (padding)
8       8     payload
```

`sizeof(struct Header) = 16`. The padding is between `type` and the union.

If you want a more compact layout, move `type` to a separate location (e.g., put many headers in a small array of types, then a parallel array of payloads).

---

## Comparing Unions

`union A` and `union B` can be compared field-by-field, but not directly:

```c
union U a, b;
a == b;        // ERROR: cannot compare unions with ==
memcmp(&a, &b, sizeof(union U));   // compares all bytes including any in unused fields
```

`==` is not defined for structs or unions in C. Use `memcmp` or explicit field comparison. As with structs (Stage 6.03), `memcmp` may give false positives or negatives if there's padding or unused-field bytes.

---

## Pointer to Union

```c
union U u;
union U *p = &u;
p->a = 5;      // accesses the first field through the pointer
```

Pointers to unions work like pointers to structs. The `->` operator gives access to fields.

---

## Anonymous Unions (C11)

```c
struct Container {
    int id;
    union {                  // anonymous, no name
        int    as_int;
        float  as_float;
    };                       // fields access directly on Container
};

struct Container c;
c.as_int = 42;               // accesses union's as_int field via c directly
```

Useful for embedding variant data inline. Same access syntax as if the union's fields were direct members of `Container`.

---

## Exercises

**Exercise 6.7.1** — Define `union { char a; short b; int c; double d; } u`. Print `sizeof(u)`, `_Alignof(u)`, and the addresses of each field. Confirm they all start at the same address.

**Exercise 6.7.2** — Use a union to convert a `float` to its 32-bit `uint32_t` bit pattern. Compare to using `memcpy`. Both should produce the same result for the same input.

**Exercise 6.7.3** — Define a tagged union for a simple variant: int, float, or string. Implement constructors and a `print(Variant v)` function. Verify the tag-based dispatch.

**Exercise 6.7.4** — Why does C allow union-based type punning while C++ does not? Speculate.

**Exercise 6.7.5** — A union has fields `char a` (alignment 1), `int b` (alignment 4), `double c` (alignment 8). What is `sizeof(union)` and `_Alignof(union)`? Verify.

---

Next: `08-struct-as-a-binary-format.md` — reading and writing structs as on-disk records, the three failure modes, and the right pattern.
