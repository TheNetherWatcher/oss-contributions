# fix: make compile time linear in the number of warnings
lfortran/lfortran · https://github.com/lfortran/lfortran/pull/22068 · perf · open · opened 2026-12-25

## What we did
Compiling a file with thousands of warnings took many seconds, and doubling the warnings quadrupled the time. Each source file is read once when messages are shown, and the checker looks only at new messages for errors.

## How we caught it
Filed issue.

## Why this fix
There were two causes: fixing only the message display left the checker quadratic.

## Results
8,000 warnings: 9.25 s to 0.28 s, with the same messages. Unit, reference and integration suites pass.

## Outcome
Open.
