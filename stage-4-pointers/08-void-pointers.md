# 4.08 — `void` Pointers

## The Problem This File Solves

Sometimes a function operates on memory without caring about its type. `memcpy` copies bytes; `malloc` returns memory whose type the caller decides; `qsort` sorts an array of unknown element type. These functions need a pointer type that can hold any address but doesn't commit to an interpretation. That type is `void *`. This file explains what `void *` is, what you can and cannot do with it, and the canonical use cases.

---

## What `void *` Is

`void *` is a pointer type that holds an address without any associated type. The address is just bytes; the compiler doesn't know how to interpret them.

```c
void *p;            // p holds an address
```

Like any pointer, `void *` has the same size as other pointers (8 bytes on a 64-bit system).

**Differences from typed pointers:**

1. You cannot dereference a `void *`. `*p` is illegal — the compiler doesn't know how many bytes to read.
2. You cannot do pointer arithmetic on a `void *` in standard C. `p + 1` is undefined because `void` has no size.
3. Any other pointer type can be implicitly converted to `void *` and back, without a cast (in C; C++ requires a cast).

```c
int x = 42;
void *p = &x;       // implicit conversion from int * to void *
int *q = p;          // implicit conversion back to int *
*q = 100;            // now we can dereference
```

The implicit conversions in C are what make `void *` useful — you can return `void *` from a function without forcing the caller to cast.

---

## Canonical Uses

### `malloc` Returns `void *`

```c
void *malloc(size_t size);
```

`malloc` doesn't know what type you'll use the memory for. It returns a `void *`. You assign it to a typed pointer:

```c
int *arr = malloc(sizeof(int) * 100);   // implicit conversion to int *
double *vec = malloc(sizeof(double) * 50);
```

The C standard does not require a cast here (and convention is to omit it). C++ does require a cast.

> **[COMMON MISTAKE]**
>
> Casting `malloc`'s return value in C. It is unnecessary and can mask bugs. If you cast and forget to `#include <stdlib.h>`, the compiler assumes `malloc` returns `int`, the cast hides the warning, and the resulting truncated pointer crashes on 64-bit systems. Don't cast.

### `memcpy` Takes `void *` Arguments

```c
void *memcpy(void *dst, const void *src, size_t n);
```

`memcpy` copies `n` bytes from `src` to `dst`. It doesn't care about types — it works on raw bytes. So both arguments are `void *` (with `const` on src since it's read-only).

```c
int arr1[10] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int arr2[10];
memcpy(arr2, arr1, sizeof(arr1));   // copies 40 bytes
```

Any pointer type passes silently to a `void *` parameter.

### `qsort` Operates on Arrays of Any Type

```c
void qsort(void *base, size_t nmemb, size_t size,
           int (*compar)(const void *, const void *));
```

`qsort` doesn't know the element type. It takes:
- `base`: pointer to the first element (any type, treated as `void *`).
- `nmemb`: number of elements.
- `size`: size of each element (so qsort knows how to advance pointers).
- `compar`: a comparator that takes two `void *` and returns an int.

```c
int compare_ints(const void *a, const void *b) {
    int ia = *(const int *)a;
    int ib = *(const int *)b;
    return ia - ib;     // for small values; full version handles overflow
}

int arr[10] = {5, 2, 7, 1, 9, 3, 8, 4, 6, 0};
qsort(arr, 10, sizeof(int), compare_ints);
```

The comparator casts the `void *` arguments back to `int *` (which it knows is the actual type), dereferences, and compares.

This is **type-erasure**: `qsort` works on any type, but the caller must supply a comparator that knows the type. The mechanism is `void *` plus explicit `size`.

---

## What You Cannot Do With `void *`

### Dereference

```c
void *p = &x;
*p;          // ERROR: cannot dereference void *
```

The compiler refuses. To dereference, cast to a typed pointer first:

```c
*(int *)p;   // OK
```

### Pointer Arithmetic (Standard C)

```c
void *p;
p + 1;       // ERROR in standard C
```

The compiler refuses (in strict mode). To do byte-level arithmetic, cast to `char *`:

```c
char *cp = p;
cp + 1;      // OK: advances by 1 byte
```

**GCC and Clang allow `void *` arithmetic as a non-standard extension**, treating `void` as having size 1. So `vp + 1` advances by 1 byte. This is convenient but non-portable. Standard C requires the explicit cast.

### Sizeof

```c
sizeof(*p);   // ERROR: void has no size
sizeof(void); // ERROR (or implementation-defined 1)
```

You can take `sizeof(void *)` (the size of the pointer itself, 8 bytes on x86-64). But `sizeof(void)` or `sizeof(*void_p)` is ill-defined.

---

## Converting Between `void *` and Typed Pointers

In C, both directions are implicit:

```c
int x = 42;
void *vp = &x;       // int * → void *: implicit
int *ip = vp;        // void * → int *: implicit
```

No cast is required.

In C++, the second direction requires an explicit cast:

```cpp
int *ip = static_cast<int *>(vp);
```

This is a deliberate difference. C++ is stricter about type conversions; C is more permissive.

The conversion is **pure type-level**: the bits of the pointer don't change. It's just the compiler's view of what the bits represent.

---

## A Common Gotcha: `void **` Is Not Universal

`void *` can hold any pointer. So it's tempting to think `void **` can hold any pointer-to-pointer. **It cannot.**

```c
int *p;
void **pp = &p;     // WARNING or ERROR in some compilers
```

`void **` is "pointer to void pointer." A `int **` is "pointer to int pointer." These are different types, and converting between them is not implicit (it's UB by strict aliasing).

Use case where this matters: a function that allocates and returns a pointer via out-parameter:

```c
// WRONG: this signature doesn't work generically
int alloc(size_t n, void **out) { ... }

// What the caller would have to write:
int *p;
alloc(64, (void **)&p);   // requires a cast; technically UB
```

The idiomatic alternative is to return the pointer directly (or via a struct):

```c
void *alloc(size_t n);
```

---

## `void *` in Generic APIs

The C standard library uses `void *` extensively for "operate on opaque data":

| Function     | `void *` parameter | What it operates on        |
|--------------|---------------------|-----------------------------|
| `malloc`     | (returns)           | Allocated memory            |
| `free`       | input                | Memory to deallocate        |
| `memcpy`     | dst, src             | Bytes to copy               |
| `memset`     | dst                  | Bytes to fill               |
| `memmove`    | dst, src             | Bytes to move (handles overlap) |
| `memcmp`     | a, b                 | Bytes to compare            |
| `qsort`      | base                 | Array to sort               |
| `bsearch`    | key, base            | Element and array to search |
| `fread`/`fwrite` | buffer            | Bytes to read/write         |
| `pthread_create` | arg              | Argument to thread function |

Wherever the function "doesn't need to know the type," `void *` shows up.

---

## Type Punning: A Forward Reference

A common use of `void *` is to view the bytes of one type as if they were another type. The safe way is via `memcpy`:

```c
float f = 3.14f;
uint32_t bits;
memcpy(&bits, &f, sizeof(f));   // bits now holds the IEEE-754 bit pattern of 3.14
```

The unsafe way is via a pointer cast:

```c
float f = 3.14f;
uint32_t bits = *(uint32_t *)&f;   // UB under strict aliasing
```

This is **strict aliasing**, the topic of Stage 9.05. The brief version: the compiler is allowed to assume `float *` and `uint32_t *` don't point to the same memory. Violating this assumption is UB. Use `memcpy` for type punning; the compiler optimizes the `memcpy` away to a single load when it can.

---

## Exercises

**Exercise 4.8.1** — Why does `malloc` return `void *` rather than `char *`? Speculate on what would break if the standard required `char *`.

**Exercise 4.8.2** — Write `void *my_memcpy(void *dst, const void *src, size_t n)` using `unsigned char *` for the byte-by-byte copy. Why `unsigned char` rather than `char`?

**Exercise 4.8.3** — Write a comparator `int compare_doubles(const void *a, const void *b)` for `qsort` to sort an array of doubles. Test on `{3.14, 1.0, 2.7, 0.5}`.

**Exercise 4.8.4** — Why does the following fail to compile in strict standard C?

```c
void *p = malloc(64);
void *q = p + 10;
```

What does GCC do with `-std=c11 -pedantic -Wall`?

**Exercise 4.8.5** — A function takes `void *data, size_t size` and computes a hash of those bytes. Implement it using `unsigned char *` arithmetic. Test on an `int`, a `double`, and a struct.

---

Next: `09-function-pointers.md` — pointers that hold the addresses of functions, with the canonical use case (callbacks).
