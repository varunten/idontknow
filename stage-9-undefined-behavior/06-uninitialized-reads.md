# 9.06 — Uninitialized Reads

## The Problem This File Solves

Reading the value of an uninitialized variable is undefined behavior. The bytes are whatever happened to be in that memory location — leftover from a previous function's stack frame, or fresh-from-the-OS zero-fill (for globals/BSS), or random for heap allocations. Reading them is UB; the compiler may exploit this. This file explains the rule, the symptoms, and the prevention.

---

## The Rule

C17 §6.7.9: an automatic (local) variable with no initializer has an **indeterminate value**. Reading an indeterminate value is UB if the variable's type doesn't allow a "trap representation" (which it usually does for integers and pointers).

In practice: reading any uninitialized local variable is UB. The compiler can:

- Return any value.
- Crash.
- Use the variable as if it has any value the optimizer needs.
- Propagate the UB through subsequent computations.

For globals and statics: zero-initialized (so reads return 0, defined).

For heap allocations from `malloc`: indeterminate (UB to read). Use `calloc` for zero-init.

---

## A Worked Example

```c
int main(void) {
    int x;
    printf("%d\n", x);    // UB: x is uninitialized
    return 0;
}
```

What does this print?

- Sometimes: whatever was on the stack from a previous function call (could be anything).
- Sometimes: a "consistent" garbage value (if the same code path is taken).
- Sometimes: zero (if the OS zero-fills the stack on entry, which Linux does for the initial frame).
- Sometimes: nothing — the compiler may optimize the read away under UB rules.

Compile with `-O0` and `-O2`. The output may differ.

---

## How the Optimizer Exploits Uninitialized Reads

```c
int f(int condition) {
    int x;
    if (condition) {
        x = 1;
    }
    return x;     // x might be uninitialized
}
```

The compiler reasons:
- If `condition` is true, `x = 1` and `x = 1`.
- If `condition` is false, `x` is uninitialized; reading is UB.
- By assumption, UB doesn't happen, so `condition` is true.
- Therefore `x = 1` always.
- Return constant 1.

The function always returns 1, even when called with `condition = 0`. Without the assumption, the compiler would warn (most do) or emit code that reads garbage.

In real code, this means: if there's a path where a variable is uninitialized, and you read it, the compiler may "deduce" that path doesn't happen and optimize aggressively.

---

## Where Uninitialized Memory Lives

### Local Variables

Live on the stack. Their bytes are whatever the stack contains at that location.

```c
void f(void) {
    int x;
    // x's address holds whatever was there from a previous function call's locals
}
```

The bytes are NOT zero. Even if you "know" the OS zero-fills the stack at process start, subsequent function calls write to the stack, and those writes persist (until overwritten or the function returns and a new function reuses the space).

### `malloc`-Allocated Memory

The block's bytes are whatever the allocator returns. For a fresh block (just from the OS), they may be zero. For a recycled block (from the allocator's free list), they are whatever the previous user wrote.

```c
int *p = malloc(sizeof(int));
printf("%d\n", *p);    // UB: indeterminate value
```

Always initialize after `malloc`. Or use `calloc`:

```c
int *p = calloc(1, sizeof(int));   // *p == 0
```

### Global Variables and Statics

Zero-initialized by the OS at program start (Stage 3.04). Reading them is defined.

```c
int g_count;    // 0 at program start
```

This is one reason `static` and globals are sometimes preferred over locals for "initial state" variables.

### `struct` Initialization

```c
struct Point pt;     // pt.x and pt.y uninitialized
struct Point pt = {0};       // pt.x = 0, pt.y = 0
struct Point pt = {.x = 5};  // pt.x = 5, pt.y = 0
```

A partial designated initializer zero-initializes the unspecified fields.

For zero-init of a whole struct, `{0}` is the canonical form. `memset(&pt, 0, sizeof(pt))` is equivalent and also widely used.

---

## Common Bug Patterns

### 1. Uninitialized Counter

```c
int sum;     // not zero
for (int i = 0; i < n; i++) sum += arr[i];
return sum;
```

Initial `sum` is garbage. Result is garbage + correct sum = garbage.

Fix: `int sum = 0;`.

### 2. Path-Dependent Initialization

```c
int result;
if (condition) {
    result = compute_a();
} else if (other_condition) {
    result = compute_b();
}
// missing else: result may be uninitialized
return result;
```

If neither condition holds, `result` is uninitialized. Compiler may warn.

Fix: provide a default:

```c
int result = 0;     // or some sentinel
if (...) result = ...;
else if (...) result = ...;
return result;
```

### 3. Partially Filled Struct

```c
struct Foo foo;
foo.x = 5;
// foo.y is uninitialized
process(foo);
```

If `process` reads `foo.y`, UB.

Fix: initialize the whole struct.

### 4. `malloc` Without `calloc`

```c
struct Big *p = malloc(sizeof(struct Big));
// fields are uninitialized
use(p);
```

Each field needs initialization. If any field is read before being set, UB.

Use `calloc(1, sizeof(struct Big))` for zero-init, or initialize each field explicitly.

---

## Compiler Warnings

GCC and Clang detect many uninitialized-use cases:

```c
int x;
return x;
```

`gcc -Wall`:

```
warning: 'x' is used uninitialized in this function [-Wuninitialized]
```

But the analysis is conservative. For complex flow paths, the compiler may miss the bug. Enable `-Wmaybe-uninitialized` for more warnings (also more false positives).

In CI: treat uninitialized-use warnings as errors.

---

## Detection: MemorySanitizer

For comprehensive detection, MemorySanitizer (Clang only):

```bash
clang -fsanitize=memory -g code.c -o code
```

MSan tracks "is each byte initialized?" through every operation. Reads from uninitialized bytes are reported with a stack trace.

```
==12345==WARNING: MemorySanitizer: use-of-uninitialized-value
    #0 0x55fa1234 in main code.c:5
  Uninitialized value was created by an allocation here:
    ...
```

MSan is more invasive than ASan (~3× slowdown), but it catches a class of bugs no other tool finds.

For projects without Clang, Valgrind's memcheck catches some uninitialized reads, with different tradeoffs (~20× slowdown, but doesn't require recompilation).

---

## A Subtle Trap: "Optimistic" Use of Uninitialized

```c
int compute(int n) {
    int result;
    for (int i = 0; i < n; i++) {
        result = expensive_calc(i);
    }
    return result;
}
```

If `n > 0`, `result` is assigned at least once. If `n == 0`, `result` is uninitialized. Reading on return is UB.

Compiler may:
- Emit a warning.
- Return 0 (if the optimizer decides "this path doesn't happen").
- Return garbage from the stack.

Always handle the `n == 0` case:

```c
int compute(int n) {
    int result = 0;     // or a sentinel
    for (int i = 0; i < n; i++) {
        result = expensive_calc(i);
    }
    return result;
}
```

---

## A Trap: Calloc Doesn't Initialize "Smart"

```c
struct Foo *p = calloc(1, sizeof(struct Foo));
```

This zero-fills all bytes of the struct. For most types, this is a valid initial value:

- `int`: 0.
- `double`: +0.0.
- pointer: NULL (typically — recall the standard doesn't strictly require NULL pointers to be all-zero, though it's universal in practice).

But for some types, all-zero is NOT a valid initial value:

- A `bool` may be 0 (false), but a struct with a `bool` field set to "true" needs an explicit assignment.
- A flag value (an enum) may need a specific non-zero default.

So `calloc` is a useful default for "I want all fields zero" but not "I want every field to be its idiomatic default." Use explicit field initialization for non-trivial cases.

---

## Why Reading Uninitialized Is Defined-Behavior-Worth Preserving

Some uses of uninitialized memory are intentional and beneficial:

- A buffer used to receive data from a system call: don't waste time zeroing if the syscall will overwrite anyway.
- A field used by some code paths but not others: don't pay the init cost for code that doesn't need it.

C trusts the programmer to use uninitialized memory correctly. The cost: bugs when the programmer makes a mistake.

Modern C++ has `std::optional<T>` to make "uninitialized" explicit (it's `nullopt` instead). In C, there's no language-level mechanism; discipline and tools are the answer.

---

## Exercises

**Exercise 9.06.1** — Write a function that declares `int x;` and returns it. Compile with `-Wall` and observe the warning.

**Exercise 9.06.2** — Force the compiler not to warn (e.g., via complex control flow). Compile with `-O2`. Predict what value is returned. Run and verify.

**Exercise 9.06.3** — Run a buggy program under MSan. Capture the output.

**Exercise 9.06.4** — Why does `calloc` zero-initialize but `malloc` doesn't? Speculate on the design tradeoff.

**Exercise 9.06.5** — A struct has a `bool` field. After `calloc`, what is the `bool`? Is it valid in C?

---

Next: `07-what-compilers-do-with-ub.md` — a survey of real-world transformations.
