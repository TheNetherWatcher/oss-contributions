# [ISSUE #10536] Cover recovery after malformed client trace records
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10552 · test · merged · 2026-09-12

## What we did
We extended the tests in `rocketmq-client/src/trace/trace_data_encoder.rs` with `decode_malformed*` tests for `decoder_from_trace_data_string`, and added a CHANGELOG entry. The tests check that:
- A truncated record between two valid ones is skipped, and both valid records survive in order.
- Truncated Pub, SubBefore, SubAfter, EndTransaction and Recall records decode to nothing.
- A corrupted Pub timestamp, Pub cost or SubBefore retry-count skips that record while the next valid record still decodes.
- An unknown trace type, or repeated separators, produce no contexts.

No decoding logic changed.

## How we caught it
The maintainer (mxsm) filed issue #10536. It noted that the decoder promises to skip malformed records, but the suite mostly covered empty input and valid round trips. This was not self-sourced.

## Why this fix
The issue asked for tests, so we added tests and left the decoder alone. We built the valid neighbour records with the real `encoder_from_context_bean` rather than hand-written strings. That keeps the tests tied to the actual wire format. A small helper replaces one field in an encoded record, so each corruption case is minimal. We ran `cargo test ... trace::trace_data_encoder::tests::decode_malformed` and `cargo fmt --check`, and both passed.

## Outcome
mxsm approved the PR and it merged on 2026-09-12, about 50 minutes after we opened it. It adds regression protection only.
