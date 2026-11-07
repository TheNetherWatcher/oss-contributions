# [ISSUE #10535] Cover optional reply metadata and reply body ownership
mxsm/rocketmq-rust · [PR #10551](https://github.com/mxsm/rocketmq-rust/pull/10551) · tests · merged · 2026-09-12

## What we did
We extended the `tests` module in `rocketmq-client/src/utils/message_util.rs` around `MessageUtil::create_reply_message`. The new tests cover these cases:
- With only the cluster property set, reply construction succeeds and reply-to, correlation ID and TTL stay absent.
- Each optional property is copied on its own without the others leaking in.
- An unrelated user property is not inherited by the reply.
- The reply body is copied independently of the caller's buffer, so mutating the buffer afterward does not change the reply. An empty body is also covered.

No production code changed. The diff is 102 additions, including a changelog line.

## How we caught it
The maintainer (mxsm) filed test issue #10535. It noted that the helper only had tests for "all optional properties present" and "missing cluster". It listed the missing cases, and we followed that list.

## Why this fix
It is a coverage gap rather than a defect, so tests are the right change. Each case targets a behavior that could regress silently: partial metadata and body ownership. Tests were run with `cargo test -p rocketmq-client-rust --lib utils::message_util::tests`, plus a `cargo fmt` check.

## Outcome
Approved by mxsm and merged about an hour after opening. CodeRabbit was rate-limited on this PR. No changes were requested.
