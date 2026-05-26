# 6.04 — Why Field Order Matters

## The Problem This File Solves

Two structs with the same fields in different orders can have dramatically different sizes. This file shows the principle, gives the rule of thumb, and quantifies the savings for typical struct shapes.

---

## The Same Fields, Different Sizes

```c
struct Bad {
    char    a;
    int     b;
    char    c;
    double  d;
    char    e;
};
```

Walk through:

```
char a:    offset 0, size 1. offset = 1.
int b:     align 4. pad 3. offset 4. size 4. offset = 8.
char c:    offset 8. size 1. offset = 9.
double d:  align 8. pad 7. offset 16. size 8. offset = 24.
char e:    offset 24. size 1. offset = 25.
Trailing pad: align 8. pad 7. offset = 32.

sizeof = 32.
```

Same fields, reordered:

```c
struct Good {
    double  d;
    int     b;
    char    a;
    char    c;
    char    e;
};
```

Walk through:

```
double d:  offset 0. size 8. offset = 8.
int b:     align 4. 8 % 4 == 0. offset 8. size 4. offset = 12.
char a:    offset 12. size 1. offset = 13.
char c:    offset 13. size 1. offset = 14.
char e:    offset 14. size 1. offset = 15.
Trailing pad: align 8. pad 1. offset = 16.

sizeof = 16.
```

**32 bytes vs 16 bytes.** Same fields, same data, half the size — entirely due to ordering.

---

## The Rule of Thumb

> **Order fields by alignment requirement, largest first.**

`double` (align 8), `long` (align 8 on 64-bit), pointers (align 8), `int` (align 4), `short` (align 2), `char` (align 1).

Place 8-byte-aligned fields first, then 4-byte, then 2-byte, then 1-byte. This avoids interior padding because every field naturally sits at an offset compatible with the next.

The reverse (smallest first) is usually the worst — every multi-byte field after a small one needs padding to align.

---

## Why the Rule Works

Walk through the layout algorithm with fields ordered by alignment:

- First field: at offset 0 (any alignment works).
- After a field of size `s` (and assumed-equal alignment), the offset is a multiple of `s`.
- If the next field has alignment `≤ s`, no padding is needed (a multiple of `s` is also a multiple of any divisor).
- If the next field has alignment `> s`, padding may be needed — but if you ordered largest first, this never happens.

The algorithm "fills in" the trailing offset naturally as you go from large to small. No interior padding, only (possibly) trailing padding.

---

## When the Rule Doesn't Apply

Two cases where you might not reorder:

### 1. ABI Constraints

If the struct represents a binary format (network packet, file header, hardware register), the field order is fixed by the format. Reordering would change the byte layout and break compatibility.

```c
// IPv4 header — order is FIXED by RFC 791
struct ip_header {
    uint8_t  version_ihl;
    uint8_t  tos;
    uint16_t total_length;
    uint16_t identification;
    uint16_t flags_fragment;
    uint8_t  ttl;
    uint8_t  protocol;
    uint16_t checksum;
    uint32_t src_ip;
    uint32_t dst_ip;
};
```

For binary formats, use `__attribute__((packed))` or serialize fields manually (next files).

### 2. Cache Behavior

Sometimes you want related fields together (in the same cache line) regardless of alignment. If two fields are accessed together hot-path-wise, putting them adjacent — even with padding — may be better for cache hit rates than the smaller layout.

This is a micro-optimization. Profile before applying.

---

## Quantifying the Savings

A struct of 10 fields with mixed types, ordered worst-case vs best-case, can typically save 30–50% of the size. For an array of 1,000,000 such structs (think: an event log, a database table), the savings translate directly:

- Bad order: 30 MB
- Good order: 15-20 MB

That's 10-15 MB of RAM (and disk, and cache, and memory bandwidth) saved by reordering five lines of code.

---

## A Real-World Example

The Linux kernel's `struct task_struct` is one of the most often-allocated structs in the system. Its field order has been refactored multiple times for size and cache-line efficiency. A typical instance occupies several KB; on a system with thousands of processes, every byte saved is multiplied.

Linus Torvalds has accepted patches that purely reorder fields to reduce `sizeof(struct task_struct)` by tens of bytes. Over the kernel's history, hundreds of MB of RAM have been saved this way across all running Linux systems.

---

## Auto-Reordering (And Why C Doesn't)

C does not reorder fields. The C standard explicitly requires fields to be in declaration order, so that:

- Binary formats with a specified layout match the struct.
- `offsetof` is predictable.
- `memcpy`, casts, and pointer arithmetic on struct contents work consistently.

Some languages (Rust, Go) do reorder fields by default for optimal packing. They sacrifice the "fields are in source order" guarantee in exchange for compactness. C kept the guarantee.

If you want auto-reordering in C, you have to do it yourself. The "Struct Layout Analyzer" project later in this series provides a tool for this.

---

## A Pattern: Group by Alignment, Document

```c
struct Connection {
    // 8-byte fields first
    int64_t   started_at;
    int64_t   bytes_transferred;
    void     *handler;
    void     *user_data;

    // 4-byte fields
    int32_t   id;
    int32_t   flags;
    uint32_t  state;

    // 2-byte fields (none here)

    // 1-byte fields
    uint8_t   type;
    uint8_t   priority;

    // Padding will be 2 bytes after type/priority, making struct multiple of 8.
};
```

Comments document the intent. The struct is compact and the layout is obvious.

---

## Anti-Pattern: Interleaved Tiny Fields

```c
struct Event {
    char    type;
    int     timestamp;       // 3 bytes of padding before this
    char    priority;
    int     duration;        // 3 more bytes of padding
    char    category;
    int     status;           // 3 more
};
```

Three `int`s and three `char`s. Each `char-then-int` pair forces 3 bytes of padding. Total: 9 bytes of padding for 15 bytes of data — a 60% size of padding.

Fix: group all chars together (and pad once after them):

```c
struct Event {
    int   timestamp;
    int   duration;
    int   status;
    char  type;
    char  priority;
    char  category;
    // 1 byte of trailing padding if struct alignment is 4
};
```

Total: 16 bytes (12 ints + 3 chars + 1 padding). Down from 24.

---

## Bit-Fields: An Alternative for Tightness

C supports **bit-fields** — fields that occupy a specified number of bits:

```c
struct Flags {
    unsigned int is_active : 1;
    unsigned int has_data  : 1;
    unsigned int priority  : 3;
    unsigned int reserved  : 27;
};
```

The compiler packs these into a single `int`. Useful when you genuinely need bit-level packing (hardware register layouts, compact flags), but:

- Bit-fields' layout (byte order, alignment) is implementation-defined.
- Taking the address of a bit-field is illegal.
- Many style guides discourage bit-fields because of portability issues.

For most code, regular fields with manual bitmask operations (Stage 1.09) are clearer than bit-fields.

---

## Exercises

**Exercise 6.4.1** — Reorder this struct's fields to minimize `sizeof`. Compute the before and after.

```c
struct Item {
    char    type;
    int     id;
    char    flag;
    double  value;
    short   index;
    char    state;
};
```

**Exercise 6.4.2** — Write the algorithm in pseudocode: given a list of (field name, size, alignment) tuples, return the order that minimizes total `sizeof`. (Hint: greedy by descending alignment is near-optimal, but not always optimal in pathological cases.)

**Exercise 6.4.3** — Construct a struct of 10 fields, ordered as worst as possible. Compute `sizeof`. Then reorder. Compute the savings as a percentage.

**Exercise 6.4.4** — Why does the C standard require fields to be in declaration order? Give three reasons.

**Exercise 6.4.5** — In what situation would you choose **not** to reorder fields even though it would shrink the struct? Give two concrete examples.

---

Next: `05-packed-structs-and-their-cost.md` — eliminating padding with `__attribute__((packed))` and the performance/UB cost.
