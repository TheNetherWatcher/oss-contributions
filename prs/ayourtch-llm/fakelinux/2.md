# Fix fork child SIGBUS from glibc return probe; fix stale epoll test layout

- **Repo:** ayourtch-llm/fakelinux (29★)
- **PR:** https://github.com/ayourtch-llm/fakelinux/pull/2
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-31
- **Issue:** ayourtch-llm/fakelinux#1
- **Diff:** +27 -15 in 2 files
- **Languages:** Rust, C

## What

Forked child crashed with SIGBUS on non-matching guests (e.g. static musl) due to a hardcoded glibc probe address; epoll test used wrong struct layout.

## How

fork_trampoline_entry now reads the probe target with trap::safe_read_u64 and arms it only if the word is mov w0,w19; epoll test struct layout corrected.

## Impact

tests/run_tests.sh goes from 26/28 to 28/28 passing
