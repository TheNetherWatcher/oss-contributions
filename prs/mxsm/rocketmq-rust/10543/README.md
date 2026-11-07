# Add tests for malformed and failed client offset responses
rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10543 · test · closed, unmerged (superseded by #10544) · 2026-09-12

## What we did
We added six tests to the client's offset-response decoder unit tests. They cover `consumer_offset_json_from_response` and `reset_offset_table_from_response`. The cases are:
- invalid UTF-8 bodies fail with `PROTOCOL_RESPONSE_FAILED` and keep a typed `Utf8Error` source;
- non-success responses are rejected, and the broker response code stays inspectable;
- malformed reset-offset JSON is rejected without a panic, with and without a remark;
- raw UTF-8 text that isn't JSON still passes through the consumer-offset decoder unchanged.

We also added a changelog line. No production code changed.

## How we caught it
Not self-sourced. Maintainer mxsm filed test-coverage issue #10534. It said the existing decoder tests only cover success and missing bodies, and it listed the file and the decoder functions to extend.

## Why this fix
The issue asked for these error branches to stay typed failures instead of being accepted or panicking. Tests are the right fix because the decoding logic was already correct. We matched the issue's naming convention (decoder function name as the test prefix) and reused the existing `client_exception` helper to check response codes. The pass-through test pins current behaviour, so no JSON validation gets added by accident. The PR description lists `cargo test` for both decoders and `cargo fmt --check`, all passing.

## Outcome
Closed without merging. We commented that it was superseded by #10544, the same change with a cleaned-up commit. The only review was an automated CodeRabbit comment. The outcome of #10544 is not covered here.
