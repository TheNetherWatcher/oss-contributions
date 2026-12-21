# `mlr step`: keep records in groups shorter than the `shift_lead` or `slwin` look-ahead

- **Repo:** johnkerl/miller (10076★)
- **PR:** https://github.com/johnkerl/miller/pull/2458
- **Type:** bug
- **Status:** open
- **Opened:** 2026-12-22
- **Closed/merged:** -
- **Issue:** johnkerl/miller#2457
- **Diff:** +14 -3 in 7 files
- **Languages:** Go

## What

`mlr step` with shift_lead_n or slwin_m_n silently dropped records from any group with fewer than n records.

## How

At end of stream the look-ahead window was shifted once per remaining record; a short group never filled its window, so it needs more. Now it shifts until the record being drained is at the center.

## Impact

Three existing cases had the bug in their expected output and each gain the missing row; new case verb-step/0029 prints nothing on main. 400 random inputs match a separate Python calculation. Unit and regression tests pass.
