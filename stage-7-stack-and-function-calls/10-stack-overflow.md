# 7.10 — Stack Overflow

## The Problem This File Solves

The stack has a finite size. When a program's calls exceed it — through deep recursion, large local arrays, or infinite recursion — the stack pointer descends past the end of the allocated stack region and hits the **guard page**. The hardware faults; the OS sends `SIGSEGV`. This file explains the mechanism, the symptoms, and the common causes.

---

## The Stack Has a Limit

On Linux, the default user-mode stack size is **8 MB** (`RLIMIT_STACK`, set by `ulimit -s`). When the program starts, the OS reserves this much virtual address space for the stack, plus a small **guard page** at the bottom.

```
Stack region (8 MB on default Linux)

High address (initial stack top)
   ┌──────────────────────────────┐
   │  Initial frames (main, etc.) │   ← rsp starts here
   │                              │
   │  More frames as program runs │
   │                              │
   │     ↓ rsp grows downward    │
   │                              │
   │                              │
   │                              │
   ├──────────────────────────────┤   ← lower end of stack (the limit)
   │                              │
   │      Guard page              │
   │      (unmapped, 4 KB)        │
   │                              │
Low address
```

When `rsp` descends below the lower end, the next push touches the guard page. The guard page is unmapped (no physical backing, no page-table entry). The CPU faults with a "page not present" exception. The OS catches it, recognizes "this is a stack overflow," and sends `SIGSEGV` to the process.

The default action for `SIGSEGV` is to print "Segmentation fault" and terminate the process.

---

## Common Causes

### 1. Infinite Recursion

```c
void forever(int n) {
    forever(n + 1);
}
```

Every call pushes a new frame. The stack grows unboundedly until it hits the guard page.

A typical frame on x86-64 might be 32-64 bytes. 8 MB / 32 = ~250,000 frames. Each call adds one frame; eventually, a frame's `sub rsp, X` lands past the limit.

### 2. Deep But Bounded Recursion

```c
int sum(int n) {
    if (n == 0) return 0;
    return n + sum(n - 1);
}

sum(10000000);
```

10 million recursive calls × 32 bytes/frame = 320 MB. Far exceeds 8 MB. Overflow happens partway through.

Fix: rewrite as iteration, or use a tail-recursive form (with TCO, Stage 7.09).

### 3. Large Local Arrays

```c
void f(void) {
    int buf[1000000];      // 4 MB
    int buf2[2000000];     // 8 MB
}
```

Each function's prologue does `sub rsp, FRAME_SIZE`. Here, FRAME_SIZE is 12 MB — exceeding the default 8 MB stack. When the prologue's `sub rsp` decrements past the limit, the CPU touches the guard page (actually, the next access does; the `sub rsp` itself doesn't fault, but the first memory access into the new region does).

Fix: declare large arrays as `static` (BSS), or allocate with `malloc`. Static arrays live in BSS; heap allocations live on the heap. Neither uses the stack.

```c
void f(void) {
    static int buf[1000000];     // BSS — no stack use
    int *heap_buf = malloc(1000000 * sizeof(int));   // heap
    // use heap_buf
    free(heap_buf);
}
```

### 4. Variable-Length Arrays (VLAs) With Large Sizes

```c
void f(int n) {
    int arr[n];     // VLA: size at runtime
}

f(10000000);     // 40 MB — overflow
```

Even though the source looks innocuous, a runtime `n` of millions allocates millions of int-slots on the stack. VLAs make stack usage data-dependent, making overflows hard to predict.

Prefer `malloc` for large dynamic sizes.

### 5. Excessive Argument Passing

Passing a struct of 1 MB by value:

```c
struct Big { int arr[1000000]; };

void f(struct Big b);     // accepts 4 MB by value

struct Big huge;
f(huge);     // copies 4 MB onto the stack
```

The compiler copies the struct to a stack location for the callee. Two large structs on the stack = 8 MB. Overflow.

Fix: pass by pointer (`const struct Big *`), not by value.

---

## Symptoms

A stack overflow typically manifests as `SIGSEGV` with the crash address near the bottom of the stack region:

```
$ ./recurse
Segmentation fault (core dumped)
```

`gdb` confirms:

```
(gdb) run
Program received signal SIGSEGV, Segmentation fault.
0x000055555555512a in forever (n=85432) at recurse.c:2
(gdb) info frame
Stack level 0, frame at 0x7ffffe801000:
 rip = 0x55555555512a in forever; saved rip = 0x55555555512a
 ...
(gdb) info registers rsp
rsp            0x7ffffe800ff8
```

`rsp` is near the bottom of the stack (the address `0x7ffffe800ff8` is much lower than the initial stack top of, say, `0x7ffffffff000`). The function tried to push more onto the stack; the page below was unmapped.

A backtrace shows the chain:

```
(gdb) bt 5
#0  0x000055555555512a in forever (n=85432)
#1  0x0000555555555133 in forever (n=85431)
#2  0x0000555555555133 in forever (n=85430)
#3  0x0000555555555133 in forever (n=85429)
#4  0x0000555555555133 in forever (n=85428)
```

85,000+ frames stacked. Each adds 32-64 bytes. The bug: infinite recursion.

---

## Stack Overflow Is Not Always a "Crash"

In some pathological cases, a stack overflow can corrupt other memory if the guard page is too small to catch all the offsets:

```c
void f(void) {
    char buf[16384];     // 16 KB — bigger than a single 4 KB guard page
    buf[100] = 0;        // accesses an offset deep into the buffer
}
```

If the previous frame consumed memory close to the bottom of the stack, and this function's `buf` extends past the guard page into unrelated memory (typically a heap region or another stack), the access might not fault — it might corrupt unrelated data.

Linux mitigates this with **stack-clash protection** (`-fstack-clash-protection` in GCC 8+), which inserts probe instructions to touch each page of the stack as the frame is allocated. This ensures the guard page is hit before the function can access unmapped memory beyond it.

Enable in security-sensitive code:

```
gcc -fstack-clash-protection
```

---

## Adjusting the Stack Limit

```bash
$ ulimit -s              # show current limit (KB)
8192
$ ulimit -s 16384         # set to 16 MB
$ ulimit -s unlimited     # remove limit (still bounded by kernel)
```

Programs run after the change inherit the new limit. The change applies to the shell session.

For a single program:

```bash
$ ulimit -s 16384 && ./my_program
```

Or set programmatically with `setrlimit(RLIMIT_STACK, ...)` from your code.

For multithreaded programs, the main thread uses the process's stack limit; other threads have their own (set via `pthread_attr_setstacksize`).

---

## Avoiding Stack Overflow

Practical guidelines:

1. **Don't recurse deeply.** Convert to iteration for any algorithm where depth scales with input size.
2. **Don't put large arrays on the stack.** Use `malloc` or `static`.
3. **Don't pass large structs by value.** Use pointers.
4. **Be wary of VLAs with runtime-determined large sizes.**
5. **Enable stack-clash protection** in security-sensitive builds.

For multithreaded code:

6. **Set per-thread stack sizes explicitly.** Default thread stacks are 8 MB; if you have 1000 threads, that's 8 GB just for stacks.

---

## Worked Example: Diagnosing a Stack Overflow

```c
#include <stdio.h>

void recurse(int depth) {
    char buf[1024];
    sprintf(buf, "depth=%d", depth);
    recurse(depth + 1);
}

int main(void) {
    recurse(0);
    return 0;
}
```

Each frame holds the `buf` array (1024 bytes) plus the saved rbp, return address, and other state. Frame size: ~1056 bytes.

8 MB / 1056 ≈ 7800 frames. So the program crashes after ~7800 recursion levels.

Confirm:

```
$ gcc recurse.c -o recurse
$ ./recurse
Segmentation fault
$ gdb ./recurse
(gdb) run
(gdb) bt | head -10
(gdb) bt | wc -l
```

Frame count should be close to the predicted limit.

Fix: convert to iteration:

```c
int main(void) {
    int depth = 0;
    while (1) {
        char buf[1024];
        sprintf(buf, "depth=%d", depth);
        depth++;
    }
}
```

This runs forever (no overflow) because each iteration reuses the same frame.

---

## End of Stage 7

You now understand C function calls at the machine level:

- The stack grows down on x86-64; `rsp` always points to the top (lowest used address).
- Each function call has a frame with locals, saved registers, return address, and (optionally) a saved frame pointer.
- The calling convention (System V AMD64 on Linux) specifies how arguments and return values are passed.
- The function prologue sets up the frame; the epilogue tears it down.
- Recursion uses one frame per call; the stack depth equals the recursion depth.
- Tail call optimization can recycle the current frame for the callee, but C doesn't require it.
- The stack has a fixed size (default 8 MB on Linux); exceeding it crashes the program.

Stage 8 covers the heap: dynamic allocation through `malloc` and `free`, the allocator's internals, fragmentation, and common heap bugs.

---

## Exercises

**Exercise 7.10.1** — Write `int forever(int n) { return forever(n+1); }` and run. Predict the crash depth based on default 8 MB stack and frame size ~32 bytes. Verify by counting frames in `gdb`.

**Exercise 7.10.2** — Declare `int buf[10000000]` as a local. Compile and run. Predict the crash. Compare to declaring `static int buf[10000000]` — does it crash?

**Exercise 7.10.3** — Pass a large struct by value vs by pointer. Time both. Which is faster? Which uses more stack?

**Exercise 7.10.4** — On Linux, set `ulimit -s 1024` (1 MB stack). Run a small program with moderate recursion. Compare the crash point to the 8 MB default.

**Exercise 7.10.5** — What is `-fstack-clash-protection` and why does it matter? Construct a scenario where it would catch a bug that the default guard page wouldn't.

---

This completes Stage 7. Stage 8 (heap and allocation) begins next.
