# fix: apply BYDAY offsets that limit BYMONTHDAY or BYYEARDAY
ical4j/ical4j · https://github.com/ical4j/ical4j/pull/1033 · bug · merged · opened 2026-12-21

## What we did
Calendar rules like "the 2nd Friday, if it is the 13th" returned no dates, because numbered weekdays were ignored when combined with BYMONTHDAY or BYYEARDAY. The filter now checks each date's position in the month or year.

## How we caught it
Self-sourced by comparing rules with python-dateutil; not filed before, so we opened the issue with the PR.

## Why this fix
Checking the position directly was far faster than reusing the expansion logic (3,000 rules in 0.5 s instead of minutes).

## Results
All 10 new cases fail before the fix. Full check passes. 67 of 3,000 random rules still differ, from a separate bug that is already on develop.

## Outcome
Merged on 2026-12-22.
