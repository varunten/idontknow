# Project: Struct Layout Analyzer

## 01 — The Alignment Algorithm

Implement the layout calculation.

---

## The Algorithm (Recap)

```
offset = 0
struct_alignment = 1
for each field in declaration order:
    field_align = alignment of field's type
    struct_alignment = max(struct_alignment, field_align)

    # Align offset to field's alignment
    if offset % field_align != 0:
        padding = field_align - (offset % field_align)
        offset += padding

    field.offset = offset
    offset += sizeof(field)

# Trailing padding
if offset % struct_alignment != 0:
    offset += struct_alignment - (offset % struct_alignment)

struct_size = offset
```

---

## Helper: Round Up

```c
static size_t round_up(size_t value, size_t align) {
    return (value + align - 1) & ~(align - 1);
}
```

This computes `ceil(value / align) * align`, assuming `align` is a power of 2. For non-power-of-2 alignments, use:

```c
static size_t round_up_generic(size_t value, size_t align) {
    return ((value + align - 1) / align) * align;
}
```

Both work; the bitwise version is faster.

---

## The Layout Function

```c
void compute_layout(const struct field_spec *fields, size_t n,
                    struct layout *out) {
    size_t offset = 0;
    size_t max_align = 1;
    
    for (size_t i = 0; i < n; i++) {
        size_t align = fields[i].alignment;
        if (align > max_align) max_align = align;
        
        size_t aligned_offset = round_up(offset, align);
        out->fields[i].name = fields[i].name;
        out->fields[i].size = fields[i].size;
        out->fields[i].padding_before = aligned_offset - offset;
        out->fields[i].offset = aligned_offset;
        
        offset = aligned_offset + fields[i].size;
    }
    
    size_t total_size = round_up(offset, max_align);
    
    out->count = n;
    out->total_size = total_size;
    out->max_alignment = max_align;
    
    size_t total_padding = 0;
    for (size_t i = 0; i < n; i++) total_padding += out->fields[i].padding_before;
    total_padding += (total_size - offset);     // trailing
    out->total_padding = total_padding;
}
```

For each field: compute aligned offset, place field, advance. After all fields: round total to struct's alignment.

---

## Worked Example

```c
struct field_spec fields[] = {
    {"a", sizeof(char),   _Alignof(char)},
    {"b", sizeof(int),    _Alignof(int)},
    {"c", sizeof(char),   _Alignof(char)},
};
```

Apply the algorithm:

```
offset = 0, max_align = 1

Field 0 (a, char):
  align = 1
  aligned_offset = round_up(0, 1) = 0
  padding_before = 0
  offset = 0; place; offset = 1

Field 1 (b, int):
  align = 4
  aligned_offset = round_up(1, 4) = 4
  padding_before = 3
  offset = 4; place; offset = 8

Field 2 (c, char):
  align = 1
  aligned_offset = round_up(8, 1) = 8
  padding_before = 0
  offset = 8; place; offset = 9

max_align = 4
total_size = round_up(9, 4) = 12

total_padding = 0 + 3 + 0 + (12 - 9) = 6
```

Total: 12 bytes. 3 bytes between `a` and `b`, 3 bytes after `c`.

This matches Stage 6.03's hand-calculation.

---

## Print Function

```c
void print_layout(const struct layout *l) {
    printf("Total size: %zu bytes, max alignment %zu\n",
           l->total_size, l->max_alignment);
    printf("Total padding: %zu bytes (%.1f%%)\n",
           l->total_padding,
           100.0 * l->total_padding / l->total_size);

    for (size_t i = 0; i < l->count; i++) {
        if (l->fields[i].padding_before > 0) {
            printf("  [padding %zu bytes]\n", l->fields[i].padding_before);
        }
        printf("  %s: offset %zu, size %zu\n",
               l->fields[i].name, l->fields[i].offset, l->fields[i].size);
    }

    size_t end = l->fields[l->count - 1].offset + l->fields[l->count - 1].size;
    if (end < l->total_size) {
        printf("  [trailing padding %zu bytes]\n", l->total_size - end);
    }
}
```

Output for the example:

```
Total size: 12 bytes, max alignment 4
Total padding: 6 bytes (50.0%)
  a: offset 0, size 1
  [padding 3 bytes]
  b: offset 4, size 4
  c: offset 8, size 1
  [trailing padding 3 bytes]
```

Half the bytes are padding. Bad layout, but reflects what the compiler would do.

---

## A Test

```c
int main(void) {
    struct field_spec fields[] = {
        {"a", sizeof(char),   _Alignof(char)},
        {"b", sizeof(int),    _Alignof(int)},
        {"c", sizeof(char),   _Alignof(char)},
    };
    struct layout l;
    compute_layout(fields, 3, &l);
    print_layout(&l);
    return 0;
}
```

Expected:

```
Total size: 12 bytes, max alignment 4
Total padding: 6 bytes (50.0%)
  a: offset 0, size 1
  [padding 3 bytes]
  b: offset 4, size 4
  c: offset 8, size 1
  [trailing padding 3 bytes]
```

---

## Exercises

**Exercise** — Implement `compute_layout` and `print_layout`. Test on `{char, int, char}`.

**Exercise** — Define a struct with `char`, `double`, `int`, `char` fields. Compute the layout by hand. Verify with the analyzer.

**Exercise** — Test on a struct of 6 fields with mixed types. Inspect the output.

**Exercise** — Compute layouts for a struct with two consecutive `char` fields. Does the compiler pad between them? Why or why not?

**Exercise** — What's the layout of a struct with one field of each type: `char`, `short`, `int`, `long`, `double`? Predict and verify.

---

Next: `02-predicting-vs-measuring.md` — compare predicted to actual layout.
