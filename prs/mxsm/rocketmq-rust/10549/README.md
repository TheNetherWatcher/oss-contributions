# Add tests for multi-filter producer queue selection
rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10549 · test · merged · 2026-09-12

## What we did
We added four `multi_filter` integration tests for `select_one_message_queue_filters` in `rocketmq-client`:
- a broker filter and a queue-ID filter that intersect in exactly one queue always select that queue, across every round-robin rotation;
- disjoint filters return `None`;
- reversing the filter order gives the same result;
- after an all-rejected call, a later permissive filter set still selects a queue.

We also added a changelog entry. No production selection logic changed.

## How we caught it
Not self-sourced. Maintainer mxsm filed test-coverage issue #10532. It noted that the existing `select_with_filters_matches_and_no_match` test only exercises one filter at a time.

## Why this fix
The helper takes several filters and must return a queue that satisfies all of them. Disjoint filters must not behave like a union. The earlier test could not show that, so the new tests use a small four-queue fixture across two brokers. We reused closure-based filters as the existing test does, and followed the issue's naming and file instructions. The PR description lists `cargo test ... multi_filter` and `cargo fmt --check`, both passing.

## Outcome
Merged on 2026-09-12, about an hour after opening. mxsm approved it. It closes issue #10532.
