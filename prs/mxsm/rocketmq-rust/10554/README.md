# [ISSUE #10538] Cover ClientError ownership conversion and typed source retention
mxsm/rocketmq-rust · [PR #10554](https://github.com/mxsm/rocketmq-rust/pull/10554) · tests · merged · 2026-09-12

## What we did
We added a `tests` module to `rocketmq-client/src/client_error.rs` for `ClientError::into_error` and the shared-error helpers. The tests cover these cases:
- A sole owner consumed by `into_error` returns the original `Error`, keeping both the descriptor and the typed `std::io::Error` cause.
- While a clone is alive, the "extra wrapper" branch is taken. The descriptor is kept and the source is the retained `ClientError`, which still exposes the original cause via `source_ref`.
- The retained clone stays usable and its `Arc` identity is unchanged.
- `from_shared` and `into_shared_error` round-trip the same `Arc`, checked with `Arc::ptr_eq`.
- `source_ref` returns `None` for an unrelated source type.

No production code changed. The diff is 69 additions, including a changelog line.

## How we caught it
The maintainer (mxsm) filed test issue #10538. It pointed out that the client test suite had no calls to `into_error`, even though it has two separate paths for unique and shared ownership.

## Why this fix
Both paths must keep the descriptor, context and typed cause, and neither was tested directly. Tests are the right change because the behavior is intended and only coverage was missing. Tests were run with `cargo test -p rocketmq-client-rust --lib client_error::tests`, plus a `cargo fmt` check.

## Outcome
Approved by mxsm and merged within about 45 minutes of opening, with no requested changes.
