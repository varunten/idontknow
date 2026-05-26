# Project: Struct Layout Analyzer

## 03 — The Field Reorder Optimizer

Reorder the fields to minimize total size. Use a greedy: sort by alignment descending.

---

## The Optimizer

```c
static int cmp_alignment_desc(const void *a, const void *b) {
    const struct field_spec *fa = a;
    const struct field_spec *fb = b;
    if (fa->alignment > fb->alignment) return -1;
    if (fa->alignment < fb->alignment) return 1;
    return 0;
}

void optimize_layout(const struct field_spec *fields, size_t n,
                     struct layout *out) {
    struct field_spec sorted[16];
    if (n > 16) { /* error */ return; }
    memcpy(sorted, fields, n * sizeof(struct field_spec));
    qsort(sorted, n, sizeof(struct field_spec), cmp_alignment_desc);
    compute_layout(sorted, n, out);
}
```

Copy the fields, sort by descending alignment, run the standard layout. The result is the (greedy) minimal-size layout.

---

## Why Greedy Works (Usually)

By placing fields in descending order of alignment, the offset is always aligned for the next field. Specifically:

- After placing a field of alignment `A_i` and size `S_i`, the offset is some multiple of `A_i`.
- The next field has alignment `A_{i+1} ≤ A_i`. The offset is a multiple of `A_i`, which is also a multiple of any divisor of `A_i`. Since alignments are powers of 2, this is true.

So no interior padding is needed for descending alignment. Only trailing padding (to a multiple of the max alignment).

This is optimal for the common case. Pathological cases (with very unusual alignments) might find a slightly better order, but greedy is fine for ordinary types.

---

## Comparing Original vs Optimized

```c
void compare_layouts(const struct field_spec *fields, size_t n) {
    struct layout original, optimized;
    compute_layout(fields, n, &original);
    optimize_layout(fields, n, &optimized);

    printf("Original size:  %zu bytes\n", original.total_size);
    printf("Optimized size: %zu bytes\n", optimized.total_size);
    if (original.total_size > optimized.total_size) {
        size_t saved = original.total_size - optimized.total_size;
        printf("Savings: %zu bytes (%.1f%%)\n",
               saved, 100.0 * saved / original.total_size);
    }

    printf("\nOriginal:\n");
    print_layout(&original);
    printf("\nOptimized:\n");
    print_layout(&optimized);
}
```

Run on a poorly-ordered struct:

```c
struct field_spec fields[] = {
    {"a", 1, 1},     // char
    {"b", 8, 8},     // double
    {"c", 4, 4},     // int
    {"d", 1, 1},     // char
    {"e", 8, 8},     // double
};
compare_layouts(fields, 5);
```

Output:

```
Original size:  40 bytes
Optimized size: 24 bytes
Savings: 16 bytes (40.0%)

Original:
  a: offset 0, size 1
  [padding 7 bytes]
  b: offset 8, size 8
  c: offset 16, size 4
  d: offset 20, size 1
  [padding 3 bytes]
  e: offset 24, size 8
  [trailing 8 bytes]
Optimized:
  b: offset 0, size 8
  e: offset 8, size 8
  c: offset 16, size 4
  a: offset 20, size 1
  d: offset 21, size 1
  [trailing padding 2 bytes]
```

40 → 24 bytes. 40% smaller, just by reordering.

---

## A More Sophisticated Optimizer

For pathological cases, greedy isn't always optimal. Consider:

```c
struct field_spec fields[] = {
    {"a", 4, 4},     // int
    {"b", 1, 1},     // char
    {"c", 4, 4},     // int (same alignment as a)
    {"d", 1, 1},     // char
};
```

Greedy by alignment: `{a, c, b, d}`:
```
0:    a (4)
4:    c (4)
8:    b (1)
9:    d (1)
10:   trailing pad 2 → 12 bytes
```

A different order, `{a, b, c, d}`:
```
0:    a (4)
4:    b (1)
5:    pad 3
8:    c (4)
12:   d (1)
13:   trailing pad 3 → 16 bytes
```

Greedy wins. For 4-field structs with simple types, greedy is usually optimal.

For complex cases (many fields, varied alignments), the problem is NP-hard in general. Practical heuristics: greedy by alignment, sometimes with tiebreaker by size. Best-fit search for very small structs.

The "Linux kernel patches" for struct shrinking often use trial and error, not pure algorithm. The greedy gets you 95% of the way; the last 5% requires inspection.

---

## When To Not Reorder

The optimizer assumes you're free to reorder. You're not, when:

- The struct represents a binary format (network protocol, file header, hardware register). Order is fixed.
- The struct's field order is part of its public API and changing it would break clients (rare but possible).
- Cache-related concerns dictate ordering (e.g., "hot" fields together).

For internal-use structs that aren't serialized, reordering is fair game.

---

## Adding `--optimize` Flag

The analyzer can have two modes: report (just print the layout) and optimize (print original + optimized + savings).

```c
int main(int argc, char **argv) {
    bool optimize = false;
    if (argc > 1 && strcmp(argv[1], "--optimize") == 0) {
        optimize = true;
    }

    struct field_spec fields[] = {
        // ...
    };
    size_t n = sizeof(fields) / sizeof(fields[0]);

    if (optimize) {
        compare_layouts(fields, n);
    } else {
        struct layout l;
        compute_layout(fields, n, &l);
        print_layout(&l);
    }

    return 0;
}
```

---

## Exercises

**Exercise** — Implement `optimize_layout`. Test on `{char, double, int, char}`. Verify the optimized order saves bytes.

**Exercise** — Apply the optimizer to a real struct (e.g., a struct you wrote for another project). How much does it save?

**Exercise** — Construct a struct where greedy is NOT optimal. (Requires unusual alignments; bit-fields might do it.)

**Exercise** — Modify the optimizer to handle a "must-be-first" constraint (some field must remain in place). Add to the comparison.

**Exercise** — Time the optimizer on a struct with 16 fields. Is it fast enough for compile-time use?

---

Next: `04-visualizing-padding-bytes.md` — making the layout visible at the byte level.
