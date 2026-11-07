# Read units containing any non-whitespace characters
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/609 · bug fix · merged · 2026-10-31

## What we did
Changed the header regex for signal units from a narrow character class to `\S*`. Units such as `a.u.` or `uV*s` are now read intact. We added a round-trip test and a changelog entry.

## How we caught it
Self-sourced; no issue is linked. Not recorded how we first noticed it; from the PR, we reproduced it by writing a record with `wrsamp` using units `a.u.` and reading it back with `rdheader`. Units came back as `['a']`, and the rest of the line ended up in the signal name.

## Why this fix
The old pattern `[\w\^\-\?%\/]*` leaves out characters like `.` and `*`. WFDB only excludes whitespace from units, and `wrsamp` already accepts any whitespace-free units, so reading and writing were inconsistent. Fixing the regex addresses the cause. We parsed every signal line in `sample-data/` with old and new patterns. The only differences were two signals with `°` units in `test_generator_2.hea`. The test round-trips `mV`, `a.u.`, `uV*s`, `mmHg/s` and `10^-3`. The `a.u.` and `uV*s` cases fail on main. The reviewer confirmed `\S*` matches the WFDB C library's behaviour.

## Outcome
Merged the same day. tompollard also read all 88 sample headers on main and on the branch and found every field identical.
