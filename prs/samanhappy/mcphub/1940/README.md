# feat: reconcile userGroups in settings sync (#1823)
samanhappy/mcphub · https://github.com/samanhappy/mcphub/pull/1940 · feature · merged · opened 2026-12-21

## What we did
User groups and their members could not be declared in the settings file, only managed by hand in the dashboard. Startup sync now reconciles `userGroups` in its own transaction, under a separate `settings_sync` membership source, so manual and OIDC memberships are kept.

## How we caught it
Open issue; the owner posted the accepted JSON shape and semantics, and nobody had claimed it.

## Why this fix
It follows the owner's design. Pruning is left out of this first version, which the owner offered as an option.

## Results
16 of the new and updated tests fail without the change. Full Jest suite passes, plus real startups on PostgreSQL covering grant, revoke and rollback.

## Outcome
Merged on 2026-12-22.
