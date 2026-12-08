# Concurrent fetch-on-miss cache

A C11/pthreads cache service that fills missing keys from a simulated backing store. It allows cache hits to proceed while a miss fetches, coalesces overlapping misses for the same key, and limits concurrent backing-store calls.

## What was implemented

The course starter supplied `pool.c`, `index.c`, `backing.c`, `trace.c`, `main.c`, `cachelab.h`, tests, and eviction helpers in `cache.c`. The implementation in `cache.c` defines synchronization state, per-key in-flight records, the fetch admission limit, GET/PUT handling, shutdown wakeups, and resource cleanup.

The `cache.c` source explicitly notes AI assistance.

## Build and run

Requires a POSIX environment with GCC, pthreads, Python 3, and Make.

```sh
make
./cachelab 1024 test_tr/stampede.trace 4 -f 2 -a first -e clock --barrier-start --jitter
make test
make test-stress
```

If Valgrind is installed, the Makefile also provides `make test-helgrind` and `make test-valgrind`.

## Design notes

- One mutex guards the cache index, pool, policy list, counters, and in-flight table.
- The fetch owner records an in-flight key before unlocking for slow `backing_fetch()` I/O. Later requests for that key wait on its condition variable.
- A condition variable guards the `max_fetches` limit. Waiting on it releases the mutex, so active fetchers can finish and free slots.
- Completed in-flight records use reference counts so waiters can safely inspect their result after the owner unlinks the record.
- Shutdown broadcasts to both fetch-slot waiters and per-key waiters.

## Verification status

The supplied test oracle checks concurrency and lifecycle invariants. The current `cache.c` was inspected against those paths, but a successful local run has not yet been recorded for this portfolio.
