# Project: Struct Layout Analyzer

## 00 — Design and Goals

This project builds a tool that, given a struct's field types (as metadata at runtime), computes the compiler's layout: each field's offset, the padding bytes, and the total size. It also computes the optimal field order for minimum size.

After this project, you should:

- Apply alignment and padding rules mechanically (Stages 6.02, 6.03).
- Predict struct layouts before writing the code.
- Understand the field-reorder optimization in concrete numbers.

---

## What the Analyzer Produces

For input "struct with fields {char, int, char, double, char}":

```
Original layout:
  Field 0 (char):    offset 0, size 1
                     padding: 3 bytes
  Field 1 (int):     offset 4, size 4
  Field 2 (char):    offset 8, size 1
                     padding: 7 bytes
  Field 3 (double):  offset 16, size 8
  Field 4 (char):    offset 24, size 1
                     padding: 7 bytes (trailing)
  Total: 32 bytes

Optimal layout (largest first):
  Field 3 (double):  offset 0, size 8
  Field 1 (int):     offset 8, size 4
  Field 0 (char):    offset 12, size 1
  Field 2 (char):    offset 13, size 1
  Field 4 (char):    offset 14, size 1
                     padding: 1 byte (trailing)
  Total: 16 bytes

Space saved: 16 bytes (50%)
```

Same fields, optimal order halves the size.

---

## How It Works

1. **Field metadata**: array of `(name, size, alignment)` tuples.
2. **Layout algorithm** (from Stage 6.03):
   ```
   offset = 0
   for each field:
       align offset to field's alignment
       place field at offset
       offset += field's size
   align total to max alignment
   ```
3. **Optimizer**: sort by alignment (descending), then apply the layout algorithm. Compare result to original.

---

## The Data Structures

```c
struct field_spec {
    const char *name;
    size_t      size;
    size_t      alignment;
};

struct field_layout {
    const char *name;
    size_t      offset;
    size_t      size;
    size_t      padding_before;
};

struct layout {
    struct field_layout fields[16];
    size_t              count;
    size_t              total_size;
    size_t              total_padding;
    size_t              max_alignment;
};
```

`field_spec` is input. `layout` is output, showing where each field landed.

---

## File Breakdown

- `01`: the alignment algorithm — implement and test.
- `02`: predicting vs measuring — generate actual `offsetof` values and compare to the algorithm.
- `03`: the field-reorder optimizer.
- `04`: visualizing padding bytes.
- `05`: integration with real structs.

By the end, you have a tool that can be applied to any struct definition: predict layout, optimize order, compare savings.

---

## Why This Matters

In real codebases:

- Long-running services with many struct instances can save MBs by ordering fields well.
- Embedded systems with limited RAM need every byte.
- Cache-line packing matters for high-performance code.

Modern compilers do not auto-reorder fields (the C standard forbids it). The discipline is the programmer's. A tool that flags suboptimal layouts is useful.

---

## What It Doesn't Do

For simplicity:

- No actual struct definition parsing (we accept field specs as data).
- No nested structs (each field is a primitive).
- No bit-fields (special rules; out of scope).
- No `__attribute__((packed))` handling.

These are extensions. The base project covers the essential algorithm.

---

## Exercises

**Exercise** — Manually compute the layout for `{char, int, double}`. Predict the total size. Verify with `sizeof`.

**Exercise** — For `{char, char, char, char, int}`, compute the optimal order. Does reordering help?

**Exercise** — Construct a struct where reordering yields the maximum possible space savings. What's the upper bound (50% in many cases; can it go higher)?

---

Next: `01-the-alignment-algorithm.md` — implementing the layout calculation.
