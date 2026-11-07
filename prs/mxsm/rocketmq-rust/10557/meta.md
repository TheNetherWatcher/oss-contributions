# [ISSUE #10541]🧪Cover client log-filter TTL and operation ID boundaries

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10557
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10541
- **Diff:** +87 -0 in 2 files
- **Languages:** Rust

## What

Client log-filter TTL and operation-ID validation boundaries were untested.

## How

Extends tests in log_filter.rs: TTL 60/900 accepted and 59/901 rejected, 128-byte op ID preserved vs 129 rejected, plus empty/whitespace IDs.
