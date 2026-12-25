# Limit the history and suppressed jobs that incoming packets create

- **Repo:** avahi/avahi (1590★)
- **PR:** https://github.com/avahi/avahi/pull/1046
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** #1044
- **Diff:** +48 -10 in 2 files
- **Languages:** C

## What

A flood of distinct records grew the scheduler lists without limit, and each record searches them.

## How

Caps the history and suppressed jobs that incoming packets create at 256 per list.

## Impact

Distinct queries: about 250 to 20 ms of CPU per packet; same-name responses only 270 to 132 ms.
