# [ISSUE #10528] Return None instead of panicking when last slash follows first dot
mxsm/rocketmq-rust · [PR #10545](https://github.com/mxsm/rocketmq-rust/pull/10545) · bug fix · merged · 2026-09-12

## What we did
`NameServerAddressUtils::parse_instance_id_from_endpoint` now returns `None` for a malformed endpoint instead of panicking on an invalid slice. We replaced the unchecked `endpoint[start..dot_pos]` with `endpoint.get(start..dot_pos).map(str::to_owned)`. We added a regression test for both inputs from the issue and a changelog entry. The diff is 14 additions and 1 deletion.

## How we caught it
The maintainer (mxsm) filed issue #10528, so this was not self-sourced. It describes the cause: `start` comes from the last `/` and `dot_pos` from the first `.`. With a dotted host followed by a path, such as `http://example.com/MQ_INST_abc_def` or `http://example.com/`, `start` lands past `dot_pos`. The issue reports a standalone probe where both inputs panicked and normal endpoints returned `Some("MQ_INST_abc_def")`.

## Why this fix
The root cause is an unchecked range, so a checked `get` fixes it where it happens. The function already returns `Option`, so `None` fits the existing contract. Ordinary bare and HTTP instance endpoints, empty input and no-dot input keep their results. We did not record any alternative parsing approach. Tests ran with `cargo test -p rocketmq-client-rust --lib config_support::name_server_address_utils::tests`, plus a `cargo fmt` check.

## Outcome
Approved by mxsm and merged about an hour after opening. No review changes were requested.
