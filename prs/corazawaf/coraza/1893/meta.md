# fix(auditlog): attach a rule's error log once instead of per match

- **Repo:** corazawaf/coraza (4083★)
- **PR:** https://github.com/corazawaf/coraza/pull/1893
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-12-05
- **Closed/merged:** 2026-12-21
- **Issue:** https://github.com/corazawaf/coraza/issues/1892
- **Diff:** +71 -97 in 2 files
- **Languages:** Go

## What

With audit log parts H and K, every match of a rule got a full copy of the rule's O(N) error log, so N matches cost O(N^2).

## How

Attach ErrorLog() to the rule's first message only and call it once per rule.

## Impact

400 matches: 27.8 ms -> 0.32 ms, 7.1 MB -> 122 KB.
