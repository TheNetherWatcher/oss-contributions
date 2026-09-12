# [ISSUE #10531]🧪Cover client route conversion permission and master filtering

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10548
- **Type:** test
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10531
- **Diff:** +154 -0 in 2 files
- **Languages:** Rust

## What

Adds tests for client route conversion covering permissions and master filtering.

## How

Adds inline tests module in route_conversion.rs for the ordinary-topic branch of topic_route_data2topic_publish_info/subscribe_info: writable queues, read-only queues, missing broker metadata, master filtering.
