# feat: reconcile userGroups in settings sync (#1823)

- **Repo:** samanhappy/mcphub (2928★)
- **PR:** https://github.com/samanhappy/mcphub/pull/1940
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-12-21
- **Closed/merged:** 2026-12-22
- **Issue:** samanhappy/mcphub#1823
- **Diff:** +484 -25 in 11 files
- **Languages:** TypeScript

## What

User groups and their members could not be declared in the settings file, only managed by hand in the dashboard.

## How

Startup sync now reconciles `userGroups` in its own transaction, under a separate `settings_sync` membership source, so manual and OIDC memberships are kept.

## Impact

16 of the new and updated tests fail without the change. Full Jest suite passes, plus real startups on PostgreSQL covering grant, revoke and rollback.
