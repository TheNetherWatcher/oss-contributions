# [ISSUE #10540]🧪Cover remote offset memory reads and topic snapshot isolation

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10556
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10540
- **Diff:** +59 -0 in 2 files
- **Languages:** Rust

## What

Adds tests for remote offset store memory reads and topic snapshot isolation.

## How

Extends tests in remote_broker_offset_store.rs for read_offset (ReadFromMemory absent vs zero, MemoryFirstThenStore) and clone_offset_table isolation.
