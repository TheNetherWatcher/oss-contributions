# Keep the original text of dates and timestamps in YAML input
johnkerl/miller · https://github.com/johnkerl/miller/pull/2460 · bug · open · opened 2026-12-21

## What we did
Unquoted dates in YAML input came out as Go time strings (2024-01-05 became 2024-01-05 00:00:00 +0000 UTC), which also broke strptime. Timestamp nodes are marked as strings before decoding, which covers values, map keys, aliases, and merge keys in one place.

## How we caught it
Self-sourced by comparing YAML input with the same data as CSV; not filed before, so we opened issue #2459 with the PR.

## Why this fix
One small tree walk before decoding, instead of handling time values separately for values and for keys.

## Results
New unit test and case io-yaml-io/0009. Unit and regression tests pass.

## Outcome
Open, awaiting review.
