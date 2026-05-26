# 5.05 — Pointer-Based Array Traversal

## The Problem This File Solves

Two equivalent ways to iterate an array: indexed (`for i; arr[i]`) and pointer-based (`for p; *p; p++`). They produce the same machine code in modern compilers, but the idioms differ in style and clarity. This file shows both, the equivalence, when to prefer each, and the canonical "begin/end" idiom from the standard library.

---

## Indexed Traversal

```c
int sum_indexed(const int *arr, size_t n) {
    int sum = 0;
    for (size_t i = 0; i < n; i++) {
        sum += arr[i];
    }
    return sum;
}
```

Familiar. The loop counter `i` indexes into `arr`. The compiler emits code that computes `arr + i × 4` at each iteration (or, more commonly, keeps a running address register that increments by 4 each step).

---

## Pointer-Based Traversal

```c
int sum_pointer(const int *arr, size_t n) {
    int sum = 0;
    const int *end = arr + n;
    for (const int *p = arr; p < end; p++) {
        sum += *p;
    }
    return sum;
}
```

The loop maintains a pointer `p` that advances by one element each step. Termination: `p < end`, where `end` is one past the last element. The body dereferences `p`.

This is the **begin/end** idiom (also used in C++ STL iterators).

### Why It's Equivalent

Both forms produce identical machine code on modern compilers (GCC, Clang at `-O2`). The indexed form is internally rewritten to look like the pointer form: a base pointer plus a register that increments. The two idioms are *semantically* equivalent — only the source-level expression differs.

Test this for yourself: compile with `-O2 -S` and look at the assembly. You'll typically see the same sequence of `add`, `cmp`, `jl` instructions.

---

## When to Use Each Style

### Indexed

- When you need the index for something other than array access (e.g., printing "Element %d: %d").
- When iterating multiple arrays in lockstep using a single index.
- When the bound is naturally an integer count.

```c
for (size_t i = 0; i < n; i++) {
    a[i] = b[i] + c[i];
}
```

### Pointer-Based

- When the iteration is naturally "walk to the end."
- When the array's length is implicit (string traversal until null).
- When you want a slight readability gain in algorithms (e.g., binary search bisection).

```c
char *find(char *s, char c) {
    while (*s) {
        if (*s == c) return s;
        s++;
    }
    return NULL;
}
```

Strings in C have implicit termination at a null byte; pointer-based traversal fits naturally.

---

## The Idiomatic Pattern: `for (p = arr; p < end; p++)`

```c
int *arr = ...;
size_t n = ...;
int *end = arr + n;

for (int *p = arr; p < end; p++) {
    *p = 0;
}
```

This is the dominant idiom in C codebases that prefer pointer arithmetic. It is also exactly the form used by C++ iterators (where `arr.begin()` and `arr.end()` produce the equivalent of `arr` and `arr + n`).

The advantage over `for (p = arr; p < arr + n; p++)`: computing `end` once avoids the repeated addition (though the compiler usually hoists it out).

---

## Reading and Writing in One Step

```c
*p++ = 0;     // write 0 to *p, then advance p
```

`*p++` is `*(p++)` by operator precedence. The post-increment returns the original value; `*` dereferences that original value. After the expression, `p` has advanced.

So `*p++ = 0` is: write 0 to where p currently points, then advance p. Equivalent to:

```c
*p = 0;
p++;
```

The compact form is idiomatic in copy-style loops:

```c
void my_memcpy(char *dst, const char *src, size_t n) {
    while (n--) {
        *dst++ = *src++;
    }
}
```

Reads beautifully: "while we have more, copy a byte and advance both." Compiles to a tight loop.

---

## Reverse Traversal

Backwards iteration is the only place where indexed vs pointer subtly differs.

Indexed:

```c
for (size_t i = n; i > 0; i--) {
    arr[i - 1] = 0;     // process arr[i-1] because of i > 0 invariant
}
```

Or:

```c
for (size_t i = n - 1; i < n; i--) {     // works due to unsigned wraparound
    arr[i] = 0;
}
```

The latter form uses unsigned underflow (i goes from `n-1` down through `0`, then wraps to a huge number, exiting the loop). It's clever but error-prone.

Pointer-based:

```c
for (int *p = arr + n - 1; p >= arr; p--) {
    *p = 0;
}
```

Reads naturally: "start at the last element, move backward until before the array."

For most code, the indexed form is more readable. Reverse pointer iteration has a pitfall: `p = arr - 1` (going before the array) is **undefined behavior**, even if you check `p >= arr` immediately. The C standard requires pointers to be within `[arr, arr + n]` (one past the end is OK; before the beginning is not).

---

## A Caution: Pointer Arithmetic Outside the Array

```c
int arr[5];
int *p = arr - 1;     // UB: p is one before the array
                       // even though we never dereferenced it
```

Stage 4.05 stated: forming a pointer outside `[arr, arr+n]` is UB. This bites in some reverse-traversal patterns. Use indices for reverse iteration unless you can express the loop entirely with valid pointers.

A safe reverse iteration with pointers:

```c
int *p = arr + n;        // one past the end (valid)
while (p > arr) {
    p--;
    process(*p);
}
```

The pre-decrement-then-dereference avoids ever forming a pointer before the array.

---

## Striding

You can iterate with step sizes other than 1:

```c
// Process every other element
for (int *p = arr; p < end; p += 2) {
    ...
}

// Process every 4th element
for (int *p = arr; p < end; p += 4) {
    ...
}
```

`p += k` advances by `k × sizeof(*p)` bytes. This is useful for working on interleaved data (e.g., processing only the red component of an RGB image).

---

## Two-Pointer Algorithms

Some algorithms maintain two pointers walking simultaneously.

### Reverse In Place

```c
void reverse(int *arr, size_t n) {
    int *l = arr;
    int *r = arr + n - 1;
    while (l < r) {
        int tmp = *l;
        *l = *r;
        *r = tmp;
        l++;
        r--;
    }
}
```

Two pointers meet in the middle.

### Remove Adjacent Duplicates (Two-Pointer)

```c
size_t remove_dups(int *arr, size_t n) {
    if (n == 0) return 0;
    int *write = arr + 1;
    for (int *read = arr + 1; read < arr + n; read++) {
        if (*read != *(write - 1)) {
            *write++ = *read;
        }
    }
    return write - arr;
}
```

`read` walks the whole array; `write` tracks the next position to fill. Returns the new length.

These patterns appear in standard library code, algorithm libraries, and interview questions. They're more concise with pointers than with indices.

---

## Worked Example: Implementing `strlen`

Indexed:

```c
size_t my_strlen_indexed(const char *s) {
    size_t i = 0;
    while (s[i] != '\0') i++;
    return i;
}
```

Pointer-based:

```c
size_t my_strlen_pointer(const char *s) {
    const char *p = s;
    while (*p) p++;
    return p - s;
}
```

Both correct, both produce identical machine code with `-O2`. The pointer-based form matches the standard library implementation.

---

## Exercises

**Exercise 5.5.1** — Rewrite this indexed loop using pointer arithmetic:

```c
int max = arr[0];
for (size_t i = 1; i < n; i++) {
    if (arr[i] > max) max = arr[i];
}
return max;
```

**Exercise 5.5.2** — Implement `my_memcpy(char *dst, const char *src, size_t n)` using pointer arithmetic. Use the idiom `*dst++ = *src++` in a loop counted with a decrementing `n`.

**Exercise 5.5.3** — Implement `bool is_sorted(int *arr, size_t n)` using pointer-based traversal. The function returns true if all adjacent pairs satisfy `arr[i] <= arr[i+1]`.

**Exercise 5.5.4** — Compile your `my_strlen_indexed` and `my_strlen_pointer` with `gcc -O2 -S`. Compare the assembly. Are they identical? Where do they differ, if at all?

**Exercise 5.5.5** — Reverse the bytes of a buffer (treating it as a byte array) using two pointers walking from the ends. Test on the buffer `"hello world"` (don't forget the null terminator handling).

---

## End of Stage 5

You now understand arrays in C:

- An array is contiguous memory with a fixed size set at declaration.
- `arr[i]` is `*(arr + i)` — pointer arithmetic in disguise.
- Arrays decay to pointers in most expression contexts, losing their size information at function call boundaries.
- Arrays and pointers are *related* but *not identical* types — `sizeof` and `&` distinguish them.
- Multidimensional arrays use row-major layout: `m[r][c]` is at offset `(r × cols + c) × sizeof(*m)`.
- Pointer-based and indexed traversal are equivalent at the machine level; choose the style that matches the algorithm.

Stage 6 builds on this with structs — collections of heterogeneous fields with potentially different sizes and alignment requirements. The layout rules are deterministic but compiler-controlled.
