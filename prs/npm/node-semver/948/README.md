# fix: parse each version once in sort and rsort
npm/node-semver · https://github.com/npm/node-semver/pull/948 · performance · open · opened 2026-11-06

## What we did
`sort` and `rsort` use `compareBuild`, which builds two `SemVer` objects on every call. That repeats the regex parse about 2·n·log n times. We added a small per-call `Map` from each list element to its parsed `SemVer`, so each element is parsed once. Output, stability, in-place mutation and thrown errors stay identical.

## How we caught it
Self-sourced, from reading the code, which was prompted by a maintainer invitation. In issue #814 (by someone else, about general perf ideas), maintainer wraithgar wrote that perf improvements should come as PRs and could cite the issue. Our notes list sort/rsort parse-once as a candidate with a 6-10x gain.

## Why this fix
A per-call cache is local, so it adds no global state or API change, and the comparator keeps its order of calls. This matters because the edge cases depend on it. One-element lists aren't validated, `undefined` goes last, and with several invalid versions the error names the same one. The PR reports these benchmarks (Node 24, ms per call):
- n=50: 0.071 down to 0.013.
- n=500: 1.239 down to 0.170.
- n=5000: 18.3 down to 3.1.

We compared old and new `sort` and `rsort` on 120k random lists, mixing prefixed, padded, invalid and `SemVer` inputs and many option values. They returned the same references in the same order and threw the same errors. We added tests for in-place return, stability, `SemVer` instances and `loose`. `npm test` passed with 100% coverage.

## Outcome
Open. The only feedback so far is an automated Copilot review recommending approval, with no issues found. No maintainer response yet.
