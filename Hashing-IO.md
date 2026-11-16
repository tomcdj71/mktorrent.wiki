# Hashing and I/O

## Default I/O policy

*   **Buffered reads** with `posix_fadvise(SEQUENTIAL)` (and `WILLNEED` for large files).
*   **mmap** for files at or above ~10 MiB.
*   **O\_DIRECT** only when `--direct-io` is passed (and the file is large enough). Warm page cache workloads are usually faster without O\_DIRECT.

## Threading

*   Default worker count is the number of online CPU cores, capped at **64**.
*   Override with `-t` / `--threads`.

## Asynchronous I/O (libaio)

Linux `libaio` support exists in the source as **commented / inactive** code. It is **not** enabled in current builds (no `libaio` dependency). Do not assume AIO is used at runtime.

## Progress output

Progress and status messages go to **stderr**. Use `-q` / `--quiet` or `--json` to suppress them. Stdout is reserved for the JSON summary when `--json` is set.
