# [ISSUE #10535]🧪Cover optional reply metadata and reply body ownership

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10551
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10535
- **Diff:** +102 -0 in 2 files
- **Languages:** Rust

## What

Adds tests for optional reply metadata and reply body ownership in create_reply_message.

## How

Extends tests in message_util.rs: each optional property copied independently, unrelated properties not inherited, reply body copied independent of caller's buffer.
