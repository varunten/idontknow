# Project: Struct Layout Analyzer

## 04 — Visualizing Padding Bytes

Show the layout as a byte-by-byte diagram with explicit `[pad]` markers.

---

## The Visualization

Output for `{char a, int b, char c}`:

```
Layout (size 12):
Offset:  0    1    2    3    4    5    6    7    8    9   10   11
Bytes:  [a ][pad][pad][pad][b ][b ][b ][b ][c ][pad][pad][pad]
```

Each byte is labeled with its field (or `pad`). The grid makes alignment and waste obvious.

---

## Implementing It

```c
void visualize_bytes(const struct layout *l) {
    printf("Layout (size %zu):\n", l->total_size);
    
    // Print offsets header
    printf("Offset: ");
    for (size_t i = 0; i < l->total_size; i++) {
        printf("%4zu ", i);
    }
    printf("\n");
    
    // Print bytes
    printf("Bytes:  ");
    size_t byte_pos = 0;
    for (size_t i = 0; i < l->count; i++) {
        // Padding before this field
        for (size_t p = 0; p < l->fields[i].padding_before; p++) {
            printf("[pad]");
            byte_pos++;
        }
        // The field's bytes
        for (size_t b = 0; b < l->fields[i].size; b++) {
            printf("[%s]", l->fields[i].name);     // truncate to 3 chars in practice
            byte_pos++;
        }
    }
    // Trailing padding
    while (byte_pos < l->total_size) {
        printf("[pad]");
        byte_pos++;
    }
    printf("\n");
}
```

Each byte gets a labeled cell. Field bytes are labeled with the field name (truncated if needed). Padding is `[pad]`.

---

## Output Example

For `{a:char, b:int, c:char}`:

```
Layout (size 12):
Offset:   0    1    2    3    4    5    6    7    8    9   10   11
Bytes:  [a ][pad][pad][pad][b ][b ][b ][b ][c ][pad][pad][pad]
```

(Spacing approximated.)

Visually obvious: 3 bytes of padding between `a` and `b`, 3 bytes trailing. The actual data bytes are 6 of 12.

For the optimized layout `{b:int, a:char, c:char}`:

```
Offset:   0    1    2    3    4    5    6    7
Bytes:  [b ][b ][b ][b ][a ][c ][pad][pad]
```

Size 8, only 2 bytes of trailing padding. Cleaner.

---

## A More Compact ASCII Visualization

For dense output, use single characters:

```c
void visualize_compact(const struct layout *l) {
    char chart[256] = {0};
    size_t pos = 0;
    
    for (size_t i = 0; i < l->count; i++) {
        for (size_t p = 0; p < l->fields[i].padding_before; p++) {
            chart[pos++] = '.';      // padding
        }
        char tag = l->fields[i].name[0];     // first char of name
        for (size_t b = 0; b < l->fields[i].size; b++) {
            chart[pos++] = tag;
        }
    }
    while (pos < l->total_size) {
        chart[pos++] = '.';      // trailing
    }
    chart[pos] = 0;
    
    printf("|%s| (size %zu)\n", chart, l->total_size);
}
```

Output:

```
|a...bbbbc...| (size 12)
```

Compact. Each character is one byte. Field names use their first character; padding is `.`.

For the optimized version:

```
|bbbbac..| (size 8)
```

---

## Comparing Side-By-Side

```c
printf("Original:  ");
visualize_compact(&original);
printf("Optimized: ");
visualize_compact(&optimized);
```

Output:

```
Original:  |a...bbbbc...| (size 12)
Optimized: |bbbbac..| (size 8)
```

Visually obvious which is better.

---

## A 2D View for Larger Structs

For structs with many fields, the linear view gets long. Wrap into rows of 16 bytes:

```c
void visualize_2d(const struct layout *l) {
    char chart[256];
    size_t pos = 0;
    
    for (size_t i = 0; i < l->count; i++) {
        for (size_t p = 0; p < l->fields[i].padding_before; p++) {
            chart[pos++] = '.';
        }
        char tag = l->fields[i].name[0];
        for (size_t b = 0; b < l->fields[i].size; b++) {
            chart[pos++] = tag;
        }
    }
    while (pos < l->total_size) {
        chart[pos++] = '.';
    }

    // Print 16 bytes per row
    for (size_t i = 0; i < l->total_size; i += 16) {
        printf("Offset %4zu: ", i);
        for (size_t j = 0; j < 16 && i + j < l->total_size; j++) {
            printf("%c", chart[i + j]);
        }
        printf("\n");
    }
}
```

For a 48-byte struct:

```
Offset    0: a...bbbbcccc....
Offset   16: dddddddd.eeee...
Offset   32: ffffgggg........
```

3 rows. Easy to scan for padding density.

---

## Integration

Now the analyzer prints:

```
Layout for struct Foo:
  Total size: 12 bytes (50.0% padding)
  Visualization: |a...bbbbc...|

  Detailed:
    a: offset 0, size 1
    [padding 3 bytes]
    b: offset 4, size 4
    c: offset 8, size 1
    [trailing padding 3 bytes]

Optimized:
  Total size: 8 bytes (12.5% padding)
  Visualization: |bbbbac..|

Savings: 4 bytes (33.3%)
```

Comprehensive report.

---

## Exercises

**Exercise** — Implement `visualize_bytes`. Test on `{char, int, char}`.

**Exercise** — Implement `visualize_compact`. Compare clarity.

**Exercise** — Run the visualizer on a struct of 8+ fields with mixed types. Inspect the result.

**Exercise** — Add color: print padding bytes in red (using ANSI escape codes) for visual contrast.

**Exercise** — Output as HTML: each byte as a colored `<span>`. Useful for documentation.

---

Next: `05-integration-with-real-structs.md` — applying the analyzer to a set of real-world structs.
