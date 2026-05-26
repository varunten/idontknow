# 4.05 — Pointer Arithmetic

## The Problem This File Solves

`p + 1` does not mean "address + 1." It means "advance by one element of the pointed-to type." This file lays out the exact rules: which arithmetic operations are defined on pointers, how the scaling works, what the result types are, and the limits (the "one past the end" rule, no arithmetic on unrelated objects).

---

## The Operations

| Operation     | Meaning                                                          |
|---------------|------------------------------------------------------------------|
| `p + n`       | Advance `p` by `n` elements of the pointed-to type.              |
| `p - n`       | Move `p` back by `n` elements.                                   |
| `p++`, `++p`  | Advance `p` by one element.                                      |
| `p--`, `--p`  | Move `p` back by one element.                                    |
| `p - q`       | Number of elements between `p` and `q` (when both point into the same array). Result type: `ptrdiff_t`. |
| `p == q`, `p != q` | Compare addresses for equality.                              |
| `p < q`, `p > q`, `p <= q`, `p >= q` | Compare addresses (only meaningful within the same array). |

Addition `p + q` (two pointers added together) is **not defined**. It makes no mathematical sense — what would the result point to?

---

## The Scaling Rule

```c
T *p;
p + n  // advances by n × sizeof(T) bytes
```

Where `T` is the pointed-to type. So:

```c
int *pi;      pi + 1 advances by 4 bytes (sizeof(int))
char *pc;     pc + 1 advances by 1 byte
double *pd;   pd + 1 advances by 8 bytes
struct Foo *pf;  pf + 1 advances by sizeof(struct Foo) bytes
```

This is automatic. You write `p + n`, the compiler emits the scaled addition. You do not manually multiply by `sizeof`.

**The compiler does the scaling. Don't write it yourself.** A frequent beginner bug:

```c
int *p = arr;
int *next = p + sizeof(int);   // WRONG — advances by sizeof(int) ELEMENTS, not bytes
                                // = 16 bytes on x86-64
```

The correct form is just:

```c
int *next = p + 1;             // advances by one element = 4 bytes
```

---

## Why Scaling: The Array View

Pointers in C are designed to traverse arrays. If `arr` is an array of `int`, then `arr[i]` is at offset `i × sizeof(int)` from `arr[0]`. The scaling ensures that `arr + i` produces the address of `arr[i]`, not the address of byte `i`.

In Stage 5, we will see that `arr[i]` is defined as `*(arr + i)` in C. The scaling is what makes this definition work.

---

## "One Past the End" Is Valid

```c
int arr[10];
int *end = arr + 10;     // valid: points to one past the last element
```

The C standard allows a pointer to point to the address **one past the last element** of an array. You can compute this pointer, compare to it, store it in a variable, and pass it around. The only thing you cannot do is dereference it.

This is essential for iteration:

```c
int arr[10];
int *end = arr + 10;
for (int *p = arr; p < end; p++) {
    *p = ...;
}
```

The loop terminates when `p` equals `end`, which is one past the last element. The condition `p < end` is comparing two valid pointers (both within or just-past the array), so the comparison is well-defined.

Without this rule, the half-open `[begin, end)` idiom common in iteration would not be expressible in C.

> **[UNDEFINED BEHAVIOR]**
>
> Pointer arithmetic that produces an address **more than one past the last element**, or **before the first element**, is undefined behavior. The standard requires `arr + (n+1)` for an `n`-element array to be well-defined (the "one past" pointer), but `arr + (n+2)` is UB. Similarly, `arr - 1` is UB. The compiler is allowed to assume your pointer arithmetic stays within `[arr, arr+n]`.

---

## Subtraction Yields `ptrdiff_t`

```c
int arr[10];
int *p = &arr[2];
int *q = &arr[7];
ptrdiff_t d = q - p;     // d = 5
```

The result is a signed integer giving the number of *elements* between the two pointers (positive if `q > p`). The type is `ptrdiff_t`, defined in `<stddef.h>` — typically the same width as the platform's natural integer (`int64_t` on 64-bit Linux).

Both operands must point into the same array (or one past). Subtracting pointers to unrelated objects is undefined behavior:

```c
int a;
int b;
ptrdiff_t d = &a - &b;     // UB: a and b are unrelated objects
```

In practice on x86-64, the subtraction "works" at the hardware level — it computes the byte difference and divides by `sizeof(int)`. But the standard does not permit it, and the compiler is allowed to assume it doesn't happen.

---

## Comparing Pointers

Two pointers can be compared for equality regardless of where they came from:

```c
int *p = ...;
int *q = ...;
if (p == q) { ... }    // always defined
```

Ordering comparisons (`<`, `>`, `<=`, `>=`) are only defined for pointers into the same array. Comparing pointers to unrelated objects is UB.

In practice on x86-64, ordering comparisons work as unsigned integer comparisons of the addresses. But again — the standard limits it, and the compiler may assume.

---

## Pre- and Post-Increment

```c
int *p;
*p++          // dereference p, then advance p
*++p          // advance p, then dereference
(*p)++        // dereference p, then increment what p points to
++*p          // dereference p, then increment what p points to (post and pre)
```

Operator precedence: `*` and `++` are both prefix (right-associative), so `*p++` is `*(p++)` — read `p`, advance `p`, return what we read. The dereference happens on the *original* value of `p`.

This is a common idiom:

```c
while (*p != 0) {
    process(*p);
    p++;
}
// equivalent:
while (*p != 0) {
    process(*p++);
}
```

Both forms are clear, but the second is denser. Modern style varies; some codebases prefer the explicit `p++`.

---

## Worked Example: Iterating Two Ways

Index-based iteration:

```c
int arr[5] = {10, 20, 30, 40, 50};
for (int i = 0; i < 5; i++) {
    printf("%d ", arr[i]);
}
```

Pointer-based iteration:

```c
int arr[5] = {10, 20, 30, 40, 50};
for (int *p = arr; p < arr + 5; p++) {
    printf("%d ", *p);
}
```

Both produce the same output. The compiler typically generates near-identical assembly for both. Pick the form that reads more clearly for the use case.

A common idiom for buffers with a known end:

```c
int *end = arr + n;
for (int *p = arr; p < end; p++) {
    *p = 0;
}
```

You compute `end` once. Each iteration compares `p` to `end`, which is faster than re-computing `arr + n` each iteration (though modern compilers optimize the latter).

---

## The `void *` Exception

Arithmetic on `void *` is **not defined** in standard C. The compiler doesn't know how many bytes to scale by, because `void` has no size.

```c
void *vp;
void *next = vp + 1;     // ERROR in standard C
```

GCC and Clang allow it as an extension, treating `void *` arithmetic as byte arithmetic (`vp + 1` advances by 1 byte). This is convenient but non-portable. To write portable code, cast to `char *`:

```c
char *cp = vp;
char *next = cp + 1;     // OK: 1-byte step
```

---

## A Hardware-Level Sketch

For `int *p = (int *)0x1000; p + 3` on x86-64:

```
The compiler emits:
  mov rax, 0x1000     ; load p's value
  add rax, 12         ; add 3 × 4 = 12
The scaling is done at compile time. The runtime instruction is just a constant add.
```

Pointer arithmetic is therefore cheap — usually a single instruction. There is no hidden cost.

For `q - p` where both are `int *`:

```
  sub rax, rbx        ; compute q - p (byte difference)
  shr rax, 2          ; divide by sizeof(int) = 4 (right shift by 2)
```

Two instructions: subtraction, then shift to scale down to element count.

---

## Exercises

**Exercise 4.5.1** — Given `int arr[8]` with `&arr[0] == 0x1000`, compute the address of each:

```
arr + 0
arr + 1
arr + 5
arr + 8
arr - 1  (note this is UB; what address would it be numerically?)
```

**Exercise 4.5.2** — Write `int sum(const int *arr, size_t n)` that returns the sum of `n` integers, using **only** pointer arithmetic (no `arr[i]` syntax). Test on `{1, 2, 3, 4, 5}` with `n = 5`.

**Exercise 4.5.3** — Write `int *find(int *arr, size_t n, int target)` that scans `arr` for `target` using pointer arithmetic and returns a pointer to the matching element, or NULL if not found.

**Exercise 4.5.4** — Compute `q - p` where `q` is `arr + 7` and `p` is `arr + 2`. Confirm the result is 5 and has type `ptrdiff_t`. Print using `%td`.

**Exercise 4.5.5** — Why is `&arr - &other_arr` undefined behavior even on x86-64, where the hardware would happily compute it? Explain in terms of what the compiler is allowed to assume.

**Exercise 4.5.6** — Implement `memcpy(void *dst, const void *src, size_t n)` using `char *` arithmetic. Why can't you use `void *` arithmetic directly in portable code?

---

Next: `06-pointer-to-pointer.md` — pointers that point to pointers, with diagrams and the canonical use case (let a function modify a pointer in the caller).
