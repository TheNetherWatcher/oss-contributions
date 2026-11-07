# text: format pre-epoch timestamps in time transformers
jedib0t/go-pretty · https://github.com/jedib0t/go-pretty/pull/444 · bug fix · open (no maintainer response recorded) · opened 2026-10-30

## What we did
`NewTimeTransformer` and `NewUnixTimeTransformer` used to render any date before 1970 as an empty string. They now format those dates normally. The zero `time.Time` and the epoch itself still render empty. For unix timestamps, the unit (seconds, ms, µs or ns) is now detected from the magnitude. Negative values in any unit therefore resolve to the right date.

## How we caught it
Self-sourced, from reading the code. Notes from the session say we found that `formatTime` used `t.Unix() > 0`, and that 1970-01-01 would also render blank. We filed issue #442 with repros: `time.Unix(-1, 0)` gave `""`, and `-468682200` should be `1955-02-24T10:30:00Z`.

## Why this fix
There were two root causes. The `> 0` check was meant to hide unset values but also hid every earlier date. The unit detection compared the signed value to positive thresholds, so negative ms, µs and ns values were never recognised. The fix replaces the check with `!t.IsZero() && t.Unix() != 0`, which keeps "not set" blank. Unit detection now compares the absolute value. We didn't change the API or the output for dates after 1970. We added pre-epoch tests for both transformers (all units) and tests that the zero value and epoch still render empty. CI shows Sonar passing and coverage staying at 100%, with the patch fully covered.

## Outcome
Still open, with no review feedback recorded. It is linked to close #442.
