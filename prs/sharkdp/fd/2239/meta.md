# Add --ctime-within and --ctime-before options

- **Repo:** sharkdp/fd (45153★)
- **PR:** https://github.com/sharkdp/fd/pull/2239
- **Type:** feature
- **Status:** open
- **Opened:** 2026-11-22
- **Closed/merged:** -
- **Issue:** sharkdp/fd#1437
- **Diff:** +165 -2 in 9 files
- **Languages:** Rust

## What

Adds --ctime-within and --ctime-before, which work like --changed-within / --changed-before but filter on the file's status change time (ctime). ctime changes on move, rename or permission change and cannot be set back, so it catches files with faked or preserved mtimes.

## How

Unix only, since std has no stable ctime on Windows. Time parsing is shared with the --changed-* options through a small refactor commit, so the same durations and dates are accepted. The new options are hidden from short -h and shown in --help, the man page and zsh completion. CHANGELOG updated.

## Impact

Added test_ctime. cargo test, cargo fmt --check and cargo clippy -Dwarnings pass. The PR discloses AI assistance.
