# feat(ensemble): add cleanup policy to agentConfigs for scheduled runs

- **Repo:** sympozium-ai/sympozium (676★)
- **PR:** https://github.com/sympozium-ai/sympozium/pull/713
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-11-27
- **Issue:** sympozium-ai/sympozium#213
- **Diff:** +135 -0 in 13 files
- **Languages:** Go,YAML,Markdown

## What

Scheduled AgentRuns always got cleanup: delete, so a failed scheduled run's pod was gone before you could look at it.

## How

Adds an optional cleanup field (delete | keep) on Ensemble.spec.agentConfigs[]. The Ensemble controller copies it onto the generated Agent, and the schedule controller sets it on each AgentRun it creates; CRDs regenerated, persona fields table in the writing-ensembles guide updated.

## Impact

New TestSympoziumScheduleReconcile_PropagatesCleanup (unset, delete, keep); the ensemble convergence fixture sets cleanup so the parity tests cover it. go test -race ./..., make vet, gofmt and make helm-sync-check pass.
