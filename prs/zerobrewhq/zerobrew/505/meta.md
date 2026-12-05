# fix(zb_io, zb_cli): keep migrating when a Homebrew formula was removed upstream

- **Repo:** zerobrewhq/zerobrew (8271★)
- **PR:** https://github.com/zerobrewhq/zerobrew/pull/505
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-12-01
- **Issue:** zerobrewhq/zerobrew#502
- **Diff:** +123 -21 in 3 files
- **Languages:** Rust,Markdown

## What

zb migrate passed every Homebrew leaf to one brew info --json=v1 call, and a single removed formula made brew fail the whole call so migrate exited before doing anything.

## How

When the batch call fails, each leaf is looked up on its own. Leaves brew cannot resolve are skipped and listed as a note before the confirmation prompt and again in the final summary; the rest migrate as usual. CHANGELOG entry added.

## Impact

Unit test with a fake brew script that rejects python@3.8: a batch of git, python@3.8 and jq resolves git and jq and reports python@3.8 as skipped. cargo fmt, clippy -D warnings and cargo test --workspace pass.
