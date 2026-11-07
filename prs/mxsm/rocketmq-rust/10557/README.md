# [ISSUE #10541] Cover client log-filter TTL and operation ID boundaries
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10557 · tests · merged · 2026-09-12

## What we did
We extended the tests in `log_filter.rs` for `set_properties` and `restore_properties`. Before this, they only covered a normal DEBUG request and an excessive TTL. The new tests check that:
- TTLs of 60 and 900 are accepted, and 59 and 901 are rejected.
- A 128-byte operation ID is accepted and preserved exactly in `logFilterRequestId`, and a 129-byte ID is rejected.
- Empty, whitespace, control-character and unsupported-punctuation IDs are rejected by both entry points.
- `INFO` converts to lowercase `info`, and the restore payload has no `logFilter` directive.

We also added a CHANGELOG entry. No validation logic changed.

## How we caught it
The maintainer (mxsm) filed issue #10541. It said the tests covered a normal request and an excessive TTL, but not both inclusive TTL limits, invalid operation IDs, or set/restore validation parity. It also noted these are pure input checks that need no admin connection.

## Why this fix
The task was test coverage. The tests assert both sides of each boundary (59/60, 900/901, 128/129), which is where off-by-one bugs usually sit. Running the same invalid IDs through both `set_properties` and `restore_properties` guards against the two paths drifting apart. They need no network. There was no feedback that shaped the final version.

## Outcome
Approved and merged by mxsm on 2026-09-12, about 40 minutes after opening. The PR body reports `log_filter::tests` and `cargo fmt --check` passed.
