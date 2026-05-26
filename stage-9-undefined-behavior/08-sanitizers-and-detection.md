# 9.08 — Sanitizers and Detection

## The Problem This File Solves

The C language doesn't catch UB at runtime by default. Sanitizers — compiler-instrumentation tools — add runtime checks that detect most categories of UB. This file collects the sanitizers, what each catches, the cost, and how to use them in development and CI.

---

## The Big Four

### AddressSanitizer (ASan)

```bash
gcc -fsanitize=address -g code.c -o code
```

What it catches:
- Heap buffer overflow / underflow.
- Stack buffer overflow.
- Use-after-free.
- Use-after-return (with `ASAN_OPTIONS=detect_stack_use_after_return=1`).
- Double-free.
- Invalid `free` (freeing a pointer that wasn't from `malloc`).
- Memory leaks (with LeakSanitizer, bundled by default).

Cost: ~2× CPU, ~3× memory.

Best for: comprehensive memory safety checking. **Run your test suite under ASan in CI.**

### UndefinedBehaviorSanitizer (UBSan)

```bash
gcc -fsanitize=undefined -g code.c -o code
```

What it catches:
- Signed integer overflow.
- Division by zero.
- Shift counts out of range.
- Misaligned pointer access.
- Null dereference (some cases).
- Invalid float-to-int casts (NaN, out-of-range).
- Loading invalid bool/enum values.

Cost: ~20% CPU.

Best for: catching arithmetic UB. Cheap enough to bundle with ASan: `-fsanitize=address,undefined`.

### MemorySanitizer (MSan)

```bash
clang -fsanitize=memory -g code.c -o code
```

What it catches:
- Reads from uninitialized memory.

Cost: ~3× CPU, ~3× memory.

Limitations: Clang only (no GCC version). All libraries (libc, etc.) must also be instrumented for full accuracy; uninstrumented libraries can cause false positives. Use the MSan-built libraries available on many distros.

Best for: catching uninitialized reads, which no other sanitizer detects.

### ThreadSanitizer (TSan)

```bash
gcc -fsanitize=thread -g code.c -o code
```

What it catches:
- Data races: two threads access the same memory, at least one writes, no synchronization.
- Some deadlocks.

Cost: ~5-15× CPU, ~5-10× memory.

Best for: multithreaded code. Catches concurrency bugs that are otherwise nearly impossible to find.

---

## Combining Sanitizers

ASan + UBSan can be combined:

```bash
gcc -fsanitize=address,undefined -g code.c -o code
```

This is a common production CI setup.

ASan + MSan cannot be combined (they conflict). Choose one per CI job.

TSan can usually be combined with UBSan but not with ASan.

---

## Output Examples

ASan on heap-use-after-free:

```
==12345==ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000010
WRITE of size 4 at 0x602000000010 thread T0
    #0 0x55fa1234 in main code.c:10
    #1 0x7f5544 in __libc_start_main
freed by thread T0 here:
    #0 0x55fa5678 in free
    #1 0x55fa1230 in main code.c:8
previously allocated by thread T0 here:
    #0 0x55fa9876 in malloc
    #1 0x55fa1228 in main code.c:6
```

UBSan on signed overflow:

```
code.c:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

MSan on uninitialized read:

```
==12345==WARNING: MemorySanitizer: use-of-uninitialized-value
    #0 0x55fa1234 in main code.c:5
Uninitialized value was created by an allocation here:
    #0 0x55fa9876 in malloc
    #1 0x55fa1230 in main code.c:3
```

TSan on data race:

```
WARNING: ThreadSanitizer: data race
  Write of size 4 at 0x7fff... by thread T1:
    #0 thread_func code.c:5
  Previous read of size 4 at 0x7fff... by main thread:
    #0 main code.c:10
```

Each report gives:
- The bug class.
- The location of the bad access.
- Stack trace.
- (For relevant bugs) location of the original allocation, free, or earlier access.

This information is usually enough to pinpoint the bug in seconds, vs hours or days without sanitizers.

---

## Sanitizer Configuration

Each sanitizer has options set via environment variables:

```bash
ASAN_OPTIONS="detect_leaks=1:halt_on_error=1" ./code
UBSAN_OPTIONS="print_stacktrace=1" ./code
MSAN_OPTIONS="halt_on_error=1" ./code
TSAN_OPTIONS="halt_on_error=1" ./code
```

Common options:
- `halt_on_error=1`: stop on first error (default is to continue).
- `detect_leaks=1`: enable LeakSanitizer in ASan.
- `print_stacktrace=1`: include stack traces in error messages.
- `abort_on_error=1`: call `abort()` instead of `exit()` (useful for core dumps).
- `suppressions=file.txt`: ignore specific known false positives.

For CI, halt on first error and print full stack traces.

---

## When to Use Each

| Situation               | Recommended sanitizer(s)        |
|-------------------------|----------------------------------|
| Development             | ASan + UBSan                    |
| CI for memory safety    | ASan + UBSan                    |
| Catching uninit reads   | MSan (separate job)             |
| Multithreaded code      | TSan (separate job)             |
| Production              | None (cost too high)            |
| Profile after release   | ASan with LSan in a beta build  |

A common CI setup:

- Job 1: build with `-fsanitize=address,undefined`, run tests.
- Job 2 (separate): build with `-fsanitize=thread`, run multithreaded tests.

The first catches memory bugs and arithmetic UB; the second catches data races.

---

## What Sanitizers Don't Catch

- **Logic errors**: a "valid" memory access that's wrong by program semantics.
- **Bugs not exercised by tests**: the sanitizer only catches what runs.
- **Race conditions without writes** (some TSan algorithms miss these).
- **UB in code paths not covered by the test suite**.
- **Hardware bugs and OS bugs** (sanitizers operate above the kernel).

Sanitizers are tools, not substitutes for thinking. They catch a class of bugs; you must still write code that does what you intend.

---

## Valgrind: A No-Recompile Alternative

```bash
valgrind --tool=memcheck ./code
```

Valgrind is a binary-instrumentation framework. Catches similar bugs to ASan, without requiring recompilation. Useful when you can't rebuild (e.g., debugging a deployed binary).

Costs: ~20× slowdown (much worse than ASan), but no compile-time integration needed.

Other Valgrind tools:
- `helgrind`/`drd`: data race detection.
- `callgrind`: call-graph profiling.
- `cachegrind`: cache simulation.

For testing, ASan is preferable. For one-off debugging of binaries you can't modify, Valgrind is invaluable.

---

## Static Analysis

Complementary to runtime sanitizers: tools that analyze source code without running it.

- **Clang Static Analyzer**: ships with Clang. Run `scan-build make`.
- **Coverity**: commercial; widely used in industry.
- **Infer**: Facebook's open-source analyzer.
- **PVS-Studio**: commercial; popular for C/C++.

Static analyzers catch bugs sanitizers miss (e.g., dead code paths) but also produce false positives. Use them in addition to, not instead of, sanitizers.

---

## A Cleaning Workflow

For a C codebase:

1. **Compile with `-Wall -Wextra -Werror`.** Warnings become errors. Many warn about UB.

2. **Add a CI job with `-fsanitize=address,undefined`.** Run the test suite. All tests must pass cleanly.

3. **Add a CI job with `-fsanitize=thread`** if multithreaded. All tests must pass.

4. **Run the test suite locally with sanitizers before submitting.** Don't waste CI cycles on bugs you could find in 30 seconds.

5. **Run a static analyzer** in CI (Clang Static Analyzer is free and easy to integrate).

6. **In production**, ship without sanitizers (too costly), but log enough to diagnose issues. If you hit a bug in production, try to reproduce locally with sanitizers.

This workflow catches the vast majority of memory and UB bugs before they reach users.

---

## End of Stage 9

You have completed the conceptual material of the series:

- Stage 0: bits, bytes, hex, the CPU's load/store model.
- Stage 1: integer representation, two's complement, overflow.
- Stage 2: floating-point, IEEE-754, precision and rounding.
- Stage 3: virtual memory, address spaces, address-space layout.
- Stage 4: pointers as addresses; dereference, arithmetic, `const`, `void *`, function pointers.
- Stage 5: arrays and the array/pointer relationship.
- Stage 6: structs, alignment, padding, field ordering.
- Stage 7: stack frames, function call mechanics, recursion, stack overflow.
- Stage 8: heap, `malloc`/`free`, fragmentation, allocator strategies.
- Stage 9: undefined behavior, what compilers do with it, sanitizers.

The projects (Hex Viewer, Memory Inspector, Custom malloc, Stack Visualizer, Struct Layout Analyzer, Pointer-Based Dynamic Array) follow next. Each builds a concrete program that exercises one or more stages.

You should now be able to:

- Draw the byte layout of any integer, float, struct, or pointer you write.
- Explain exactly what happens in RAM during a function call and return.
- Explain `malloc` at the level of its data structures, not as a black box.
- Identify undefined behavior in code and explain what the compiler may do with it.
- Read a hex dump and identify what you're looking at.

If you finished all the exercises, you've also produced concrete artifacts (diagrams, code, written explanations) that demonstrate understanding. Keep them — they're the receipts.

---

## Exercises

**Exercise 9.08.1** — Add a sanitizer-enabled CI job to a project you maintain (or a simple project you create). Run the test suite. Fix any reported issues.

**Exercise 9.08.2** — Construct examples of each UB class (signed overflow, out-of-bounds, use-after-free, uninitialized read, strict aliasing). Run each under the appropriate sanitizer. Capture the output.

**Exercise 9.08.3** — Compare ASan and Valgrind on the same buggy program. Which is faster? Which gives clearer output?

**Exercise 9.08.4** — Find a real C project with no sanitizer in CI. Add one. Did it find bugs?

**Exercise 9.08.5** — Why are sanitizers not enabled in production builds? Quantify the cost.

---

This completes Stage 9 and the conceptual material of the series. The projects follow.
