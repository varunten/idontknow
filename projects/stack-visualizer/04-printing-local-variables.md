# Project: Stack Visualizer

## 04 — Printing Local Variables

Add a mechanism for functions to register their local variables, so the visualizer can print them.

---

## The Mechanism

We can't generally inspect arbitrary local variables — the compiler doesn't tell us their offsets at runtime. But for *specific* functions we control, we can register their layout.

```c
struct local_info {
    const char *name;
    int offset;       // offset from rbp (negative for locals)
    int size;
};

// Per-thread or per-frame storage of registered locals
__thread struct local_info local_infos[16];
__thread int local_count;

#define REGISTER_LOCAL(name, var) do { \
    if (local_count < 16) { \
        local_infos[local_count].name = #name; \
        local_infos[local_count].offset = (char *)&var - (char *)__builtin_frame_address(0); \
        local_infos[local_count].size = sizeof(var); \
        local_count++; \
    } \
} while (0)
```

Each function that wants to register locals calls `REGISTER_LOCAL(name, var)` for each variable. The macro stores the variable's name, offset from `rbp`, and size in a thread-local array.

---

## A Usage Example

```c
__attribute__((noinline))
void example(int arg) {
    int x = arg * 2;
    double y = 3.14;
    char buf[16] = "hello";

    REGISTER_LOCAL(arg, arg);
    REGISTER_LOCAL(x, x);
    REGISTER_LOCAL(y, y);
    REGISTER_LOCAL(buf, buf);

    backtrace_with_locals(5);
}
```

At runtime, when `example` calls `backtrace_with_locals`, the visualizer can print each registered variable's value.

---

## Printing the Variables

```c
void print_locals(unsigned long *frame_rbp) {
    for (int i = 0; i < local_count; i++) {
        char *addr = (char *)frame_rbp + local_infos[i].offset;
        printf("  %s = ", local_infos[i].name);
        switch (local_infos[i].size) {
            case 4: printf("%d", *(int *)addr); break;
            case 8: printf("%g", *(double *)addr); break;
            case 1: printf("%c", *addr); break;
            default: printf("(bytes %d)", local_infos[i].size); break;
        }
        printf("\n");
    }
}
```

For each registered local, compute its address from `rbp + offset`, dereference, print. The size determines the type.

This is brittle — we hardcode types based on size. For real introspection, we'd need DWARF debug info. But for our purposes, it demonstrates the principle.

---

## Limitations

- Only works for the function that registered. Other frames are not annotated.
- Doesn't survive function returns (the local_count is per-thread, not per-frame).
- Requires manual `REGISTER_LOCAL` calls. Error-prone and tedious.
- Doesn't track when locals go out of scope.

For real applications, use DWARF and a library like libdwarf or libbacktrace.

For learning: this approach shows that the compiler has assigned each local a fixed offset from `rbp`, and we can use that offset to retrieve the value.

---

## A More Robust Mechanism (Per-Frame)

Use a stack of registered info, one per frame:

```c
struct frame_info {
    unsigned long rbp;
    int local_count;
    struct local_info locals[8];
};

__thread struct frame_info frame_stack[16];
__thread int frame_depth;

void frame_enter(void) {
    frame_stack[frame_depth].rbp = (unsigned long)__builtin_frame_address(0);
    frame_stack[frame_depth].local_count = 0;
    frame_depth++;
}

void frame_leave(void) {
    frame_depth--;
}

#define REGISTER_LOCAL2(name, var) do { \
    int d = frame_depth - 1; \
    int n = frame_stack[d].local_count; \
    if (n < 8) { \
        frame_stack[d].locals[n].name = #name; \
        frame_stack[d].locals[n].offset = (char *)&var - (char *)frame_stack[d].rbp; \
        frame_stack[d].locals[n].size = sizeof(var); \
        frame_stack[d].local_count++; \
    } \
} while (0)
```

Each function calls `frame_enter()` at entry, `frame_leave()` at exit. Locals are registered into the current frame's info.

The visualizer, when walking the stack chain, looks up each `rbp` in `frame_stack` and prints the matching locals.

This is more complex but per-frame. Adapt to your taste.

---

## What This Project Demonstrates

The key insight: **the compiler assigns each local variable a fixed offset from `rbp` at compile time.** That offset is implicit — the C language doesn't expose it. But for functions we control, we can compute the offset at runtime (using `&var - rbp`) and store it.

This is the foundation of how debuggers know "x is at `rbp - 4`." `gdb` extracts this from DWARF debug info, which the compiler emits when you use `-g`. Our manual mechanism reproduces the principle without DWARF.

For production debugging: use DWARF (via `libdw`, `libbacktrace`, or `gdb`).

---

## Exercises

**Exercise** — Implement `REGISTER_LOCAL` and `print_locals`. Test on a function with a few locals.

**Exercise** — Use `objdump -d` to see the assembly. Confirm that locals are at the offsets you computed.

**Exercise** — Implement the per-frame version. Verify it correctly distinguishes locals across different frames.

**Exercise** — Add support for printing strings (variables of type `char *`).

**Exercise** — Research how `gdb` extracts variable info from DWARF. (Hint: the `DW_AT_location` attribute.)

---

Next: `05-demonstrating-recursion.md` — calling the visualizer from inside a recursive function.
