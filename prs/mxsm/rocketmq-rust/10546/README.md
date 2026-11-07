# [ISSUE #10529] Cover ControllableOffset freeze and overwrite semantics
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10546 · test · merged · 2026-09-12

## What we did
We added an inline `tests` module to `rocketmq-client/src/consumer/store/controllable_offset.rs` with four tests of the freeze contract, and a CHANGELOG entry. No production code changed. The tests check that:
- An unfrozen offset takes a lower value only when `increase_only` is false.
- `update_and_freeze` locks the value against `update` (both modes) and `update_unconditionally`.
- `new_frozen` rejects updates straight away.
- A second `update_and_freeze` replaces the frozen value, and the new value stays locked.

## How we caught it
The maintainer (mxsm) filed issue #10529, a "Test" issue asking for coverage of this behaviour. The PR body says the freeze contract had no dedicated tests. This was not self-sourced.

## Why this fix
The issue asked only for tests, so changing behaviour would have been out of scope. Each test pins one observable rule of the freeze contract through the public API. That way a later refactor of the atomics cannot silently change it. We ran `cargo test -p rocketmq-client-rust --lib consumer::store::controllable_offset::tests` and `cargo fmt --check`, and both passed. No review feedback changed the code.

## Outcome
mxsm approved the PR and it merged about an hour after we opened it, on 2026-09-12. It adds test coverage only, so there is no runtime impact.
