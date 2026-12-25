# perf(jsonminify): replace jsonminify with a linear-time minifier

- **Repo:** srod/node-minify (521★)
- **PR:** https://github.com/srod/node-minify/pull/3027
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-12-24
- **Closed/merged:** 2026-12-24
- **Issue:** #3011
- **Diff:** +107 -56 in 8 files
- **Languages:** TypeScript

## What

jsonminify searched all the text before every quote, so minifying took quadratic time.

## How

Own small minifier that reads the text once; drops the jsonminify dependency.

## Impact

174 KB: 5.9 s to 0.6 ms. Same output on 200,000 generated files, except whitespace and comments the old one left behind.
