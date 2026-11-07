# [ISSUE #10531] Cover client route conversion permission and master filtering
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10548 · test coverage · merged · 2026-09-12

## What we did
10531 We also added a CHANGELOG entry. No production logic changed.

## How we caught it
Not self-sourced. Maintainer mxsm filed test-coverage issue #We added tests for the ordinary-topic branch of `topic_route_data2topic_publish_info` and `topic_route_data2topic_subscribe_info`. They check that writable queues with a master broker are selected, and that read-only, unknown-broker and slave-only queues are dropped from publish info. They also check that subscribe info picks readable queues without needing master metadata, and that read and write queue counts are independent. describing the gap and the file to test, and we picked it up.

## Why this fix
The issue said this branch mixes permission bits, broker metadata and master availability, so the selection matrix needed focused assertions to keep producers from getting unusable queues. The change is tests only, in the inline `tests` module the issue asked for. We ran the module's tests and a format check, and both passed.

## Outcome
Merged about an hour after opening (2026-09-12) with an approval from mxsm and no change requests. No measured impact; this adds regression coverage.
