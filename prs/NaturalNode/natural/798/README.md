# Speed up LevenshteinDistance and spellcheck corrections
NaturalNode/natural · https://github.com/NaturalNode/natural/pull/798 · performance · open · 2026-11-04

## What we did
We removed bookkeeping that did not affect results. For Levenshtein, the plain path (no `search`, no `damerau`) now uses two rows of numbers instead of a full matrix of per-cell objects. For spellcheck, `edits()` dedups with a `Set` instead of `filter` + `indexOf`, and the edit helper uses `push` instead of `concat`. Outputs, including correction order, are unchanged.

## How we caught it
Self-sourced, from a hot-path perf review of the library. Our notes list `levenshtein_distance.js` and `spellcheck` as candidates, and the repo has no AI or DCO rules. No issue was filed.

## Why this fix
Only the final cost is returned, so the backtrace matrix was wasted work. Search mode, Damerau variants, non-string inputs and non-numeric costs still use the original code, which keeps behaviour identical. A `Set` keeps first-occurrence order, so dedup order matches. Measured on Node 24 (M4 Pro) with 4,000 dictionary words:
- Levenshtein: 6.0x at 6 chars, 13.5x at 20, 17.0x at 100, 30.1x at 500.
- `getCorrections`: 2.4x at distance 1, 4.9x at distance 2.

Outputs were checked equal on 5,000 random pairs, including negative and fractional costs. New specs include a randomized check against a full-matrix reference (with surrogate pairs), edge cases and order/dedup checks. `npm test` ran 904 specs with 0 failures. A Lean 4 proof of output equivalence is linked.

## Outcome
Open. No reviews or comments yet.
