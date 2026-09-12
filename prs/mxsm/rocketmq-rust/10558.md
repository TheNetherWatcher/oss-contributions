# [ISSUE #10542]📝Make queue selector examples safe for empty queues and negative IDs

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10558
- **Type:** docs
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10542
- **Diff:** +53 -6 in 2 files
- **Languages:** Rust

## What

Rustdoc queue-selector examples divide by zero on empty queues and mishandle negative IDs.

## How

Fixes examples on MessageQueueSelector and MessageQueueSelectorFn to check for empty queue slice first and use a non-negative modulo for order IDs.
