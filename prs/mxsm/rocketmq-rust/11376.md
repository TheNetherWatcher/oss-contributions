# [ISSUE #11367]♻️Clarify consumer mutation result and report type names

- **Repo:** mxsm/rocketmq-rust (1538★)
- **PR:** https://github.com/mxsm/rocketmq-rust/pull/11376
- **Type:** refactor
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-10
- **Issue:** mxsm/rocketmq-rust#11367
- **Diff:** +40 -38 in 9 files
- **Languages:** Rust

## What

Clarifies Admin-core consumer mutation result type names.

## How

Renames DashboardConsumerTargetOutcome->DashboardConsumerTargetResult, ConsumerBatchMutationOutcome->ConsumerBatchMutationReport, PatchSubscriptionGroupConfigOutcome->SubscriptionGroupConfigPatchResult and updates all callers across dashboards and SRE agent.
