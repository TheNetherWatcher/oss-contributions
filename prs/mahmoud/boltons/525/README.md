# Pick the bytes2human unit after rounding
mahmoud/boltons · https://github.com/mahmoud/boltons/pull/525 · bug fix · closed (folded into #609) · 2026-10-02

## What we did
We changed `bytes2human` to choose the unit from the value after rounding to `ndigits`. Now `bytes2human(1048575)` gives `'1M'` instead of `'1024K'`, and `bytes2human(1023.99, 1)` gives `'1.0K'`. The code change is one line in the loop condition. We updated one old assertion, which had expected `'1024.0K'` and now expects `'1.0M'`. We kept a just-below-boundary case at `ndigits=3` and added rollover and negative-value cases.

## How we caught it
Self-sourced. While reading `strutils` for edge cases, we noticed that #403 only fixed exact powers of 1024. Values that reach 1024 only after rounding still showed the wrong unit. We filed issue #524 with a repro, then opened this PR.

## Why this fix
The cause was picking the unit before rounding, so the fix is in the unit-selection condition rather than a post-hoc string fix. We kept it minimal and avoided the NaN/inf handling in #508 to prevent conflicts. The PR says the full suite passed under tox on py39 and py313.

## Outcome
Closed unmerged. Maintainer mahmoud wrote that it was folded into #609, with credit in that PR's description, and thanked us for the report and repro. So the fix landed through his combined PR, not ours.
