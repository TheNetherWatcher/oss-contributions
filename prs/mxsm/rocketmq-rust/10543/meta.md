# [ISSUE #10534]🧪Cover malformed and failed client offset responses

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10543
- **Type:** test
- **Status:** closed-unmerged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10534
- **Diff:** +68 -0 in 2 files
- **Languages:** Rust

## What

Adds unit tests for client offset response decoding of invalid UTF-8, failed responses and malformed reset-offset JSON. Closed unmerged.

## How

Extends rocketmq-client mq_client_api_impl unit tests for consumer_offset_json_from_response and reset_offset_table_from_response; CHANGELOG entry.
