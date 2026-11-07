# Cover malformed and failed client offset responses (issue #10534)
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10544 · tests · merged · 2026-09-12

## What we did
We added six unit tests for `consumer_offset_json_from_response` and `reset_offset_table_from_response`. They cover:
- Invalid UTF-8 bodies fail with `PROTOCOL_RESPONSE_FAILED` and keep a typed `Utf8Error` source.
- Non-success responses are rejected, and the broker response code can still be read.
- Malformed reset-offset JSON is rejected without a panic, both with and without a remark.
- Valid UTF-8 text that is not JSON still passes through the consumer-offset decoder unchanged.

We also added a CHANGELOG entry. No production code changed.

## How we caught it
The maintainer (mxsm) filed issue #10534. It said the existing decoder tests only covered success and missing bodies, and not invalid UTF-8, malformed reset JSON, or non-success branches. The issue named the target file.

## Why this fix
The issue asked for tests, and the decoders already behave correctly. The tests pin the behavior that failures stay typed errors and never panic. We left the pass-through of non-JSON text as it is and did not add JSON validation to that decoder, which would be a production change outside the scope. The tests reuse the existing `client_exception` helper. CodeRabbit left review comments, and the PR says the submitter may judge them. We did not record which of them we acted on.

## Outcome
Merged by mxsm on 2026-09-12, the same day it was opened, after his approval. The PR body reports the targeted `cargo test` runs and `cargo fmt --check` passed.
