# [ISSUE #10539] Cover missing message bodies and multi-dispatch path rejection

mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10555 · tests · merged · 2026-09-12

## What we did
We extended the existing tests in `rocketmq-client/src/base/validators.rs` for `Validators::check_message` and added a CHANGELOG entry. Before this, only an exact-size-limit test existed. The new tests check that:
- An absent message is rejected with `MessageIllegal`.
- A missing body and an empty body are both rejected with the same code.
- A multi-dispatch property containing the platform path separator rejects an otherwise valid message.
- A valid message with no multi-dispatch property, or a separator-free value, passes.

No production validation logic changed.

## How we caught it
Not self-sourced. The maintainer (mxsm) filed test-gap issue #10539 saying several early rejection branches of `check_message` had no coverage.

## Why this fix
We followed the issue's guidance. Messages are built with `build_unchecked()` so the builder does not reject them before the validator under test runs. The separator comes from `std::path::MAIN_SEPARATOR`, so the test works on any platform. The issue said not to redefine cross-platform path policy, so we only pinned current behavior. Validation was `cargo test -p rocketmq-client-rust --lib base::validators::tests::check_message` and `cargo fmt -- --check`, both reported passing.

## Outcome
Merged about 40 minutes after opening. mxsm approved with no comments.
