# 4.11 — Pointer Bugs and Sanitizers

## The Problem This File Solves

Pointer bugs are the single most common cause of memory corruption in C/C++. They are also among the hardest to debug, because they often produce delayed, distant, nondeterministic symptoms. Compiler-instrumented **sanitizers** can catch nearly all of them at runtime, with stack traces pointing to both the bug and the original allocation. This file enumerates the four canonical pointer bugs and explains how to use the sanitizers that detect them.

---

## The Four Canonical Pointer Bugs

### 1. Null Dereference

```c
int *p = NULL;
*p = 42;
```

The simplest bug, and the most reliable to detect: dereferencing `NULL` triggers a page fault (Stage 4.04). On any system with a null guard page (Linux, macOS, Windows on modern hardware), the program crashes immediately with `SIGSEGV`.

Detection: any debugger; `gdb` stops at the offending instruction. No sanitizer needed (though UBSan can catch null dereferences at compile-time-known sites).

### 2. Dangling Pointer Dereference (Use-After-Free, Use-After-Return)

```c
int *p = malloc(64);
free(p);
*p = 100;     // use-after-free
```

Or:

```c
int *bad(void) { int x = 42; return &x; }
int *p = bad();
*p = 100;     // use-after-return
```

Symptoms: silent corruption, delayed crashes, nondeterministic behavior. Pointer "appears" valid, but reads or writes affect memory the program no longer owns.

Detection: **AddressSanitizer (ASan)**. It "quarantines" freed memory and marks it inaccessible; subsequent access triggers an immediate report with full stack traces.

### 3. Out-of-Bounds Access (Buffer Overflow)

```c
int arr[10];
arr[10] = 0;       // out of bounds; arr[10] is one past the end
arr[100] = 0;      // wildly out of bounds
char *p = malloc(8);
p[8] = 0;          // out of bounds
```

The compiler typically doesn't catch this — array indices are just pointer arithmetic. Writing past the end corrupts adjacent memory (the next variable on the stack, the allocator's bookkeeping on the heap, etc.).

This is the canonical security bug. Buffer overflows on the stack can overwrite the return address, redirecting execution to attacker code. Heap overflows can corrupt allocator data, leading to arbitrary writes elsewhere. CVE databases are full of these.

Detection: **AddressSanitizer**. It places "redzones" around every allocation and stack variable; out-of-bounds access lands in a redzone and triggers a report.

### 4. Uninitialized Pointer Access

```c
int *p;
*p = 42;       // p holds whatever garbage was on the stack
```

The garbage may be a valid-looking address. Writing to it corrupts unrelated memory. Reading from it returns unrelated data.

Detection: **MemorySanitizer (MSan)** catches reads from uninitialized memory; some compilers warn about uninitialized variables at compile time but cannot catch all cases. UBSan does not catch this — it's specifically MSan's domain.

---

## Bonus Bugs

Beyond the four basics, several specific patterns deserve their own names:

### Double-Free

```c
free(p);
free(p);
```

Two frees of the same pointer corrupt the allocator. ASan catches it.

### Invalid Free

```c
int x;
free(&x);           // freeing a stack address
char *p = malloc(64);
free(p + 4);        // freeing an interior pointer (not the malloc return)
```

`free` requires either NULL or a pointer that was returned by `malloc`/`calloc`/`realloc`. Anything else corrupts the allocator. ASan catches both forms.

### Memory Leak

```c
int *p = malloc(64);
// ... function returns without freeing p
```

Not a corruption bug, but a resource leak. The memory stays allocated forever. Long-running programs accumulate leaks until they exhaust RAM.

Detection: **LeakSanitizer (LSan)**, often bundled with ASan. Reports at program exit which allocations were never freed, with the allocation stack trace.

### Strict Aliasing Violation

```c
float f = 3.14f;
uint32_t bits = *(uint32_t *)&f;     // strict aliasing UB
```

Treating one type as another via a pointer cast violates the strict aliasing rule. The compiler may have assumed `float *` and `uint32_t *` don't alias and optimized accordingly. Use `memcpy` instead.

We cover this in detail in Stage 9.05.

---

## AddressSanitizer (ASan)

**ASan** is a compiler-instrumented runtime that catches memory corruption bugs as they occur.

### Enabling

```bash
gcc -fsanitize=address -O0 -g code.c -o code
clang -fsanitize=address -O0 -g code.c -o code
```

Both GCC and Clang support ASan. Add `-O1` if you want optimization (more aggressive optimizations may interfere). The `-g` flag includes debug symbols so stack traces show file/line numbers.

### What It Catches

| Bug                    | ASan catches? |
|------------------------|---------------|
| Heap buffer overflow   | Yes           |
| Stack buffer overflow  | Yes           |
| Use-after-free         | Yes           |
| Double-free            | Yes           |
| Invalid free           | Yes           |
| Memory leak            | Yes (with LSan, usually bundled) |
| Stack use-after-return | Yes (with `ASAN_OPTIONS=detect_stack_use_after_return=1`, expensive) |
| Use of uninitialized memory | No (use MSan) |
| Data races             | No (use TSan) |

### Sample Output

```
==12345==ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000010 at pc 0x55fa1234 bp 0x7ffeabcd1000 sp 0x7ffeabcd0ff0
WRITE of size 4 at 0x602000000010 thread T0
    #0 0x55fa1234 in main /path/to/code.c:10
    #1 0x7f8765432 in __libc_start_main
    #2 0x55fa10ff in _start

0x602000000010 is located 0 bytes inside of 64-byte region
freed by thread T0 here:
    #0 0x55fa5678 in free
    #1 0x55fa1230 in main /path/to/code.c:8

previously allocated by thread T0 here:
    #0 0x55fa9876 in malloc
    #1 0x55fa1228 in main /path/to/code.c:6
```

The report gives:
- The bug type (heap-use-after-free).
- The instruction pointer and stack pointer at the crash.
- Stack trace at the time of the bad access.
- Stack trace at the time of the original `free`.
- Stack trace at the time of the original `malloc`.

You can trace the bug from cause to symptom in a few seconds. Without ASan, this might take a day.

### Performance Cost

ASan adds about 2× CPU overhead and 3× memory overhead. Programs run slower but produce the same observable behavior (minus the bugs ASan catches).

**Always run your tests under ASan.** A CI job that runs the test suite with `-fsanitize=address` catches the majority of memory bugs before they reach production.

---

## UndefinedBehaviorSanitizer (UBSan)

**UBSan** detects various flavors of undefined behavior at runtime:

```bash
gcc -fsanitize=undefined -O0 -g code.c -o code
```

What it catches:

- Signed integer overflow.
- Division by zero.
- Shifting by too many bits (or by negative amounts).
- Null pointer dereference (some cases).
- Misaligned pointer access.
- Invalid casts (e.g., out-of-range float to int).
- Loading invalid bool / enum values.

Sample output:

```
code.c:5:14: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

UBSan is lighter weight than ASan (~20% overhead) and orthogonal. Use both:

```bash
gcc -fsanitize=address,undefined -O0 -g code.c -o code
```

Most C/C++ projects should enable both in CI.

---

## MemorySanitizer (MSan)

**MSan** detects reads from uninitialized memory. Clang only; not available in GCC.

```bash
clang -fsanitize=memory -O0 -g code.c -o code
```

MSan tracks "uninitialized" as a property of each byte. Allocations start uninitialized; assignments propagate initialization; reads from uninitialized bytes report.

Performance: ~3× overhead. Combine with ASan for full coverage in CI (but they can't both run in the same binary — pick one per CI job).

---

## ThreadSanitizer (TSan)

For multithreaded code, **TSan** detects data races:

```bash
gcc -fsanitize=thread -O0 -g code.c -o code
```

Data race = two threads access the same memory simultaneously, at least one is a write, and no synchronization (mutex, atomic operation) orders them. TSan instruments every memory access and reports races.

Performance: ~5–10× overhead. Reserve for tests that exercise multithreaded code.

---

## Valgrind: An Alternative Without Recompilation

**Valgrind** is a runtime instrumentation framework that catches similar bugs without recompiling:

```bash
valgrind --tool=memcheck ./code
```

It catches use-after-free, heap overflow, uninitialized reads, leaks. The downside: ~20× slowdown (significantly worse than ASan). Valgrind is the right choice when you cannot recompile the program (e.g., debugging a deployed binary).

Valgrind also offers other tools:
- `helgrind` / `drd`: data race detection.
- `callgrind`: profiling.
- `cachegrind`: cache simulation.

---

## A Sanitizer Workflow

1. **Compile with `-Wall -Wextra -Werror`.** Treat warnings as errors. Many bugs the sanitizers catch could have been caught at compile time by warnings.

2. **Set up a sanitizer build in your test infrastructure.** A `make test_sanitized` target that builds with `-fsanitize=address,undefined` and runs the tests.

3. **Run the sanitizer build in CI.** Every commit gets verified.

4. **Reproduce production crashes with sanitizers.** When a customer hits a crash, attempt to reproduce locally with sanitizers — they often pinpoint the underlying memory bug.

5. **Don't ship sanitizer builds to production.** The 2× overhead is too much for most workloads. ASan is a development and CI tool, not a runtime safety net.

---

## Why Sanitizers Aren't Enough

Sanitizers catch *some* bugs, not all. Bugs they miss:

- **Logic errors**: a memory access that's "valid" by sanitizer rules but wrong by your program's intent.
- **Bugs not exercised by tests**: a sanitizer only catches bugs that actually execute during the test run.
- **Race conditions in untested code paths**: TSan can only see what runs.

The right model: sanitizers are a **safety net**, not a **substitute for thinking**. They catch the bugs you didn't anticipate; they don't write correct code for you.

---

## End of Stage 4

You now have a complete model of pointers:

- A pointer is a variable holding an address.
- The type of the pointer affects dereference size and arithmetic scaling, but not the size of the pointer itself.
- `*` dereferences (two-step model: address, then bytes at that address).
- `&` takes the address of an lvalue.
- `NULL` is the conventional sentinel for "no value."
- `const` clarifies whether the pointer or data is mutable.
- `void *` holds any address without a type; cannot be dereferenced or arithmetic'd directly.
- Function pointers hold the address of compiled code; common for callbacks and dispatch tables.
- Dangling pointers (use-after-free, use-after-return) are the most damaging C bugs; sanitizers detect them.

Stage 5 builds on pointers to explain arrays and the array/pointer relationship — they are related but not identical, and the distinction matters.

---

## Exercises

**Exercise 4.11.1** — Write a small program with a deliberate heap buffer overflow. Compile and run, first without sanitizers (does it crash? does it produce wrong output? does it appear to work?), then with `-fsanitize=address`. Compare the output.

**Exercise 4.11.2** — Compile a program with a signed overflow under `-fsanitize=undefined`. Show the runtime error message.

**Exercise 4.11.3** — Write a program with an obvious memory leak (allocate, return without freeing). Run under `-fsanitize=address` (which includes LeakSanitizer). Confirm the leak report at program exit.

**Exercise 4.11.4** — Set up a CMake or Makefile rule that builds your project with `-fsanitize=address,undefined`. Add a `make test_sanitized` target that runs the test suite.

**Exercise 4.11.5** — Explain in your own words why sanitizers should be on during development but off in production. What is the tradeoff?

---

This completes Stage 4. Stage 5 (arrays and pointer arithmetic) begins next.
