# 6.06 — `offsetof` and `sizeof`

## The Problem This File Solves

Two compile-time operators for struct introspection: `sizeof` and `offsetof`. Both are evaluated at compile time, both yield constants, and both are essential for serialization, layout-aware code, and certain memory tricks. This file collects the rules.

---

## `sizeof`: A Compile-Time Operator

```c
sizeof(type)        // size of the type in bytes
sizeof(expression)  // size of the type of the expression
```

`sizeof` is a unary operator, not a function. The parentheses are required for type names, optional for expressions:

```c
sizeof(int);         // 4
sizeof(int *);       // 8
sizeof x;            // size of x's type (no parens needed)
sizeof(x);           // same
sizeof(x + 1);       // size of (x + 1)'s type
sizeof(struct Foo);  // size including padding
sizeof(arr);         // total array size (NOT pointer size; assuming arr is in scope)
sizeof(arr[0]);      // size of one element
```

The operand of `sizeof` is **not evaluated**. The compiler infers the type without computing the expression:

```c
int arr[10];
sizeof(arr[100]);   // 4 (size of int); arr[100] is not accessed
```

The expression `arr[100]` would be out-of-bounds at runtime, but `sizeof` doesn't access it. It just asks "what is the type? what is its size?"

This is a useful idiom for getting the size of a struct field without an instance:

```c
sizeof(((struct Foo *)0)->bar);   // size of the field 'bar' in struct Foo
```

The cast to `(struct Foo *)0` is a null pointer; we never dereference it; we just take `sizeof` of `(...)->bar`.

### Type of the Result

`sizeof` returns a value of type `size_t`, which is `unsigned long` on most 64-bit Linux systems (or `unsigned int` on 32-bit). The `size_t` type is guaranteed to be wide enough to hold any object's size.

Print with the `%zu` format specifier:

```c
printf("%zu\n", sizeof(int));     // 4
```

`%zu` is the portable format for `size_t`.

---

## `offsetof`: A Macro for Field Offsets

```c
#include <stddef.h>

offsetof(type, field);    // byte offset of 'field' within 'type'
```

`offsetof` is a macro (not a keyword), defined in `<stddef.h>`. It expands to an expression of type `size_t`.

Examples:

```c
struct S { int a; double b; char c; };

offsetof(struct S, a);   // 0
offsetof(struct S, b);   // 8 (after 4-byte int + 4 bytes padding)
offsetof(struct S, c);   // 16
```

The offset is the field's first byte, in bytes from the struct's start.

### Constraints

The macro requires:

- `type` is a complete struct, union, or array type.
- `field` is a member of `type` (not a member of a sub-struct without explicit traversal).

`offsetof` does not work for bit-fields (which don't have byte addresses). For nested fields, use the `.` operator:

```c
struct Outer { int a; struct Inner { int x; } inner; };
offsetof(struct Outer, inner.x);   // 4 (assuming int alignment 4)
```

This is supported by `offsetof` since C99.

---

## Combining `offsetof` and `sizeof`

Together, they let you describe a struct's layout entirely:

```c
struct S { int a; double b; char c; };

void describe(void) {
    printf("size = %zu\n", sizeof(struct S));
    printf("a:  offset %2zu, size %2zu\n", offsetof(struct S, a), sizeof(((struct S *)0)->a));
    printf("b:  offset %2zu, size %2zu\n", offsetof(struct S, b), sizeof(((struct S *)0)->b));
    printf("c:  offset %2zu, size %2zu\n", offsetof(struct S, c), sizeof(((struct S *)0)->c));
}
```

Output:

```
size = 24
a:  offset  0, size  4
b:  offset  8, size  8
c:  offset 16, size  1
```

The gap between offset+size of one field and offset of the next reveals padding.

---

## Use in Macros and Static Assertions

Both are compile-time constants, so they work in contexts that require constants:

```c
static_assert(sizeof(struct Header) == 16, "Header layout changed!");
static_assert(offsetof(struct Header, magic) == 0, "magic must be first");
```

These checks fail at compile time if the struct layout changes unexpectedly. Useful for code that depends on a specific layout (binary formats, hardware registers).

`static_assert` is from `<assert.h>` (C11) or a built-in (`_Static_assert`).

---

## The `container_of` Macro

A classic use of `offsetof`: recover the containing struct from a pointer to one of its fields.

```c
#define container_of(ptr, type, member) \
    ((type *)((char *)(ptr) - offsetof(type, member)))
```

If `ptr` is a pointer to the `member` field of a `type`, `container_of` returns a pointer to the containing `type`.

Use:

```c
struct Node { int data; struct ListLink link; };
struct ListLink *lp = ...;
struct Node *node = container_of(lp, struct Node, link);
```

This is the foundation of intrusive linked lists, hash tables, and many other Linux kernel data structures. The `link` field is embedded in the containing struct; given a pointer to the `link`, you recover the struct.

---

## Using `sizeof` in Allocation

```c
int *arr = malloc(sizeof(*arr) * n);
```

`sizeof(*arr)` is the size of "what arr points to" — `sizeof(int)` here. This is the canonical pattern: write `sizeof(*ptr)` rather than `sizeof(int)`, so if you change the type of `arr`, the allocation size adjusts automatically.

Same pattern for structs:

```c
struct Foo *f = malloc(sizeof(*f));     // not sizeof(struct Foo)
```

Refactoring-safe.

---

## A Trap: `sizeof` on an Array Parameter

```c
void f(int arr[10]) {
    sizeof(arr);    // 8 on x86-64 — pointer size, NOT 40
}
```

Inside the function, `arr` has decayed to `int *` (Stage 5.02). `sizeof(arr)` gives the pointer size. The original array size is lost.

The `[10]` in the declaration is decorative. To work around it, pass the size separately:

```c
void f(int *arr, size_t n) { ... }
```

---

## A Trap: `sizeof` and Integer Promotion

```c
short s = 5;
sizeof(s);          // 2 — the type of s
sizeof(s + 1);      // 4 (typically) — the result of the addition is int
```

C's integer promotion rules convert `short` to `int` for arithmetic. The result is an `int`, so `sizeof(s + 1)` is `sizeof(int) = 4`, not `sizeof(short) = 2`. The compiler tracks the type after promotion.

This is rarely a problem but can surprise you if you assume `sizeof` of an expression equals `sizeof` of the operand.

---

## `sizeof` Doesn't Evaluate

```c
int x = 0;
sizeof(x++);        // does NOT increment x
                     // returns sizeof(int) = 4
```

The `sizeof` operand is not evaluated. Side effects (function calls, assignments, increments) inside `sizeof` don't happen. The compiler just inspects the type.

There's one exception: in C99 and later, `sizeof` of a **VLA** (variable-length array) is evaluated at runtime because the size depends on runtime values. Outside VLAs, `sizeof` is purely compile-time.

---

## A Useful Idiom: `ARRAY_LEN`

```c
#define ARRAY_LEN(a) (sizeof(a) / sizeof((a)[0]))

int arr[10];
size_t n = ARRAY_LEN(arr);     // 10
```

The macro computes the element count by dividing the array's total size by the element size. Both `sizeof`s are compile-time constants, so the division is constant.

Works only on arrays in scope (before decay). Inside a function:

```c
void f(int arr[100]) {
    size_t n = ARRAY_LEN(arr);    // wrong: gives sizeof(ptr) / sizeof(int) = 8/4 = 2
}
```

After decay, `sizeof(arr)` is pointer size, and the macro gives nonsense. To be safe, only use `ARRAY_LEN` on real arrays.

---

## Summary

| Operator    | What it does                       | When                  |
|-------------|--------------------------------------|------------------------|
| `sizeof(T)` | Size of type `T` in bytes            | Compile time           |
| `sizeof(e)` | Size of the type of expression `e`   | Compile time (mostly) |
| `offsetof(T, f)` | Offset of field `f` in struct `T` | Compile time          |
| `_Alignof(T)` | Alignment requirement of type `T` (C11) | Compile time        |

All four are compile-time constants of type `size_t`. They are usable in `static_assert`, array sizes, switch cases, and macro expressions.

---

## Exercises

**Exercise 6.6.1** — Predict each:

```c
struct S { int a; double b; char c; int d; };
sizeof(struct S)
sizeof(struct S *)
offsetof(struct S, a)
offsetof(struct S, b)
offsetof(struct S, c)
offsetof(struct S, d)
sizeof(((struct S *)0)->b)
```

**Exercise 6.6.2** — Write a macro `FIELD_SIZE(type, field)` that gives the size of a struct field. Use `(((type *)0)->field)`. Test on `struct S` from above.

**Exercise 6.6.3** — Implement `container_of` and use it: embed a `struct LinkNode { struct LinkNode *next; }` in `struct Item { int id; struct LinkNode link; }`. Given a `LinkNode *`, recover the `Item *`.

**Exercise 6.6.4** — Why does `sizeof(s++)` not increment `s`? What is the type of the result?

**Exercise 6.6.5** — Use `static_assert` to verify that `sizeof(struct Header) == 16` and `offsetof(struct Header, version) == 0`. Then change the struct to break the assertions — confirm the compile fails.

---

Next: `07-unions.md` — overlapping memory for variant data and type punning.
