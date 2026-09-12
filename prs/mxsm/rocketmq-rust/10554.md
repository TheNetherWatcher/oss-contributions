# [ISSUE #10538]🧪Cover ClientError ownership conversion and typed source retention

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10554
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10538
- **Diff:** +69 -0 in 2 files
- **Languages:** Rust

## What

Adds direct tests for ClientError::into_error and shared-error conversion helpers that had none.

## How

New tests module in client_error.rs covers sole-owner vs cloned-handle branches, source retention, Arc::ptr_eq round trips and source_ref for unrelated types. No production change.
