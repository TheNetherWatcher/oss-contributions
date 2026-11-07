# Select ann2rr intervals by time in the record
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/622 · bug fix · merged · 2026-11-01

## What we did
`ann2rr`'s `start_time` and `stop_time` were compared with each interval's length, not where it sits in the record. They now select by when each interval ends in the record, matching the WFDB `ann2rr` program's `-f` and `-t` options. Annotations from `start_time` to `stop_time` (both inclusive) are used, and the first interval is measured from `start_time`. On record 100 (360 Hz), `start_time=0.9` went from 30 intervals, all longer than 0.9 s, to 2272 intervals. `stop_time=0.5` went from 2 intervals to 1, the beat at sample 77.

## How we caught it
Issue #617, filed by maintainer tompollard. It quotes the faulty comparison and shows a repro on record 100 against the docstring, which describes the options as times in seconds.

## Why this fix
The root cause was comparing the wrong quantity, so the fix changes the comparison rather than documenting the odd behaviour. The WFDB C program is the reference. A parametrized test covers start only, stop only, both, a beat exactly at the start (a zero-length first interval, as in C), and a range with no beats. Four cases fail without the change.

Review feedback that shaped the final version:
- Raise `ValueError` when `start_time` is after `stop_time`, because the result was silently empty. The C program swaps them. We took this and check it before the annotation file is read.
- Round half a sample up, as the WFDB library does, instead of Python's round-half-even. We took this and added a `start_time=0.125` at 100 Hz test case, which gives sample 13.
- `stop_time=0` was left returning an empty result. The reviewer agreed that was right.
- The changelog entry moved to `changelog.d/ann2rr-time-range.rst` after `main` changed.

## Outcome
Merged the same day. The reviewer compared output against the C `ann2rr` on several records and the intervals matched exactly, and re-checked after the changes. A transient PhysioNet outage caused some CI failures, which the maintainer handled.
