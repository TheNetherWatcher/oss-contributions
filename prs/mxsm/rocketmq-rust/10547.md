# [ISSUE #10530]🧪Cover offset snapshot round trips and malformed queue keys

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10547
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10530
- **Diff:** +97 -0 in 2 files
- **Languages:** Rust

## What

Adds test coverage for offset snapshot round trips and malformed queue keys.

## How

Inline tests in offset_serialize_wrapper.rs round-tripping OffsetSerializeWrapper<->OffsetSerialize via JSON, covering offsets > i32::MAX, invalid keys discarded, empty table.
