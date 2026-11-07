# [ISSUE #10542] Make queue selector examples safe for empty queues and negative IDs
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10558 · docs · merged · 2026-09-12

## What we did
We fixed the Rustdoc examples on `MessageQueueSelector` and `MessageQueueSelectorFn` in `rocketmq-client/src/producer/message_queue_selector.rs`. Both computed `order_id % mqs.len()` before checking for queues. Now each:
- Returns `None` on an empty slice.
- Uses `rem_euclid` for signed order IDs.
- Runs as a real doctest, with `no_run` dropped and self-contained message and queue fixtures.

The doctests assert `None` for an empty slice, deterministic selection for positive IDs, `-1` and `i64::MIN`, and `None` for an argument that cannot downcast to `i64`. Public signatures and production code are unchanged.

## How we caught it
The maintainer (mxsm) filed the doc issue #10542. It pointed out that copying the examples with an empty slice divides by zero. It also pointed out that a negative ID gives a negative remainder, which becomes a huge `usize` and spuriously returns `None`. The snippets were `no_run` and never invoked, so their compile checks could not catch either problem. This was not self-sourced.

## Why this fix
Users copy doc examples, so the examples must be correct. The empty-slice guard prevents the division by zero. `rem_euclid` always gives a non-negative index, unlike a raw signed `%`. Making the snippets executable means the doctests would now catch a regression. We ran `cargo test -p rocketmq-client-rust --doc message_queue_selector` and `cargo fmt --check`, and both passed. We changed no library code, because the bug was only in the examples.

## Outcome
mxsm approved the PR and it merged on 2026-09-12, about 35 minutes after we opened it.
