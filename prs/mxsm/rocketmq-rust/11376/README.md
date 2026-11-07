# [ISSUE #11367]♻️Clarify consumer mutation result and report type names
mxsm/rocketmq-rust · https://github.com/mxsm/rocketmq-rust/pull/11376 · refactor (rename) · merged · 2026-10-10

## What we did
In `rocketmq-admin-core` we renamed three consumer types and updated every use, across 9 files. The renames were `DashboardConsumerTargetOutcome` to `DashboardConsumerTargetResult`, `ConsumerBatchMutationOutcome` to `ConsumerBatchMutationReport`, and `PatchSubscriptionGroupConfigOutcome` to `SubscriptionGroupConfigPatchResult`. The callers we updated include the SRE execution agent and the GPUI and Tauri dashboards.

## How we caught it
The maintainer (mxsm) filed issue #11367 as a contributor task. It listed the three types, their canonical names and a file checklist. This was not self-sourced.

## Why this fix
The issue prescribed the names, so we followed them exactly. It's a pure rename with no behaviour change, so the risk is a missed reference in a downstream crate. We covered that by searching for all usages across the repo's crates, including the dashboards. Not recorded: whether we built the whole workspace. From the diff, the changes are mechanical.

## Outcome
Merged within about 20 minutes of opening, on 2026-10-10. mxsm approved it with no review comments.
