# Hashing and I/O

## Default I/O policy

*   **Buffered reads** with `posix_fadvise(SEQUENTIAL)` (and `WILLNEED` for large files).
*   **mmap** for files at or above ~10 MiB and at most **4 GiB** (skipped when `--io-uring` is set; larger files use `read()`).
*   **O\_DIRECT** only when `--direct-io` is passed (and the file is large enough). Warm page cache workloads are usually faster without O\_DIRECT.
*   **io\_uring** only when `--io-uring` is passed (Linux build linked with liburing). Reads fill the existing piece-buffer queue so SHA-1 workers overlap with disk I/O. It is never the default; use it when cold-cache benches show a clear gain versus buffered I/O. Combinable with `--direct-io`.
    *   `--io-uring-depth=<n>` (1–256, default **32**) clamps the ring size (also limited by the piece-buffer pool).
    *   `--io-uring-sqpoll` enables `IORING_SETUP_SQPOLL`; setup failure is fatal (no silent fallback). Treat as experimental and enable only when your own benches show a benefit. Optional bench modes: set `BENCH_IOURING_KNOBS=1` so `bench_hash.sh` also records `iouring-d8`, `iouring-d32`, `iouring-d64`, and `iouring-sqpoll`.
    *   On a cold 200 MiB sample (`-t 1`), default depth behaved like depth 8; depth 64 was slightly slower; sqpoll was about the same as the default.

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
| `mode` | `buffered` (default), `direct` (`--direct-io`), `iouring`, or `iouring+direct` (plus optional depth/sqpoll); with `--sha1`, also `sha1-openssl` / `sha1-isal` |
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

## SHA-1 backends

Piece hashing in the pthread worker pool can use one of:

| Backend | When | Notes |
|---------|------|--------|
| **OpenSSL** | `--sha1=auto` (default) when OpenSSL is linked; or `--sha1=openssl` | `SHA1()` from libcrypto. |
| **ISA-L Crypto** (`libisal_crypto`) | Build linked with `USE_ISAL` and `--sha1=isal` | Multi-buffer `sha1_mb`: workers wait for a full wave (up to 16 pieces), then one `HASH_ENTIRE` submit/flush. Same digests as OpenSSL. Hash workers capped at **1–2**. |
| **Bundled** `sha1.c` | `MKTORRENT_OPENSSL=OFF` | Used when OpenSSL is not linked; `--sha1=openssl` selects this in that build. |

Info-dict hashing (tiny) stays on OpenSSL/bundled. Non-pthread builds do not use ISA-L.

Optional dependency: install **isa-l\_crypto** (not the storage-only `libisal`) and leave `MKTORRENT_ISAL` unset so CMake auto-enables it on Linux when `pkg-config` finds `libisal_crypto`. Force with `-DMKTORRENT_ISAL=ON` / `OFF`.

`-V` / `--version` and verbose mode print the active piece backend (`sha1=isal|openssl|bundled`). Verbose also notes when ISA-L caps `-t` to 1–2 workers.

### CPU-bound tmpfs protocol

To compare backends without disk noise:

```bash
# Build with ISA-L, then:
BENCH_SHA1_TMPFS=1 BENCH_TMPFS_MB=2048 PERFORMANCE_TESTS=1 \
  cmake --build build --target test
# or drive bench_hash.sh after sourcing the test framework
```

Recipe: random file on **tmpfs** (`/dev/shm` or a dedicated tmpfs mount; prefer **≥2 GiB** when RAM allows; warm page-cache on disk is a fallback), piece length **1 MiB** (`-l 20`), same binary with `--sha1=openssl -t 1` vs `--sha1=isal` (and openssl `-t $(nproc)`). Keep ISA-L as `--sha1=auto` only when median MiB/s gain is **≥15%** at `-t 1` or at the openssl full-thread setting.

On a warm **2 GiB** / 1 MiB-piece host sample after multi-buffer batching, ISA-L was still behind OpenSSL (~1060 vs ~1400 MiB/s at `-t 1`; openssl `-t $(nproc)` ~1890). A standalone batch-16 microbench on the same CPU was ~1290 vs ~1440 MiB/s OpenSSL — so **`auto` stays on OpenSSL**; use `--sha1=isal` to force the batched path when experimenting on other CPUs.

## SHA-1 throughput

On a warm **200 MiB** buffered run (no io\_uring), median scaling from `-t 1` to `-t $(nproc)` was about **1.4×**. OpenSSL builds already outpace the bundled `sha1.c` (about **2×** on the same host). Optional ISA-L multi-buffer is available via `--sha1=isal` but did not meet the ≥15 % keep rule on the measured hosts.

## Many small files

A tree of **5 000 × 4 KiB** files (~20 MiB total) is several times slower to hash than one 20 MiB file, mainly from open/metadata overhead. Prefetching the next file descriptor did not improve warm or cold wall time enough to justify complexity, so hashing stays sequential open/read across the file list.

## What was removed

Linux `libaio` and file-level prefetch worker code were removed and should not be restored. Prefer opt-in **`--io-uring`** for overlapping disk reads with SHA-1 workers when it helps on your hardware.

## Progress output

Progress and status messages go to **stderr**. Use `-q` / `--quiet` or `--json` to suppress them. Stdout is reserved for the JSON summary when `--json` is set.
