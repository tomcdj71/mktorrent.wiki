# Hashing and I/O

## Default I/O policy

*   **Buffered reads** with `posix_fadvise(SEQUENTIAL)` (and `WILLNEED` for large files).
*   **mmap** for files at or above ~10 MiB and at most **4 GiB** (skipped when `--io-uring` is set; larger files use `read()`).
*   **O\_DIRECT** only when `--direct-io` is passed (and the file is large enough). Warm page cache workloads are usually faster without O\_DIRECT.
*   **io\_uring** only when `--io-uring` is passed (Linux build linked with liburing). Reads fill the existing piece-buffer queue so SHA-1 workers overlap with disk I/O. Never the default; keep only if cold benches show ≥15% gain vs buffered (see workspace `mktorrent-iouring-wave-plan.md`). Combinable with `--direct-io`.

## Threading

*   Default worker count is the number of online CPU cores, capped at **64**.
*   Override with `-t` / `--threads` (must be an integer in **\[1, 64]**).
*   On Linux, workers are pinned with `pthread_setaffinity_np` when possible (warning only on failure).

## Security

CLI threat model, symlink advice, and interrupt-safe io\_uring teardown: [Security](Security).

## Benchmarks

Opt-in suite (`PERFORMANCE_TESTS=1`) writes `tests/test_results/bench.jsonl` via `tests/bench_hash.sh`:

| Field | Meaning |
|-------|---------|
| `mode` | `buffered` (default), `direct` (`--direct-io`), `iouring`, or `iouring+direct` |
| `threads` | worker count |
| `fileMB` | fixture size |
| `cold` | `true` after cache drop, `false` warm, `null` if drop skipped |
| `seconds` / `MBps` | wall time and throughput |
| `ok` | create succeeded |

```bash
PERFORMANCE_TESTS=1 cmake --build build --target test
jq -s 'sort_by(.fileMB,.threads,.mode,.cold)' tests/test_results/bench.jsonl
```

Use `BENCH_DROP_CACHES=1` for cold runs (requires root or passwordless `sudo -n`). See [Testing](Testing).

## What was removed

Linux `libaio` and file-level prefetch worker code were removed. Do not resurrect them. Opt-in **io\_uring** lives behind `--io-uring` (vague 4); see `mktorrent-iouring-wave-plan.md` and the go/no-go evidence in `mktorrent-perf-wave-plan.md`.

## Progress output

Progress and status messages go to **stderr**. Use `-q` / `--quiet` or `--json` to suppress them. Stdout is reserved for the JSON summary when `--json` is set.
