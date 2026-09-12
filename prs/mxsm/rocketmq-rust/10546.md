# [ISSUE #10529]🧪Cover ControllableOffset freeze and overwrite semantics

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10546
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10529
- **Diff:** +57 -0 in 2 files
- **Languages:** Rust

## What

ControllableOffset's freeze contract had no dedicated tests.

## How

Adds inline tests for unfrozen increase-only vs unconditional updates, update_and_freeze locking against later updates, and new_frozen rejecting updates; plus CHANGELOG entry.
