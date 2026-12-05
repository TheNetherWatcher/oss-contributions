# perf(truncatewords): stop scanning once enough words are found
harttle/liquidjs · https://github.com/harttle/liquidjs/pull/1023 · performance · merged · opened 2026-11-28

## What we did
Scan words lazily with /\S+/g, stop at the limit (floored, as slice did), and add the ellipsis only if anything follows the last kept word.

## How we caught it
Found by a code-reading scout on liquidjs; reproduced with renderSync on long strings, then reran a randomized old-vs-new equivalence check covering Unicode whitespace and fractional limits.

## Why this fix
The existing specs already pin the tricky whitespace rules (trailing whitespace counts as a word), so a lazy scan that reproduces them exactly is a contained change with no new behaviour.

## Results
200 strings, truncatewords: 30, median of 9 runs on Node 24, M4 Pro; rendered output hash identical.

## Outcome
Merged on 2026-11-28.