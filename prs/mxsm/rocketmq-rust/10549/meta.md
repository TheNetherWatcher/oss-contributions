# [ISSUE #10532]🧪Cover conjunction of multiple producer queue filters

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10549
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10532
- **Diff:** +65 -0 in 2 files
- **Languages:** Rust

## What

Adds missing tests for combining multiple producer queue filters, which were only tested one at a time.

## How

Extends integration_tests.rs with multi_filter tests: single-queue intersection across round-robin rotations, disjoint filters return None, order independence, recovery after all-rejected call. No production change.
