# [ISSUE #10530] Cover offset snapshot round trips and malformed queue keys

mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10547 · tests · merged · 2026-09-12

## What we did
We added an inline test module to `rocketmq-client/src/consumer/store/offset_serialize_wrapper.rs` (about 97 lines, plus a CHANGELOG entry). It covers the offset persistence path from `OffsetSerializeWrapper` through `OffsetSerialize` and JSON and back. There are four tests:
- Two queues with different topics, brokers and queue IDs round-trip with every key and signed offset kept.
- An offset above `i32::MAX` is not narrowed.
- One valid and one invalid queue key: only the invalid entry is dropped.
- An empty table round-trips and keeps the `offsetTable` field name.

No production code changed.

## How we caught it
Not self-sourced. The maintainer (mxsm) filed test-gap issue #10530. It noted that the existing public API smoke test only checks one encoded value. It did not protect a full round trip or the branch that skips a corrupt queue key.

## Why this fix
The issue listed the four cases and the acceptance criteria, and we followed them. We compare decoded maps and atomic values, not HashMap ordering or log output. We keep the existing persisted layout and the skip-invalid-entry behavior. We never serialize a nonempty wrapper directly as a JSON object with struct keys, since the issue ruled that out. Validation was `cargo test -p rocketmq-client-rust --lib consumer::store::offset_serialize_wrapper::tests` and `cargo fmt -- --check`, both reported passing. Review feedback beyond approval is not recorded.

## Outcome
Merged the same day it was opened (about an hour later). mxsm approved with no comments.
