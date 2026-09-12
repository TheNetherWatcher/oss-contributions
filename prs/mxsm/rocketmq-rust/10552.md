# [ISSUE #10536]🧪Cover recovery after malformed client trace records

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10552
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10536
- **Diff:** +242 -0 in 2 files
- **Languages:** Rust

## What

Adds tests proving the trace decoder recovers after malformed trace records.

## How

Extends tests in trace_data_encoder.rs for decoder_from_trace_data_string: truncated records between valid ones, truncated Pub/SubBefore/SubAfter records, built from real encoder fixtures.
