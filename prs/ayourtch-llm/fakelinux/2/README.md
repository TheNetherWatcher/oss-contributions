# Fix fork child SIGBUS from glibc return probe; fix stale epoll test layout
ayourtch-llm/fakelinux · https://github.com/ayourtch-llm/fakelinux/pull/2 · bug fix · closed, unmerged · opened 2026-10-09

## What we did
Two fixes. First, `fork_trampoline_entry` computed the `__libc_fork` return-probe address from offsets for one glibc build, then read and patched it unconditionally. For other guests, such as static musl, that address is arbitrary. In `test_fork` it was unmapped, so the child hit SIGBUS before running guest code. We now read the target with the fault-safe `trap::safe_read_u64` and arm the probe only if the word is `mov w0, w19` (`0x2a1303e0`). Second, `tests/test_epoll.c` declared a packed 12-byte `epoll_event`, which is the x86_64 layout. We dropped `packed` and added a size assertion, since aarch64 uses 16 bytes with data at offset 8, which `src/epoll.rs` already implements. `tests/run_tests.sh` went from 26/28 to 28/28.

## How we caught it
Self-filed issue #1 has the repro. `bash tests/run_tests.sh` showed `test_fork` and `test_epoll` failing. The SIGBUS had a deterministic fault address, and the faulting pc was host code in the probe setup rather than guest code.

## Why this fix
The root cause is trusting hardcoded offsets. Validating the instruction fixes it for any guest. It also prevents silently planting a `UDF` in unrelated code if the address happened to be mapped. The probe and its repair logic are untouched. For glibc, we checked on an Ubuntu 24.04 rootfs that a bash loop still runs and that the `FORK_RETURN_PROBE` trace line still fires. The fixed `test_epoll` passes on native arm64 Linux (Docker, Alpine) and under fakelinux. One unrelated failure, `loader::tests::fixup_rejects_out_of_range`, also fails on unmodified `main` and was left alone.

## Outcome
Closed without merging. We closed it ourselves because it had gone stale, and no maintainer response is recorded.
