# Project: Struct Layout Analyzer

## 05 — Integration with Real Structs

Apply the analyzer to five real-world struct definitions. Compare actual vs optimal sizes.

---

## Test Struct 1: A Network Packet Header

```c
struct PacketHeader {
    uint8_t  type;
    uint16_t length;
    uint32_t timestamp;
    uint64_t session_id;
};
```

Analyzer input:
```c
struct field_spec specs[] = {
    {"type",       1, 1},
    {"length",     2, 2},
    {"timestamp",  4, 4},
    {"session_id", 8, 8},
};
```

Predicted layout:
```
type:     offset 0, size 1
[padding 1]
length:   offset 2, size 2
[padding 0]
timestamp: offset 4, size 4
session_id: offset 8, size 8
Total: 16 bytes.
```

Fields are in ascending alignment order. Padding only between `type` (align 1) and `length` (align 2). Total: 16 bytes; padding: 1 byte.

This is already near-optimal for an "ascending alignment" struct, ironically. The optimizer (greedy descending) gives the same 16.

For network protocols, this order is fixed by the spec, so reordering isn't an option.

---

## Test Struct 2: A File Descriptor Entry

```c
struct FdEntry {
    int       fd;
    char      type;
    uint64_t  offset;
    char      flags;
    void     *handler;
};
```

Specs:
```c
struct field_spec specs[] = {
    {"fd",      4, 4},
    {"type",    1, 1},
    {"offset",  8, 8},
    {"flags",   1, 1},
    {"handler", 8, 8},
};
```

Predicted:
```
fd:       0, 4
type:     4, 1
[padding 3]
offset:   8, 8
flags:    16, 1
[padding 7]
handler:  24, 8
Total: 32 bytes. Padding: 10 bytes.
```

Suboptimal. Reorder by alignment (8s first, then 4s, then 1s):

```c
struct field_spec optimized[] = {
    {"offset",  8, 8},
    {"handler", 8, 8},
    {"fd",      4, 4},
    {"type",    1, 1},
    {"flags",   1, 1},
};
```

Predicted optimized:
```
offset:   0, 8
handler:  8, 8
fd:       16, 4
type:     20, 1
flags:    21, 1
[padding 2]
Total: 24 bytes. Padding: 2 bytes.
```

24 bytes vs 32. Saves 8 bytes per entry.

For a process with 10,000 open files, that's 80 KB saved.

---

## Test Struct 3: A Linked List Node

```c
struct ListNode {
    int   value;
    bool  visited;
    struct ListNode *next;
    struct ListNode *prev;
};
```

Specs:
```c
struct field_spec specs[] = {
    {"value",   4, 4},
    {"visited", 1, 1},
    {"next",    8, 8},
    {"prev",    8, 8},
};
```

Predicted:
```
value:    0, 4
visited:  4, 1
[padding 3]
next:     8, 8
prev:     16, 8
Total: 24 bytes. Padding: 3 bytes.
```

Optimized (pointers first):
```c
struct field_spec optimized[] = {
    {"next",    8, 8},
    {"prev",    8, 8},
    {"value",   4, 4},
    {"visited", 1, 1},
};
```

Predicted:
```
next:     0, 8
prev:     8, 8
value:    16, 4
visited:  20, 1
[padding 3]
Total: 24 bytes. Padding: 3 bytes.
```

Same size (24 bytes). The trailing padding is the same.

Sometimes reordering doesn't help. The 4-byte `value` ends at offset 20; with `bool` at 21, we need 3 more bytes of padding to reach 24 (the struct's alignment). Reordering doesn't shorten this.

---

## Test Struct 4: RGBA Color

```c
struct Color {
    uint8_t r, g, b, a;
};
```

Predicted: 4 bytes. No padding. Perfect.

Optimizer: same. Already optimal.

For small same-size structs, both the natural and the optimized layouts are minimal.

---

## Test Struct 5: A Complex Mixed Struct (Linux task_struct-Like)

```c
struct Task {
    pid_t        pid;             // int = 4 bytes, align 4
    long         state;            // 8 bytes, align 8 (on Linux 64-bit)
    char         comm[16];          // 16 bytes, align 1
    void        *parent;            // 8 bytes, align 8
    int          exit_code;          // 4 bytes, align 4
    char         priority;            // 1 byte, align 1
    void        *files;             // 8 bytes
    int          flags;             // 4 bytes
    char         name[8];             // 8 bytes, align 1
};
```

Specs:
```c
struct field_spec specs[] = {
    {"pid",        4, 4},
    {"state",      8, 8},
    {"comm",       16, 1},
    {"parent",     8, 8},
    {"exit_code",  4, 4},
    {"priority",   1, 1},
    {"files",      8, 8},
    {"flags",      4, 4},
    {"name",       8, 1},
};
```

Predicted (original):
```
pid:       0, 4
[pad 4]
state:     8, 8
comm:      16, 16
parent:    32, 8
exit_code: 40, 4
priority:  44, 1
[pad 3]
files:     48, 8
flags:     56, 4
name:      60, 8
[pad 4]
Total: 72 bytes. Padding: 11.
```

Wait, I need to recompute. Let me carefully:

```
offset 0: pid (4) → offset 4
align to 8: pad 4 → offset 8
state (8) → offset 16
comm (16, align 1) → offset 32
parent (8, align 8): 32 is multiple of 8 → offset 40
exit_code (4): 40 mod 4 = 0 → offset 44
priority (1): offset 44 → offset 45
files (8, align 8): need offset div by 8; 45 → pad 3 → offset 48
files (8) → offset 56
flags (4): 56 mod 4 = 0 → offset 60
name (8, align 1): 60 → offset 68
Trailing: max align 8; 68 → pad 4 → offset 72
Total: 72 bytes. Padding 4 + 3 + 4 = 11.
```

Optimized: sort by alignment descending. Pointers (state, parent, files: alignment 8), then ints (pid, exit_code, flags: alignment 4), then char arrays (comm, name, priority: alignment 1).

```
state, parent, files (8 each): offsets 0, 8, 16. Total 24.
pid, exit_code, flags (4 each): offsets 24, 28, 32. Total 36.
comm (16), name (8), priority (1): offsets 36, 52, 60. Total 61.
Trailing: align 8; 61 → 64.
Total: 64 bytes. No padding (well, 3 bytes trailing).
```

Original 72 → Optimized 64. Saves 8 bytes (11%).

This is the kind of analysis Linux kernel developers do on `task_struct`.

---

## Aggregating

A summary table:

| Struct          | Original | Optimal | Savings |
|-----------------|----------|---------|---------|
| PacketHeader    | 16       | 16      | 0%      |
| FdEntry         | 32       | 24      | 25%     |
| ListNode        | 24       | 24      | 0%      |
| Color           | 4        | 4       | 0%      |
| Task            | 72       | 64      | 11%     |

Average savings: ~7%. Not dramatic, but accumulates over many instances.

---

## What You Learned

After this project:

- The alignment algorithm in code, not just description.
- A working analyzer that predicts and optimizes layouts.
- A visualizer that makes padding obvious.
- Comparing real-world struct layouts to optimized versions.
- The kind of bookkeeping the Linux kernel does to keep `task_struct` compact.

---

## Verification Checklist

- [ ] `compute_layout` matches `offsetof` for at least 5 test structs.
- [ ] `optimize_layout` produces smaller-or-equal sizes.
- [ ] Visualization clearly shows padding bytes.
- [ ] Greedy-by-alignment gives optimal for ordinary structs.
- [ ] Tested on at least one real-world struct.

---

## Exercises

**Exercise** — Run the analyzer on `struct stat` from `<sys/stat.h>`. Predict its layout. Compare to actual.

**Exercise** — Pick a struct from a project you're working on. Optimize it. Measure the savings if you have many instances.

**Exercise** — Extend the analyzer to handle `__attribute__((packed))` — set every field's alignment to 1 and don't add trailing padding.

**Exercise** — Build a static analysis tool: scan a C source file for struct definitions, run the analyzer, report savings opportunities.

**Exercise** — Why is reordering disallowed by C? Speculate on what would break in major code if compilers started auto-reordering.

---

End of project. Next: Pointer-Based Dynamic Array.
