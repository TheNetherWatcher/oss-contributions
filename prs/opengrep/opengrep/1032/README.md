# rules: an unknown option is skipped with a warning
opengrep/opengrep · https://github.com/opengrep/opengrep/pull/1032 · bug · open · opened 2026-12-25

## What we did
A typo or a wrong value in a rule's options crashed the whole scan with an unreadable error. Each option is read on its own: an unknown one is skipped with a warning, a wrong value is reported.

## How we caught it
Filed issue.

## Why this fix
The old commented-out fix changed a global setting that is not thread-safe, so options are checked one by one instead.

## Results
The warning gives the option and the rule, the error also the file and the line. All 8,840 selected tests succeed.

## Outcome
Open.
