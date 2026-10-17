# Remove unused AQLQueryError import from arangodb backend

- **Repo:** celery/celery (29134★)
- **PR:** https://github.com/celery/celery/pull/10878
- **Type:** dead-code
- **Status:** merged
- **Opened:** 2026-10-17
- **Closed/merged:** 2026-10-17
- **Issue:** celery/celery#10877
- **Diff:** +1 -2 in 1 files
- **Languages:** Python

## What

Unused AQLQueryError import in the ArangoDB backend.

## How

Removed the import and its None fallback assignment in celery/backends/arangodb.py; no behavior change.
