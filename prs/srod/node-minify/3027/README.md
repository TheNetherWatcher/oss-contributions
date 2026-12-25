# perf(jsonminify): replace jsonminify with a linear-time minifier
srod/node-minify · https://github.com/srod/node-minify/pull/3027 · performance · merged · opened 2026-12-24

## What we did
jsonminify searched all the text before every quote, so minifying took quadratic time. Own small minifier that reads the text once; drops the jsonminify dependency.

## How we caught it
Open issue #3011, found while looking for performance work; reproduced locally first.

## Why this fix
The old library is unmaintained and the issue prefers a replacement. A flat scan also handles strings with millions of escapes.

## Results
174 KB: 5.9 s to 0.6 ms. Same output on 200,000 generated files, except whitespace and comments the old one left behind.

## Outcome
Merged on 2026-12-24.
