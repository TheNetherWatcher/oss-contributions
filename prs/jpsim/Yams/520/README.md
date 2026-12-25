# Fix crash when loading base 60 integers that do not fit
jpsim/Yams · https://github.com/jpsim/Yams/pull/520 · bug · open · opened 2026-12-25

## What we did
Loading a base 60 integer that does not fit in the integer type crashed the process. Uses overflow-checked arithmetic and handles such values like decimal integers that do not fit.

## How we caught it
Found by testing the limits of the integer formats; not reported before.

## Why this fix
It follows what the library already does for decimal integers that are too large.

## Results
`9223372036854775807:59` loads as a string instead of crashing.

## Outcome
Open.
