# [ISSUE #10540] Cover remote offset memory reads and topic snapshot isolation
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/10556 · test coverage · merged · 2026-09-12

## What we did
10540 We also added a CHANGELOG entry. No production logic changed.

## How we caught it
Not self-sourced. Maintainer mxsm filed test-coverage issue #We extended the existing tests in `remote_broker_offset_store.rs`, reusing the `new_store` fixture. They check that `ReadFromMemory` tells an absent queue (-1) apart from a stored zero offset, and that `MemoryFirstThenStore` returns cached values without a network fallback. They also check that `clone_offset_table` filters by exact topic and that returned snapshots are detached from later store changes. describing the gap and the file to test, and we picked it up.

## Why this fix
The issue pointed out these memory-only paths can be tested without a broker, so we kept the tests off the network and started no services. The change is tests only, in the inline `tests` module the issue asked for. We ran the module's tests and a format check, and both passed.

## Outcome
Merged about an hour after opening (2026-09-12) with an approval from mxsm and no change requests. No measured impact; this adds regression coverage.
