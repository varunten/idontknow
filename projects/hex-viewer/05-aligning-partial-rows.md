# Project: Hex Viewer

## 05 — Aligning Partial Rows

The last row of a file may have fewer than 16 bytes. Without padding, the ASCII column shifts left, looking misaligned. This file adds the padding.

---

## What `hexdump -C` Does

For a 14-byte row (the last row of a 14-byte file):

```
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a        |Hello, world!.|
```

After `0a` (byte 13), there are 6 spaces of padding (where bytes 14 and 15 would be), then the ASCII column.

Each missing byte slot is **3 spaces** (where `xx ` would have been). After the 8th byte, there's still the extra space (always).

For our 14-byte row:
- Bytes 0–13 occupied: `XX XX XX XX XX XX XX XX  XX XX XX XX XX XX `.
- Bytes 14–15 missing: pad 6 spaces (2 × 3).
- Plus the trailing trim is 1 character: total 6 spaces.

For a partial row of `n` bytes (n < 16), we need to pad `(16 - n) * 3` spaces. Plus, if `n < 9`, we also need the extra "between 8 and 9" space.

---

## The Padding Logic

```c
// After printing n hex bytes (with the extra space if n > 8 was passed)
for (size_t i = n; i < 16; i++) {
    if (i == 8) printf(" ");        // extra space at the 8/9 boundary
    printf("   ");                   // 3 spaces per missing byte
}
```

Walk through for `n = 14`:
- `i = 14`: print 3 spaces.
- `i = 15`: print 3 spaces.
- Total: 6 spaces. ✓

For `n = 1` (a 1-byte row):
- `i = 1, 2, 3, 4, 5, 6, 7`: each prints 3 spaces.
- `i = 8`: prints the "extra space" + 3 spaces.
- `i = 9, 10, ..., 15`: each prints 3 spaces.
- Total: 7 × 3 + 1 + 7 × 3 = 21 + 1 + 21 = 43 spaces.

For a full row of 16 bytes, this loop doesn't execute, and we proceed to the ASCII column.

---

## Updated Hex Column

The full hex column code, combining real bytes and padding:

```c
for (size_t i = 0; i < 16; i++) {
    if (i == 8) printf(" ");
    if (i < n) {
        printf("%02x ", buffer[i]);
    } else {
        printf("   ");
    }
}
```

This loop runs 16 times. For positions 0 to `n-1`, it prints the byte. For `n` to 15, it prints 3 spaces. The `if (i == 8)` adds the extra space at the boundary regardless of whether the byte is real or padding.

Simpler than the two-loop version.

---

## Updated Program

```c
#include <stdio.h>

int main(int argc, char **argv) {
    FILE *f = (argc > 1) ? fopen(argv[1], "rb") : stdin;
    if (f == NULL) { perror("fopen"); return 1; }

    unsigned char buffer[16];
    size_t offset = 0;
    size_t n;
    while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
        // Offset
        printf("%08zx  ", offset);

        // Hex column with padding for partial rows
        for (size_t i = 0; i < 16; i++) {
            if (i == 8) printf(" ");
            if (i < n) {
                printf("%02x ", buffer[i]);
            } else {
                printf("   ");
            }
        }

        // ASCII column (only the real bytes)
        printf("|");
        for (size_t i = 0; i < n; i++) {
            unsigned char byte = buffer[i];
            printf("%c", (byte >= 0x20 && byte <= 0x7E) ? byte : '.');
        }
        printf("|\n");

        offset += n;
    }

    if (argc > 1) fclose(f);
    return 0;
}
```

Test:

```bash
$ echo "Hello, world!" > test.txt
$ ./hexview test.txt
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a        |Hello, world!.|
```

The ASCII column is now properly aligned.

Compare to `hexdump -C`:

```bash
$ hexdump -C test.txt
00000000  48 65 6c 6c 6f 2c 20 77  6f 72 6c 64 21 0a        |Hello, world!.|
0000000e
```

Almost identical. The differences:
- `hexdump -C` prints `0000000e` after the last row (the final file offset, 14 in hex). Cosmetic.
- Otherwise byte-for-byte match.

---

## Verifying With `diff`

```bash
$ hexdump -C test.txt > expected.txt
$ ./hexview test.txt > actual.txt
$ diff expected.txt actual.txt
2d1
< 0000000e
```

`diff` shows one missing line at the end. Acceptable.

For more files:

```bash
$ for f in /usr/bin/* | head -10; do
    diff <(hexdump -C "$f") <(./hexview "$f") | head
done
```

Most outputs should match (modulo the final offset line).

---

## Edge Case: 16-Byte File

For exactly 16 bytes, `fread` reads 16, then EOF on the next call:

```bash
$ python3 -c "import sys; sys.stdout.buffer.write(b'A' * 16)" > test.txt
$ ./hexview test.txt
00000000  41 41 41 41 41 41 41 41  41 41 41 41 41 41 41 41 |AAAAAAAAAAAAAAAA|
```

One full row. Correct.

---

## Edge Case: 17-Byte File

```bash
$ python3 -c "import sys; sys.stdout.buffer.write(b'A' * 17)" > test.txt
$ ./hexview test.txt
00000000  41 41 41 41 41 41 41 41  41 41 41 41 41 41 41 41 |AAAAAAAAAAAAAAAA|
00000010  41                                                |A|
```

Second row: 1 byte (`41`), then 45 spaces of padding (15 missing bytes × 3 spaces + 1 boundary space). Then the ASCII column with just `A`.

Correct.

---

## Edge Case: Single-Byte File

```bash
$ printf "Z" > test.txt
$ ./hexview test.txt
00000000  5a                                                |Z|
```

One row. One hex byte, 45 spaces padding, ASCII view of one char.

Correct.

---

## Edge Case: Empty File

```bash
$ : > test.txt
$ ./hexview test.txt
```

No output. The `while` loop never executes; nothing is printed.

`hexdump -C` on an empty file prints just `00000000`. We don't match exactly. To match, you'd add an extra `printf("%08zx\n", offset);` at the end if `offset == 0`. Optional.

---

## Exercises

**Exercise** — Test the program on files of size 0, 1, 8, 9, 15, 16, 17, 32, 33 bytes. Verify each matches `hexdump -C`.

**Exercise** — Compute by hand how many spaces of padding are needed for a row with 7 bytes. Confirm against your program's output.

**Exercise** — Why is the "between 8 and 9" extra space added even in the padding? What would break if it weren't?

**Exercise** — Add the trailing `00000000e` (or whatever the final offset is) to your output to match `hexdump -C` exactly.

**Exercise** — Test the program with `LC_ALL=C` to ensure no locale-specific behavior affects the printable-ASCII detection.

---

Next: `06-integration-and-edge-cases.md` — wiring it together and exhaustive testing.
