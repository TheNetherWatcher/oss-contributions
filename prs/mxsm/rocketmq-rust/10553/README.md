# [ISSUE #10537] Cover ProcessQueue message storage at integer offset boundaries
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10553 · test coverage · merged · 2026-09-12

## What we did
10537 We also added a CHANGELOG entry. No production logic changed.

## How we caught it
Not self-sourced. Maintainer mxsm filed test-coverage issue #We added tests that call `ProcessQueueMessageStore` directly at `i64` extremes. They cover contiguous insert and drain at `i64::MAX`, reverse-order prepend at `i64::MIN`, and sparse fallback when both extremes are present. They also check that no stale base offset survives after clearing or draining. describing the gap and the file to test, and we picked it up.

## Why this fix
The issue noted the store uses checked and saturating arithmetic but no test hit the endpoint values or reuse after draining them, so overflow regressions would go unnoticed. The change is tests only, in the inline `tests` module the issue asked for. We ran the module's tests and a format check, and both passed.

## Outcome
Merged about an hour after opening (2026-09-12) with an approval from mxsm and no change requests. No measured impact; this adds regression coverage.
