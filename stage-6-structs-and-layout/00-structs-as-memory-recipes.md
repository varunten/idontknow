# 6.00 — Structs as Memory Recipes

## The Problem This File Solves

A struct in C is a recipe for laying out a heterogeneous collection of values in contiguous memory. The recipe is fixed by the compiler at compile time: each field gets a specific offset from the struct's base address, and the total size is determined by the field types and alignment rules. This file establishes the concept; the next files derive the precise rules.

---

## A Struct Is a Recipe

```c
struct Point {
    int x;
    int y;
};
```

This declares the **type** `struct Point`. It is not data; it is a *template*. The compiler computes:

- Each field's offset from the struct's start.
- The struct's total size (including padding).
- The struct's alignment requirement.

You can ask for these values:

```c
sizeof(struct Point);           // 8 — total size
offsetof(struct Point, x);      // 0 — first field, offset 0
offsetof(struct Point, y);      // 4 — second field, after the 4-byte x
_Alignof(struct Point);          // 4 — alignment requirement
```

`offsetof` is a macro in `<stddef.h>`. `_Alignof` is a keyword from C11.

The recipe is the same for every variable of this type. No `struct Point` instance is ever laid out differently — the compiler decided once at compile time.

---

## Declaring a Variable

```c
struct Point pt = {3, 4};       // pt is a variable of type struct Point
```

The compiler allocates `sizeof(struct Point) = 8` bytes for `pt` at some address. Let's call it `0x1000`.

```
Address    Bytes (little-endian)        Field
0x1000     03 00 00 00                   pt.x = 3
0x1004     04 00 00 00                   pt.y = 4
```

Two int-sized fields, contiguous, totaling 8 bytes.

The variable `pt` *is* those 8 bytes. There is no header, no pointer, no indirection. `pt` is a name for the 8 bytes at `0x1000`.

---

## Accessing Fields

```c
pt.x = 5;          // writes to bytes at 0x1000-0x1003
int y = pt.y;       // reads bytes at 0x1004-0x1007
```

The `.` operator accesses a field by name. The compiler translates `pt.x` to "the 4 bytes starting at `&pt + offsetof(struct Point, x)`," which is `&pt + 0`.

There is no runtime lookup. The field name is resolved at compile time to a byte offset. The compiled code emits a direct memory access at the known offset.

---

## Pointer to Struct

```c
struct Point *pp = &pt;
pp->x = 5;          // shorthand for (*pp).x
```

`&pt` is the address of `pt` — `0x1000` in our example. `*pp` is the struct at that address. `(*pp).x` is the `x` field of that struct, at offset 0.

The `->` operator combines dereference and field access: `pp->x` is `(*pp).x`. Always use `->` for "field access through a pointer."

---

## Initialization

Multiple forms:

```c
struct Point a = {3, 4};            // positional
struct Point b = {.x = 3, .y = 4};  // designated (C99)
struct Point c = {.y = 4};           // designated, partial: x is zero-initialized
struct Point d = {0};                // all fields zero
struct Point e;                       // uninitialized (local) or zero (global/static)
```

Designated initializers (C99) are useful when:

- The struct has many fields and you only set a few.
- You want to make the field-to-value mapping explicit.
- The field order changes during refactoring (positional would silently misalign).

For new code, prefer designated initializers. They are more robust to refactoring.

---

## Structs Are Value Types

In C, structs behave like values, not like references:

```c
struct Point a = {3, 4};
struct Point b = a;             // copies all bytes of a into b
b.x = 99;                       // does not affect a
```

Assignment copies the struct's bytes. The default operator `=` works (unlike with arrays, which cannot be assigned). This is `memcpy`-equivalent under the hood.

When you pass a struct to a function by value, the whole struct is copied:

```c
void process(struct Point p) {
    p.x = 99;       // modifies the copy; not visible to caller
}

struct Point pt = {3, 4};
process(pt);
// pt.x is still 3
```

To modify the caller's struct, pass by pointer:

```c
void process(struct Point *p) {
    p->x = 99;
}

struct Point pt = {3, 4};
process(&pt);
// pt.x is now 99
```

Pass-by-pointer is also more efficient for large structs (no copying). Convention: pass small structs by value, large structs by pointer (often with `const` if not modified).

---

## A More Complex Struct

```c
struct Person {
    char  name[32];
    int   age;
    double height_meters;
};
```

Three fields of different types. Layout (without padding for now; padding is the next file's topic):

```
Offset  Size  Field
0       32    name[32]
32      4     age
36      8     height_meters
```

Total: 44 bytes. But — and this is the next file's surprise — the compiler may insert padding bytes between fields to satisfy alignment requirements. The actual `sizeof(struct Person)` may be 48, not 44.

---

## Structs vs Arrays

Both lay out contiguous memory. The differences:

| Property                  | Array                | Struct                |
|---------------------------|----------------------|------------------------|
| Element type              | Single (all same)   | Multiple (heterogeneous) |
| Access syntax             | `arr[i]`            | `s.field`              |
| Decays to pointer?        | Yes                 | No                     |
| Assignable?               | No                  | Yes (`a = b`)          |
| Indexed?                  | Yes, runtime       | No, compile-time field names |

Arrays handle "many of the same thing." Structs handle "one composite thing with multiple parts."

---

## Forward Declarations and Recursive Structs

You can declare a struct without defining it:

```c
struct Node;              // forward declaration
typedef struct Node Node; // optional typedef

struct Node {
    int data;
    struct Node *next;    // pointer to the same struct (OK because pointers have fixed size)
};
```

You cannot have a struct directly contain itself (`struct Node next;` would be infinite size). But you can have a pointer to itself, which is the basis of linked lists, trees, and other recursive data structures.

---

## Anonymous Structs and Unions (C11)

```c
struct Container {
    int id;
    struct {           // anonymous: no name for this inner struct
        int x, y;
    };                 // its fields are accessed directly on Container
};

struct Container c;
c.id = 1;
c.x = 5;               // not c.???.x
c.y = 10;
```

Useful for grouping related fields without introducing a separate name. C11 feature.

---

## `typedef struct` Idiom

```c
typedef struct {
    int x, y;
} Point;

Point p = {3, 4};       // no need to write "struct Point"
```

The `typedef` creates an alias for the struct type. New code often uses this to avoid the `struct` keyword.

Alternative: tagged-and-typedef'd form for forward declarations:

```c
typedef struct Point {
    int x, y;
} Point;
```

This declares both `struct Point` and `Point` as names for the same type. Useful when you need a forward declaration (which requires the `struct Tag` form) and a convenient name for use.

---

## Exercises

**Exercise 6.0.1** — Declare a struct `Date` with three int fields: `year`, `month`, `day`. Print `sizeof(struct Date)`, `offsetof(struct Date, year)`, `offsetof(struct Date, month)`, `offsetof(struct Date, day)`. Predict the values.

**Exercise 6.0.2** — Write a function `int days_between(struct Date a, struct Date b)` that returns the number of days between two dates. Pass the structs by value. Implement a simplified version (ignore leap years and varying month lengths).

**Exercise 6.0.3** — Convert the function from 6.0.2 to take `const struct Date *` parameters. Compare the function signatures and discuss when to use each.

**Exercise 6.0.4** — Define a struct `Node` with an `int` field and a `struct Node *next`. Write a function that traverses a linked list and counts the nodes. Initialize a small list `1 → 2 → 3` for testing.

**Exercise 6.0.5** — A struct's `sizeof` returns 12 even though its fields are `char a; int b;`. Speculate on why it's 12 (and not 5). The next file will explain.

---

Next: `01-struct-field-offsets.md` — `offsetof`, how to read it, and the basic offsets without yet discussing padding.
