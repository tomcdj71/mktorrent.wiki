# Security notes

## Threat model

mktorrent is a **local CLI**: it reads paths you pass (or list via `--from-file` / `--stdin`) and writes a `.torrent` metainfo file. It is not a network service. Risks are hostile directory trees, hostile CLI input, operator mistakes, and resource exhaustion.

## Recommendations

*   For trees you do not fully trust, use **`--no-follow-symlinks`** so nested symlinks are skipped (default walk still follows symlinks for BitTorrent compatibility). With a resolved scan root, paths that `realpath` outside that root are skipped.
*   Cap large trees with **`--max-files`** (default 1 000 000) and optionally **`--max-bytes`**.
*   Prefer **`--io-uring`** only on Linux builds with liburing when you need cold-read throughput. Interrupt / error paths drain the ring and reclaim piece buffers before teardown.
*   **`-t` / `--threads`** must be an integer in **\[1, 64]**; invalid values exit with usage status.
*   **`-f`** overwrites with truncation (`O_TRUNC`) so a shorter torrent cannot leave a stale file tail.
*   Piece count is checked against `UINT_MAX` and `SIZE_MAX / 20` before allocating the hash string.
*   Announce/web-seed URLs are capped at **8192** bytes; comments at **65536** bytes, without control characters.
*   Overlong lines in `--from-file` / newline path lists are rejected (no silent truncation).

## I/O limits

*   Files larger than **4 GiB** are not `mmap`’d; the buffered/`--io-uring` read path is used instead.
*   Files larger than `off_t` can address are refused before open.

## Signal handling

`SIGINT` / `SIGTERM` only set an async-signal-safe flag; cleanup runs on the main path after hashing observes it.

## Related

See [Hashing-IO](Hashing-IO) for I/O modes and [Testing](Testing) for the test suite.
