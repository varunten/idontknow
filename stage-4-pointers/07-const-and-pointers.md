# 4.07 — `const` and Pointers

## The Problem This File Solves

C has the `const` qualifier. When combined with pointers, four distinct combinations exist, and the placement of `const` matters. This file enumerates them, explains how to read them, and shows the practical use cases for each.

---

## The Four Combinations

```c
int *p;                    // (1) mutable pointer, mutable data
const int *p;              // (2) mutable pointer, immutable data (data const)
int * const p;             // (3) immutable pointer, mutable data (pointer const)
const int * const p;       // (4) immutable pointer, immutable data
```

### Reading Pointer Declarations

The trick: **read right-to-left**, starting from the variable name.

- `int *p` → "`p` is a pointer to int."
- `const int *p` → "`p` is a pointer to int that is const." (The const is on the int.)
- `int *const p` → "`p` is a const pointer to int." (The const is on the pointer.)
- `const int * const p` → "`p` is a const pointer to int that is const."

The `*` separates pointer-related modifiers (right of `*`) from pointed-to-type modifiers (left of `*`).

Equivalent placements:

- `const int *p` is the same as `int const *p`. Both: pointer to const int.
- `int * const p` and `int * const p` are the same. Const after the `*` always applies to the pointer.

Most C style uses `const int *p` for the first form (data const) and `int *const p` for the second (pointer const).

---

## Form 1: `int *p` — Both Mutable

```c
int x = 10, y = 20;
int *p = &x;
*p = 100;       // OK: data is mutable
p = &y;          // OK: pointer is mutable
```

The default. Both the pointer and the data are modifiable. Use when nothing is constant.

---

## Form 2: `const int *p` — Data Is Const

```c
int x = 10, y = 20;
const int *p = &x;
*p = 100;       // ERROR: cannot modify *p
p = &y;          // OK: pointer can be reassigned
```

The compiler refuses to compile `*p = ...` for a `const int *` pointer. The pointer itself is mutable — `p = &y` works — but you cannot modify the int through the pointer.

**Use case: function parameters that don't modify the input.** This is the most important use of `const`.

```c
size_t my_strlen(const char *s) {
    size_t len = 0;
    while (*s) {
        len++;
        s++;
    }
    return len;
}
```

The `const char *s` signals to the caller: "I will not modify the string you pass in." The compiler enforces this — if the function body accidentally writes `*s = ...`, the compiler refuses to compile. The caller can pass a string literal (which lives in read-only memory) without worry.

Compare to `char *s` — that would imply the function may modify the string, and passing a string literal would be a bug.

> **[COMMON MISTAKE]**
>
> Forgetting `const` on function parameters that don't modify the input. This forces callers to either pass a writable copy or cast away const (a hack). Mark all read-only pointer parameters `const`; the compiler will catch any modifications you accidentally write.

---

## Form 3: `int * const p` — Pointer Is Const

```c
int x = 10, y = 20;
int * const p = &x;
*p = 100;        // OK: data is mutable
p = &y;          // ERROR: cannot reassign p
```

The pointer is fixed. Initialized at declaration, cannot be reassigned. The data it points to is fully modifiable.

**Use case: hardware register pointers.** In embedded code, a memory-mapped device register lives at a fixed address. You don't want to accidentally change the pointer.

```c
volatile uint32_t * const GPIO_BASE = (uint32_t *)0x40020000;
*GPIO_BASE = 0xFF;             // OK: write to the register
GPIO_BASE = (uint32_t *)0x40020004;   // ERROR: cannot reassign
```

The `const` prevents typos. (`volatile` is a separate qualifier that disables compiler optimizations on the access; it does not interact with `const`.)

---

## Form 4: `const int * const p` — Both Const

```c
int x = 10;
const int * const p = &x;
*p = 100;        // ERROR
p = NULL;        // ERROR
```

Both immutable. Useful when neither the pointer nor the pointed-to data should change after initialization.

**Use case: read-only configuration data.**

```c
const char * const VERSION = "1.0.0";
```

The string and the pointer are both fixed for the life of the program.

---

## A Subtle Case: `const` and Mutable Aliases

```c
int x = 10;
int *p1 = &x;
const int *p2 = &x;
*p1 = 100;        // modifies x to 100
*p2;              // reads 100 — the const protected the *p2 view, not the value
```

`p2` is `const int *`, meaning "I will not modify through p2." But other pointers to the same memory can still modify it. `const` is a contract for *this pointer*, not a guarantee about the underlying memory.

This is why the compiler cannot use `const int *` to optimize aggressively (it can't assume the data won't change between accesses). The `restrict` keyword (C99) provides the stronger guarantee that "no other pointer aliases this one."

---

## Casting Away `const`

C lets you cast `const int *` to `int *`. This is a deliberate escape hatch:

```c
void modify(const int *p) {
    int *mutable = (int *)p;     // discards the const
    *mutable = 100;              // potentially UB
}
```

**Casting away const is undefined behavior if the underlying object was actually declared const**:

```c
const int x = 42;
modify(&x);     // UB: x is genuinely const, but modify treats it as mutable
```

If the underlying object was *not* declared const (just accessed via a `const int *` pointer for politeness), then casting away const is technically defined:

```c
int x = 42;
const int *p = &x;
modify(p);      // OK: x is mutable; p was just a const view
```

But the second pattern is a code smell. If you need to modify `x`, pass `int *`, not `const int *`. The cast-away exists for specific compatibility cases (old C APIs that don't have const annotations) and should be avoided in new code.

---

## `const` and Pointer-to-Pointer

```c
char **p;                    // pointer to pointer to char (both mutable)
const char **p;              // pointer to pointer to const char (data const, both pointers mutable)
char * const *p;             // pointer to const pointer to char (inner const, outer mutable)
const char * const *p;       // pointer to const pointer to const char (everything but the outer mutable)
const char * const * const p; // all four levels const
```

These get complicated quickly. The same right-to-left reading rule applies.

Practical takeaway: most code uses `const char **` (an array of strings whose contents shouldn't be modified). For multi-level const, prefer typedefs or comments to clarity.

---

## `const` and Arrays

```c
const int arr[5] = {1, 2, 3, 4, 5};   // array of const int
```

The elements `arr[i]` are const — you cannot modify them. The array itself, in some sense, is also "const" (you can't reassign it), but arrays in C cannot be reassigned anyway.

Function parameters declared as `const int arr[]` are the same as `const int *arr` (array-to-pointer decay; Stage 5.02). The elements are not modifiable through this pointer.

---

## When to Use `const`

A practical guideline:

- **Always mark function parameters that the function doesn't modify with `const`.** This is the most useful application of const — it documents intent and lets the compiler catch bugs.
- **Mark global "constants" with `const`.** The compiler may place them in read-only memory (`.rodata`), making accidental modifications crash early.
- **Mark `*const` for pointers that shouldn't be reassigned.** Less common; useful for hardware registers or for-loop induction variables in some styles.

`const` is a contract, not a magic spell. It helps the compiler help you. Use it liberally.

---

## Exercises

**Exercise 4.7.1** — For each declaration, state which is mutable: the pointer, the data, both, or neither.

```c
int *a;
const int *b;
int * const c;
const int * const d;
const char *e[5];
const char * const f[5];
```

**Exercise 4.7.2** — Predict which line of each pair fails to compile:

```c
const int *p = &x;
*p = 5;          /* (a) */
p = &y;          /* (b) */
```

```c
int * const p = &x;
*p = 5;          /* (c) */
p = &y;          /* (d) */
```

**Exercise 4.7.3** — Write a function `bool starts_with(const char *prefix, const char *str)` that returns true iff `str` starts with `prefix`. Mark both parameters const because the function should not modify either.

**Exercise 4.7.4** — Diagnose:

```c
const int x = 42;
int *p = (int *)&x;
*p = 100;
printf("%d\n", x);
```

What might print? Why? Refer to UB and the read-only data segment.

**Exercise 4.7.5** — Convert `int strlen(char *s)` to a const-correct signature. Why is the original signature misleading?

---

Next: `08-void-pointers.md` — the untyped pointer, when to use it, and how to convert to typed pointers safely.
