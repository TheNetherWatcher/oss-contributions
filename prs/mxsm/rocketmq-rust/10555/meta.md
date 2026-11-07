# [ISSUE #10539]🧪Cover missing message bodies and multi-dispatch path rejection

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10555
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10539
- **Diff:** +82 -0 in 2 files
- **Languages:** Rust

## What

Adds tests for Validators::check_message early rejection branches.

## How

Extends validators.rs tests: None message, missing/empty body, and PROPERTY_INNER_MULTI_DISPATCH containing the path separator all rejected with MessageIllegal.
