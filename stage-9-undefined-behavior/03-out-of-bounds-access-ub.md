# 9.03 — Out-of-Bounds Access UB

## The Problem This File Solves

Accessing memory outside an array's bounds — `arr[i]` where `i < 0` or `i >= size` — is undefined behavior. This file shows the rule, the compiler optimizations enabled by it, and the security implications.

---

## The Rule

C17 §6.5.6p8: pointer arithmetic that produces a pointer outside `[arr, arr + n]` (where `n` is the array size) is undefined behavior. The exception: `arr + n` itself is valid (one past the end). Anything further is UB.

`arr[i]` is defined as `*(arr + i)`. If `i` is out of range, the pointer arithmetic is UB; the dereference is also UB if the resulting address is "invalid."

Examples:

```c
int arr[10];
arr[10];       // UB: one past the end is valid as a pointer, but dereferencing is UB
arr[11];       // UB: forming the pointer is UB
arr[-1];       // UB: pointer before the array
```

The compiler can assume your code stays in bounds.

---

## Optimizations Based on "In Bounds"

### 1. Eliminating Redundant Bounds Checks

```c
void f(int *arr, int i) {
    arr[i] = 0;        // dereferences arr[i]
    if (i >= 0 && i < SIZE) {
        // ...
    }
}
```

After `arr[i] = 0`, the compiler knows `arr[i]` was a valid access (otherwise UB). Therefore `i` was in bounds. The subsequent `if` is redundant for the in-bounds case.

If the function is inlined into a caller where the compiler can prove `i` is in bounds, the check disappears entirely.

### 2. Vectorization Beyond Conventional Bounds

```c
for (int i = 0; i < n; i++) {
    arr[i] = 0;
}
```

The compiler may vectorize this to process 4 or 8 elements per iteration:

```
for (int i = 0; i < n; i += 4) {
    arr[i+0] = 0;
    arr[i+1] = 0;
    arr[i+2] = 0;
    arr[i+3] = 0;
}
```

This requires `n` to be a multiple of 4, or padding. The compiler emits "tail" code for the last few iterations. But: it may assume that **reading or writing slightly past `n` is fine** (because UB-based reasoning allows over-execution if the data is benign).

Modern vectorizers sometimes execute "tail iterations" that read past the array end, relying on:
- The bytes past the array being mapped (within a page).
- Masking off the irrelevant lanes.

This is a subtle reliance on "UB doesn't happen" — if you really have an array exactly at the end of a page, the over-read would fault.

In practice, the compiler is careful here, but the principle stands: UB-based reasoning can lead to over-execution that's invisible to the source code.

### 3. Loop Bounds Inference

```c
for (int i = 0; arr[i] != 0; i++) {
    // process arr[i]
}
```

The compiler reasons:
- The condition reads `arr[i]`. If `i` is out of bounds, UB.
- Therefore, every `i` for which the loop runs is in bounds.
- Therefore, `i` is at most `n - 1` (where `n` is the array length).

For an array of length `N`, the compiler may unroll or vectorize the loop knowing `i < N`. If the data lacks a terminating zero, the loop runs forever (and accesses out of bounds, UB), but the compiler doesn't check for this.

The "find a null terminator" pattern (like `strlen`) relies on the data being well-formed.

---

## Stack Buffer Overflow Example

```c
void f(void) {
    char buf[16];
    gets(buf);     // reads input, no bounds check
}
```

If the user enters more than 15 chars, `gets` writes past the end of `buf`. The bytes after `buf` on the stack include:
- Saved frame pointer.
- Return address.
- Caller's locals.

Overwriting the return address redirects execution when the function returns — the classic stack-smashing attack (Stage 7.06).

UB-based reasoning: the compiler could assume `gets` doesn't overflow (if it were specified that way). It doesn't, because `gets` is explicitly removed from C11 for this reason. Use `fgets`.

---

## Heap Buffer Overflow Example

```c
char *p = malloc(16);
strcpy(p, "Hello, world!");    // 14 bytes including null; fits
strcpy(p, "Hello, beautiful world!");   // 24 bytes; doesn't fit
```

The second `strcpy` writes past the 16-byte buffer, into the allocator's bookkeeping for the next block. Allocator state is now corrupt.

Symptoms: next `malloc` or `free` may crash or behave wrongly. Tracking down the bug from the crash is hard.

ASan catches this immediately (redzones around the allocation).

---

## A Sanitizer-Caught Case

Compile this with `-fsanitize=address`:

```c
#include <stdio.h>
int main(void) {
    int arr[5] = {0};
    int sum = 0;
    for (int i = 0; i <= 5; i++) sum += arr[i];  // i goes 0..5, one too many
    printf("%d\n", sum);
    return 0;
}
```

ASan output:

```
==12345==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7ffe...
READ of size 4 at 0x7ffe... thread T0
    #0 0x55fa1234 in main code.c:5
0x7ffe... is located 0 bytes to the right of 20-byte region [0x7ffe..., 0x7ffe...)
```

`arr[5]` is one past the end. ASan reports the out-of-bounds read.

---

## When Pointer Arithmetic Goes Out

```c
int arr[5];
int *p = arr + 5;       // OK: one past the end
int *q = arr + 6;       // UB: more than one past
int *r = arr + 100;     // UB: way past
int *s = arr - 1;       // UB: before the start
```

`arr + 5` is the boundary; the standard allows it (you can compute it, compare against it, store it). Dereferencing it is UB.

`arr + 6` (or any value past) is UB at the moment the pointer is formed, regardless of whether you dereference. The standard says forming the pointer is UB.

In practice: on x86-64, forming `arr + 6` produces a numerically-larger address. Dereferencing reads whatever's there. The compiler may optimize based on "this can't happen."

---

## Multi-Dimensional Arrays

```c
int m[3][4];
m[5][2] = 0;     // UB: m has only 3 rows
m[1][10] = 0;    // UB: each row has only 4 columns
m[1][4] = 0;     // UB: one past the row's end
```

For multi-dim arrays, bounds apply to *each* dimension.

But — and this is a famous loophole — in some interpretations of the standard, the flattened view as a 1D `int[12]` is also valid. So `m[0][5]` (which would be `m[1][1]` in row-major) might be a defined operation under that interpretation.

The standard's text is ambiguous; the practical advice is: **stay within each dimension's bounds** to avoid trouble.

---

## Pointer Past One Past End

```c
int arr[5];
int *p = arr;
for (int i = 0; i <= 5; i++) {
    *p++ = 0;     // on the 6th iteration, p was arr+5 (one past end);
                  // after p++, p is arr+6 — UB
}
```

The pointer `p` is updated to `arr + 6` at the end of the last iteration. Forming this pointer is UB, even though we don't dereference it.

The compiler may use this to deduce that the loop runs at most `n` times. If `n` was, say, an argument, the compiler can be confident in the loop's behavior.

Bug-free version: stop before the increment goes out of bounds, e.g., use `for (int i = 0; i < 5; i++)`.

---

## Why the Compiler Doesn't Just Insert Bounds Checks

You might ask: why doesn't the compiler insert bounds checks for every array access? Languages like Rust do this by default.

Reasons:

1. **C's design philosophy**. C is a low-level language with minimal runtime overhead. Bounds checks would add cost (often 20-50% for tight loops). The standard chose performance over safety.

2. **C arrays decay to pointers**. After decay, the compiler doesn't know the size. Checks would require carrying the size around (a "fat pointer"), which is a bigger language change.

3. **Compatibility**. Existing code doesn't have explicit sizes; adding checks would require source changes.

Sanitizers (ASan) add checks for testing. Production code doesn't usually have them, for performance reasons.

Modern C/C++ guidance: use safer abstractions (`std::vector<>::at()`, `std::span`, etc.) where the language provides them. For raw C arrays, discipline and testing are the answer.

---

## Avoiding Out-of-Bounds Bugs

1. **Always know your array's size.** Don't pass arrays without their length.
2. **Prefer `<` over `<=` for upper bounds.** Off-by-one is easier with `<=`.
3. **Use `size_t` for indices** when iterating. Signed indices can underflow.
4. **Bounds-check before indexing** in security-sensitive code.
5. **Use bounded standard functions** (`snprintf`, `strncpy`, `fgets`) instead of unbounded ones.
6. **Run tests under ASan.** Catches bounds bugs immediately.
7. **Use static analysis** (Clang's static analyzer, Coverity).

---

## Exercises

**Exercise 9.03.1** — Write code that reads `arr[N]` where `N` is the array's size. Run under ASan. Capture the output.

**Exercise 9.03.2** — Construct an off-by-one error in a loop with `<=` where `<` was correct. Verify with ASan.

**Exercise 9.03.3** — Write a function `int find(int *arr, size_t n, int target)` that scans for `target` and returns its index, or `-1` if not found. Add a bounds-check.

**Exercise 9.03.4** — Why doesn't C have bounds-checked arrays by default? Speculate on the historical and practical reasons.

**Exercise 9.03.5** — How does ASan detect out-of-bounds access? Describe the redzone mechanism.

---

Next: `04-use-after-free-ub.md` — the most damaging C heap bug.
