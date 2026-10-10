# Fix retry jitter accumulating across attempts

- **Repo:** dgilland/pydash (1450★)
- **PR:** https://github.com/dgilland/pydash/pull/293
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-17
- **Issue:** dgilland/pydash#290
- **Diff:** +40 -7 in 3 files
- **Languages:** Python

## What

retry jitter accumulated across attempts (delay=2, scale=1, jitter=(1,1) slept 3,4,5,6).

## How

Jitter is applied only to the individual sleep instead of the running delay_time; removes unreachable branch; fixes max_delay validation message; adds test.
