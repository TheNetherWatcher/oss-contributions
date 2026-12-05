# Speed up unparse by skipping the quote escape and merging the quoting scans
mholt/PapaParse · https://github.com/mholt/PapaParse/pull/1217 · performance · open · opened 2026-12-05

## What we did
Escape only when the field has the quote char; one regex built per call replaces the five indexOf scans.

## How we caught it
Self-sourced profiling of Papa.unparse on 100k-row inputs.

## Why this fix
A field with a quote is always quoted, so checking the unescaped string gives the same answer.

## Results
Median of 15 runs, Node 24.12, M4 Pro; 200k random old-vs-new inputs identical; new '.' delimiter test.

## Outcome
Open, awaiting review.
