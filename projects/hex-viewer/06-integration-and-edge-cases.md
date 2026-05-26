# Project: Hex Viewer

## 06 — Integration and Edge Cases

The full hex viewer is now ~30 lines of C. This file consolidates the code, adds command-line argument handling, tests against `hexdump -C` for many files, and discusses extension points.

---

## The Final Program

```c
#include <stdio.h>
#include <stdlib.h>

static int is_printable(unsigned char b) {
    return b >= 0x20 && b <= 0x7E;
}

static int dump(FILE *f) {
    unsigned char buffer[16];
    size_t offset = 0;
    size_t n;
    while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
        printf("%08zx  ", offset);

        for (size_t i = 0; i < 16; i++) {
            if (i == 8) printf(" ");
            if (i < n) {
                printf("%02x ", buffer[i]);
            } else {
                printf("   ");
            }
        }

        printf("|");
        for (size_t i = 0; i < n; i++) {
            unsigned char byte = buffer[i];
            printf("%c", is_printable(byte) ? byte : '.');
        }
        printf("|\n");

        offset += n;
    }

    if (ferror(f)) {
        perror("fread");
        return 1;
    }
    return 0;
}

int main(int argc, char **argv) {
    if (argc > 2) {
        fprintf(stderr, "usage: %s [file]\n", argv[0]);
        return 1;
    }

    FILE *f;
    if (argc == 2) {
        f = fopen(argv[1], "rb");
        if (f == NULL) {
            perror(argv[1]);
            return 1;
        }
    } else {
        f = stdin;
    }

    int rc = dump(f);

    if (argc == 2) fclose(f);
    return rc;
}
```

About 50 lines. Each piece does one thing.

---

## Testing Against `hexdump -C`

A shell script to test on multiple files:

```bash
#!/bin/bash
for f in test1.txt test2.bin /etc/hosts /usr/bin/ls; do
    if diff <(hexdump -C "$f") <(./hexview "$f") > /dev/null; then
        echo "PASS: $f"
    else
        echo "FAIL: $f"
        diff <(hexdump -C "$f") <(./hexview "$f") | head
    fi
done
```

(Note: `hexdump -C` and `./hexview` produce identical output for matching files except for the final offset line. Our test should account for that.)

For exact match, post-process either output to strip the final offset line from `hexdump -C`.

---

## Edge Cases to Verify

1. **Empty file**: no output (or `00000000` only).
2. **1 byte**: one row with 1 byte.
3. **Exactly 16 bytes**: one full row.
4. **17 bytes**: two rows; second has 1 byte.
5. **A file with bytes 0–255**: 16 rows, no printable characters in some, fully printable in others.
6. **A text file**: should show readable text in the ASCII column.
7. **A binary file**: lots of `.` in ASCII column, but the hex column is informative.
8. **A file 16 KB**: many rows; should run quickly.

For (5):

```bash
$ python3 -c "import sys; sys.stdout.buffer.write(bytes(range(256)))" > all_bytes.bin
$ ./hexview all_bytes.bin
00000000  00 01 02 03 04 05 06 07  08 09 0a 0b 0c 0d 0e 0f |................|
00000010  10 11 12 13 14 15 16 17  18 19 1a 1b 1c 1d 1e 1f |................|
00000020  20 21 22 23 24 25 26 27  28 29 2a 2b 2c 2d 2e 2f | !"#$%&'()*+,-./|
00000030  30 31 32 33 34 35 36 37  38 39 3a 3b 3c 3d 3e 3f |0123456789:;<=>?|
00000040  40 41 42 43 44 45 46 47  48 49 4a 4b 4c 4d 4e 4f |@ABCDEFGHIJKLMNO|
00000050  50 51 52 53 54 55 56 57  58 59 5a 5b 5c 5d 5e 5f |PQRSTUVWXYZ[\]^_|
00000060  60 61 62 63 64 65 66 67  68 69 6a 6b 6c 6d 6e 6f |`abcdefghijklmno|
00000070  70 71 72 73 74 75 76 77  78 79 7a 7b 7c 7d 7e 7f |pqrstuvwxyz{|}~.|
00000080  80 81 82 83 84 85 86 87  88 89 8a 8b 8c 8d 8e 8f |................|
00000090  90 91 92 93 94 95 96 97  98 99 9a 9b 9c 9d 9e 9f |................|
000000a0  a0 a1 a2 a3 a4 a5 a6 a7  a8 a9 aa ab ac ad ae af |................|
... (etc., all 256 bytes)
```

The pattern is informative: bytes 0x20 through 0x7E are printable; everything else (0x00–0x1F, 0x7F–0xFF) is `.`.

---

## Performance Verification

For a 100 MB file, the hex viewer should run in seconds:

```bash
$ python3 -c "import sys; sys.stdout.buffer.write(b'X' * 100_000_000)" > big.bin
$ time ./hexview big.bin > /dev/null
real    0m1.2s
```

`hexdump -C` for comparison:

```bash
$ time hexdump -C big.bin > /dev/null
real    0m0.8s
```

A bit slower than `hexdump -C` (which has been optimized for decades), but within an order of magnitude. Performance comes from:

- stdio's buffered I/O (no syscall per byte).
- One-time-per-row `printf` calls (relatively cheap).
- Linear traversal (excellent cache behavior).

Bottlenecks: `printf` is the slowest part. For maximum speed, manually format with `sprintf` or hand-roll the formatting code. But for a learning project, this is fast enough.

---

## Extensions

If you want to extend the project:

1. **`-n N` flag**: read only the first N bytes.
2. **`-s OFFSET` flag**: start at OFFSET in the file.
3. **`-u` flag**: uppercase hex (matches `hexdump -C`'s default for some columns).
4. **`-v` flag**: don't collapse repeated rows (some hex tools collapse `*` for identical consecutive rows).
5. **Comparison mode**: like `hexdump -C` but two files side-by-side.
6. **In-place editor**: read the file, allow the user to modify bytes, write back.

Each extension teaches more about file I/O and formatting. The base project covers the essentials.

---

## What You Learned

After this project:

- File I/O at the byte level: `fopen`, `fread`, `fclose`, error checking.
- The `%02x`, `%08zx`, `%c` format specifiers.
- The `unsigned char *` discipline for byte buffers.
- Partial reads and padding logic.
- Testing against an established tool (`hexdump -C`) as the oracle.

The full hex-dump format is now in your bag of tools. Any time you face raw bytes, you have a way to read them.

---

## Verification Checklist

- [ ] Compiles with `-Wall -Wextra -Werror`.
- [ ] Reads from a file argument.
- [ ] Reads from stdin when no argument.
- [ ] Handles empty file gracefully.
- [ ] Handles 1-byte file.
- [ ] Handles exactly-16-byte file.
- [ ] Handles 17-byte file (partial row).
- [ ] Output matches `hexdump -C` byte-for-byte for at least 5 test files (modulo trailing offset line).
- [ ] Performance is acceptable for 100 MB file (seconds, not minutes).
- [ ] No memory leaks (verify with `valgrind`).

If all checked, the project is complete.

---

## Exercises

**Exercise** — Add a `-n N` flag to limit the number of bytes printed.

**Exercise** — Add a comparison mode: `./hexview a.bin b.bin` shows both side-by-side with differences highlighted.

**Exercise** — Implement the "collapse repeated rows" feature (replace runs of identical rows with `*`).

**Exercise** — Profile the program with `perf` or `gprof`. Where does it spend its time? Can you speed it up?

**Exercise** — Write a Python or shell script that compares `./hexview` output to `hexdump -C` for every file in a directory. Report any mismatches.

---

End of project. Next project: Memory Inspector.
