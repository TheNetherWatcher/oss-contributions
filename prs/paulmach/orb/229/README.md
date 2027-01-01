# encoding/wkt: fix panic on a lone opening bracket
paulmach/orb · https://github.com/paulmach/orb/pull/229 · bug · open · opened 2027-01-01

## What we did
Parsing cut-off map text such as "LINESTRING(" crashed the program. Check that anything is left after the opening bracket, and return the usual invalid-data error if not.

## How we caught it
Reading the source, then running the parser on cut-off input.

## Why this fix
The same helper already returns this error for other unclosed brackets.

## Results
No crash; the two new test cases crash the old code. 40 seconds of random input found no other crashes.

## Outcome
Open.
