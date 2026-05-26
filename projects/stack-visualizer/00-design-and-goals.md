# Project: Stack Visualizer

## 00 — Design and Goals

This project builds a small library that prints the running program's call stack at runtime: each frame's address, the return address, the function name (via `dladdr`), and (for known functions) the values of local variables.

After this project, you should:

- Understand stack-frame chaining at the machine level.
- Use inline assembly to read CPU registers.
- Resolve symbols at runtime with `dladdr`.
- Build a simple backtrace function.

This is what tools like `gdb`'s `backtrace`, `glibc`'s `backtrace()`, and `perf`'s call-graph walking do under the hood.

---

## What the Visualizer Produces

Example output (run from a function nested several calls deep):

```
Stack visualizer:
Frame 0: rbp=0x7ffe...a040 ret=0x55fa...1234 (inner+0x12)
Frame 1: rbp=0x7ffe...a080 ret=0x55fa...1256 (middle+0x1a)
Frame 2: rbp=0x7ffe...a0c0 ret=0x55fa...1278 (outer+0x10)
Frame 3: rbp=0x7ffe...a100 ret=0x55fa...129a (main+0x1c)
```

Four frames. For each: the frame pointer (an address on the stack), the return address (where execution resumes when this function returns), and the function name (with the byte offset from the function's start).

---

## How It Works (High Level)

1. **Read the current frame pointer** (`rbp` on x86-64) using inline assembly.
2. **Walk the chain** of saved frame pointers: each frame's `rbp` slot holds the previous frame's `rbp`.
3. **For each frame, read the return address** (at `[rbp + 8]`).
4. **Resolve the return address to a symbol** with `dladdr`.

Each frame links to the previous via the saved `rbp`. The chain ends when `rbp` is NULL (or invalid).

```
Frame N (current):      [saved_rbp_{N-1} | return_addr_{N-1}]
                            ↓
Frame N-1:              [saved_rbp_{N-2} | return_addr_{N-2}]
                            ↓
...                     ...
                            ↓
Frame 0:                [NULL or invalid]
```

---

## Requirements

The project requires:

- **Compiling without `-fomit-frame-pointer`**: the chain depends on `rbp` being the frame pointer. With `-fomit-frame-pointer` (default at `-O2`), `rbp` is general-purpose and the chain breaks.
- **Linking with `-ldl`**: for `dladdr`.
- **Symbol export**: compile with `-rdynamic` so `dladdr` can resolve symbols in the main executable.

```bash
gcc -fno-omit-frame-pointer -O0 -g -rdynamic stack_viz.c demo.c -ldl -o demo
```

---

## File Breakdown

- `01`: reading the frame pointer via inline assembly.
- `02`: walking the frame chain.
- `03`: resolving function names with `dladdr`.
- `04`: printing local variables (with a registration mechanism).
- `05`: demonstrating recursion.
- `06`: comparing with and without frame pointers.

By the end, you'll have a working backtrace function and understand the mechanics of stack unwinding.

---

## Why This Project Matters

Backtrace functionality appears in:

- Debug-print stack traces during development.
- Crash dumps (post-mortem analysis).
- Profilers (sampling-based, like `perf`).
- Memory allocators (jemalloc's leak detection captures stack traces).
- Logging frameworks.

Glibc provides `backtrace(3)` and `backtrace_symbols(3)`, but they're a black box. Building one yourself reveals the mechanics.

---

## Limitations

- Requires frame pointers. With `-fomit-frame-pointer`, the simple chain doesn't work; you'd need to parse DWARF unwind tables (much more complex).
- x86-64 only. Other architectures use different registers (`r11`/`fp` on ARM, etc.).
- Can only resolve symbols that are visible to `dladdr`. Static functions and non-exported symbols may show as `??`.
- Doesn't handle exceptions, signals, or other "weird" stack states.

For a production-quality backtrace, use glibc's `backtrace()` or libunwind. For learning, our simpler version is fine.

---

## A Worked Example: Frame Layout

Imagine four nested function calls. The stack:

```
High addr
      ┌─────────────────────┐
      │  main's locals      │
      ├─────────────────────┤
      │  return addr to libc│
      ├─────────────────────┤
      │  saved rbp (libc)   │  ← main's rbp
      ├─────────────────────┤
      │  arguments to outer │
      ├─────────────────────┤
      │  return to main+xx  │   (where main resumes after outer returns)
      ├─────────────────────┤
      │  saved rbp (main's) │  ← outer's rbp
      ├─────────────────────┤
      │  outer's locals     │
      ├─────────────────────┤
      │  return to outer+yy │
      ├─────────────────────┤
      │  saved rbp (outer's)│  ← middle's rbp
      ├─────────────────────┤
      │  middle's locals    │
      ├─────────────────────┤
      │  return to middle+zz│
      ├─────────────────────┤
      │  saved rbp (middle's)│ ← inner's rbp = current rbp
      ├─────────────────────┤
      │  inner's locals     │
      ├─────────────────────┤
Low addr
```

The chain:
- Current `rbp` points to "saved rbp (middle's)" in inner's frame.
- That word's value is middle's `rbp` (the saved value).
- middle's `rbp` points to "saved rbp (outer's)" in middle's frame, etc.

Walking the chain: follow each saved-rbp pointer one step up the stack.

The return address for each frame is at `rbp + 8` (one word above the saved rbp).

---

## Exercises

**Exercise** — Predict what your stack looks like at the deepest point in a simple recursive call. How many frames? What's the relationship between addresses?

**Exercise** — Compile a small program with `-fno-omit-frame-pointer` and another with `-fomit-frame-pointer`. Use `objdump -d` to see the prologue difference.

**Exercise** — `gdb`'s `bt` command shows backtraces. How does it know about frames? (Hint: combination of frame pointer and DWARF info.)

---

Next: `01-reading-the-frame-pointer.md` — inline assembly to access `rbp`.
