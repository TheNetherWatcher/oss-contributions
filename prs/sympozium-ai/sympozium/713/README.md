# feat(ensemble): add cleanup policy to agentConfigs for scheduled runs
sympozium-ai/sympozium · https://github.com/sympozium-ai/sympozium/pull/713 · feature · merged · opened 2026-11-21

## What we did
Scheduled AgentRuns always got cleanup: delete, so a failed scheduled run's pod was gone before you could look at it. Adds an optional cleanup field (delete | keep) on Ensemble.spec.agentConfigs[]. The Ensemble controller copies it onto the generated Agent, and the schedule controller sets it on each AgentRun it creates; CRDs regenerated, persona fields table in the writing-ensembles guide updated.

## How we caught it
Taken from a feature request (#213) where the discussed approach was Option A, a cleanup field on Ensemble agentConfigs.

## Why this fix
It follows the same path as env and runTimeout; unset still means delete, so existing setups are unchanged, and manually applied AgentRuns keep their own spec.cleanup.

## Results
New TestSympoziumScheduleReconcile_PropagatesCleanup (unset, delete, keep); the ensemble convergence fixture sets cleanup so the parity tests cover it. go test -race ./..., make vet, gofmt and make helm-sync-check pass.

## Outcome
Merged on 2026-11-27.
