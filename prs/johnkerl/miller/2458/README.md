# `mlr step`: keep records in groups shorter than the `shift_lead` or `slwin` look-ahead
johnkerl/miller · https://github.com/johnkerl/miller/pull/2458 · bug · open · opened 2026-12-22

## What we did
`mlr step` with shift_lead_n or slwin_m_n silently dropped records from any group with fewer than n records. At end of stream the look-ahead window was shifted once per remaining record; a short group never filled its window, so it needs more. Now it shifts until the record being drained is at the center.

## How we caught it
Self-sourced by reading the step verb and running it on small groups; not filed before, so we opened issue #2457 with the PR.

## Why this fix
Smallest change: reuses the existing window keeper, and groups with at least n records still get one shift per record.

## Results
Three existing cases had the bug in their expected output and each gain the missing row; new case verb-step/0029 prints nothing on main. 400 random inputs match a separate Python calculation. Unit and regression tests pass.

## Outcome
Open, awaiting review.
