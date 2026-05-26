# Project: Hex Viewer

## 01 — Reading Bytes from a File

This file builds the input-handling layer: open the file, read bytes in 16-byte chunks, handle partial reads at EOF, and report errors. No output yet — just verify we're reading correctly.

---

## Opening a File in Binary Mode

```c
#include <stdio.h>

FILE *f = fopen("data.bin", "rb");
if (f == NULL) {
    perror("fopen");
    return 1;
}
```

The `"rb"` mode opens for reading in **binary mode**. On Linux, binary mode and text mode are the same. On Windows, text mode translates `\r\n` ↔ `\n` automatically, which would corrupt hex-dump output. Always use `"rb"` for byte-accurate I/O.

`fopen` returns a `FILE *` (a pointer to an opaque struct holding the file's state) or `NULL` on failure. Check for NULL. `perror` prints the system's error message ("No such file or directory", "Permission denied", etc.).

---

## Reading a Chunk

```c
unsigned char buffer[16];
size_t n = fread(buffer, 1, sizeof(buffer), f);
```

`fread(buf, size, count, f)` reads `count` items of `size` bytes each. Total bytes read = `size * count`, up to the file's actual data. Returns the number of *items* read (not bytes — but with `size = 1`, the two are the same).

Why `unsigned char` not `char`? Because we'll later compare byte values to ranges (`0x20` to `0x7E`). With signed `char`, byte values above 127 become negative, and the comparisons go wrong. Always use `unsigned char` for raw bytes.

After `fread`:

- If `n == 16`: we read a full row.
- If `0 < n < 16`: partial read; this is the last row of the file.
- If `n == 0`: EOF (or error).

To distinguish EOF from error:

```c
if (n == 0) {
    if (feof(f)) {
        // normal end of file
    } else if (ferror(f)) {
        // read error
        perror("fread");
    }
}
```

`feof(f)` returns true if EOF was reached. `ferror(f)` returns true if an I/O error occurred. Without these, a `fread` returning 0 is ambiguous.

---

## The Read Loop

```c
unsigned char buffer[16];
size_t n;
while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
    // process buffer[0..n-1]
}
if (ferror(f)) {
    perror("fread");
    return 1;
}
```

The loop reads chunks until `fread` returns 0 (EOF or error). Inside, `buffer[0..n-1]` are the actual bytes read. For full reads, `n == 16`; for the last (partial) read, `n` is the remaining bytes.

After the loop, check `ferror` to distinguish clean EOF from an I/O error.

---

## A Minimal "Verify Reading" Program

```c
#include <stdio.h>

int main(int argc, char **argv) {
    if (argc != 2) {
        fprintf(stderr, "usage: %s <file>\n", argv[0]);
        return 1;
    }

    FILE *f = fopen(argv[1], "rb");
    if (f == NULL) {
        perror("fopen");
        return 1;
    }

    unsigned char buffer[16];
    size_t total = 0;
    size_t n;
    while ((n = fread(buffer, 1, sizeof(buffer), f)) > 0) {
        total += n;
    }

    if (ferror(f)) {
        perror("fread");
        fclose(f);
        return 1;
    }

    printf("Read %zu bytes from %s\n", total, argv[1]);
    fclose(f);
    return 0;
}
```

Compile and test:

```bash
$ gcc -Wall -Wextra hexview.c -o hexview
$ echo "Hello, world!" > test.txt
$ ./hexview test.txt
Read 14 bytes from test.txt
```

`Hello, world!` (13 chars) plus the trailing newline = 14 bytes.

---

## Reading from stdin

```c
FILE *f = (argc > 1) ? fopen(argv[1], "rb") : stdin;
```

`stdin` is a `FILE *` provided by `<stdio.h>`. Reading from it gives the bytes piped or typed on standard input.

```bash
$ echo "Hello" | ./hexview
Read 6 bytes from stdin
```

For files: pass the filename. For pipes/redirects: use stdin (no filename argument).

Note: don't `fclose(stdin)` — it's owned by the runtime. Only `fclose` files you opened with `fopen`.

```c
FILE *f;
bool opened_file = false;
if (argc > 1) {
    f = fopen(argv[1], "rb");
    if (!f) { perror("fopen"); return 1; }
    opened_file = true;
} else {
    f = stdin;
}

// ... read loop ...

if (opened_file) fclose(f);
```

---

## Handling Partial Reads

`fread` may read fewer bytes than requested even before EOF. This happens for:

- Pipes/sockets where data arrives incrementally.
- Some error conditions.

The standard says: `fread` returns the number of items actually read. The caller must handle "less than requested."

Our loop already does — it processes `buffer[0..n-1]`. If we get only 5 bytes in a "full" read, `n == 5` and we process those 5 bytes. The next iteration reads what's available next.

For our hex viewer, we want to keep 16 bytes per "row" if possible. We could accumulate partial reads, but for files (the typical use case) `fread` typically returns 16 or fewer (only fewer at the last chunk). For simplicity, we'll treat each `fread` result as one logical row.

For a stricter approach: a `read_full(f, buf, n)` helper that loops until it gets `n` bytes or hits EOF:

```c
size_t read_full(FILE *f, unsigned char *buf, size_t n) {
    size_t total = 0;
    while (total < n) {
        size_t got = fread(buf + total, 1, n - total, f);
        if (got == 0) break;     // EOF or error
        total += got;
    }
    return total;
}
```

This always returns either `n` (success) or less (the last chunk). For files, the difference is rarely observable.

---

## A Note on Buffering

`stdio.h` adds a layer of buffering: `fread` reads from an internal buffer (typically 4-8 KB), refilling it from the OS as needed. So each `fread(buf, 1, 16, f)` doesn't issue a syscall — only the first one (and subsequent refills) do.

Performance: for our 16-byte-at-a-time hex viewer, the syscall cost is amortized. We don't need to manually buffer larger chunks; stdio does it.

For very high performance, you could read larger chunks (4 KB at a time) and slice them into 16-byte rows yourself. But for a hex viewer, the simpler approach is plenty fast.

---

## What's Next

We can now read bytes from a file. Next, we need to print them in hex format. File `02-printing-hex-values.md`.

---

## Exercises

**Exercise** — Compile the minimal program above. Test on a small file. Verify the byte count matches `wc -c < test.txt`.

**Exercise** — Test with a file that doesn't exist. Confirm the error message.

**Exercise** — Pipe input: `echo "abc" | ./hexview`. What's the byte count? (Hint: `echo` adds a newline.)

**Exercise** — Why `unsigned char` and not `char` for the buffer? Construct a test case where signed `char` would give wrong results.

**Exercise** — Use `strace ./hexview test.txt 2>&1 | grep read` to see the syscalls. Is each 16-byte `fread` one syscall or batched?

---

Next: `02-printing-hex-values.md` — formatting bytes as hex pairs.
