# [ISSUE #10528]🐛Return None instead of panicking when last slash follows first dot

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/10545
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-09-12
- **Closed/merged:** 2026-09-12
- **Issue:** mxsm/rocketmq-rust#10528
- **Diff:** +14 -1 in 2 files
- **Languages:** Rust

## What

parse_instance_id_from_endpoint panicked on endpoints like http://example.com/MQ_INST_abc_def where the last slash comes after the first dot.

## How

Replaced unchecked endpoint[start..dot_pos] slice with endpoint.get(start..dot_pos).map(str::to_owned), returning None on invalid range; added regression tests.
