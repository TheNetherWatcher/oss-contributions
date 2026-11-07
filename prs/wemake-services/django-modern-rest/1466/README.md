# Improve performance of _run_checks and _run_async_checks
wemake-services/django-modern-rest · https://github.com/wemake-services/django-modern-rest/pull/1466 · performance refactor · closed-unmerged · opened 2026-09-12, closed 2026-09-13

## What we did
In `Endpoint._run_checks` and `_run_async_checks`, we moved the "is this configured" check into the caller. The throttle-before, auth and throttle-after helpers now run only when configured. Each helper receives the already-checked value as an argument instead of re-reading `self.metadata` and returning early. Behavior is unchanged. We added a unit test for the sync and async paths. It asserts the helpers are not called when unconfigured and are called exactly once each when configured. We also added a changelog entry.

## How we caught it
The maintainer (sobolevn) filed issue #1454. He pointed out that every request calls into the helpers just to have them return early, and that this matters most in async code.

## Why this fix
It does what the issue proposed: check before the call, and only call what is needed. We did not weigh other designs. The PR reported `just lint`, mypy and `just unit` as clean. That was 3369 passed, matching a clean master baseline apart from Docker-only Redis tests we could not run. The CodSpeed bot reported no change on the existing 16 benchmarks, so we have no measured speedup.

## Outcome
Closed without merging on 2026-09-13. We did not record who closed it or why: there were no reviews and no maintainer comments in the PR, only the bot report. The issue itself shows no other discussion.
