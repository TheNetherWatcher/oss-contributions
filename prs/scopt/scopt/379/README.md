# Do not use the fallback when a repeated option was given
scopt/scopt · https://github.com/scopt/scopt/pull/379 · bug · open · opened 2026-12-25

## What we did
The fallback of an option that may be repeated was applied even if the option was given. Applies fallbacks only to options that have not occurred.

## How we caught it
Found while testing option combinations; not reported before.

## Why this fix
The occurrence count was already tracked, so one more condition is enough.

## Results
`--tag a` gives `a` instead of `a` followed by the fallback.

## Outcome
Open.
