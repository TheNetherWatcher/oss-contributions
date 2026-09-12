# [ISSUE #10534]🧪Cover malformed and failed client offset responses

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10544
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10534
- **Diff:** +68 -0 in 2 files
- **Languages:** Rust

## What

Adds missing test coverage for malformed or failed client offset responses.

## How

Extends mq_client_api_impl unit tests for consumer_offset_json_from_response and reset_offset_table_from_response: invalid UTF-8 bodies, non-success response codes, error source types.
