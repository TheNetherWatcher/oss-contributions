# Remove unused AQLQueryError import from arangodb backend
celery/celery · https://github.com/celery/celery/pull/10878 · dead-code cleanup · merged 2026-10-17 (opened same day)

## What we did
Removed the unused `AQLQueryError` import, and its `None` fallback assignment for when pyArango is missing, from `celery/backends/arangodb.py`. No behaviour change.

## How we caught it
Self-sourced. While reading the backend we grepped `celery` and `t` and found the name only in the import and the fallback, never referenced, tests included. We filed issue #10877 ourselves. A reviewer later traced it to the "Implement safer ArangoDB queries" change (#8351), after which the import was dead.

## Why this fix
Deleting dead code is the whole fix. The fallback assignment goes with it, and the module still imports without pyArango because the other fallback (`py_arango_connection`) is unchanged. No new test was needed since existing coverage exercises the backend: `t/unit/backends/test_arangodb.py` passes (14 tests) and flake8 is clean on the file.

## Outcome
Reviewers confirmed the grep and tests independently, auvipy approved, and it merged within hours. Codecov reported all modified lines covered.
