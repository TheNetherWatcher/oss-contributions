# Speed up coverage_mask with str.find and a difference array
levitsky/pyteomics · https://github.com/levitsky/pyteomics/pull/229 · performance · merged · 2026-11-04 (opened 2026-11-01)

## What we did
We rewrote `parser.coverage_mask` to find peptide occurrences with `str.find` and build the mask from a difference array and a running sum. On a random 35,000-residue protein, 2,000 peptides went from 0.42 s to 0.023 s, and 4,606 peptides from 0.98 s to 0.054 s. `coverage()` calls it, so it is faster too. The output and dtype are unchanged.

## How we caught it
Self-sourced, from a performance pass over the library. Not recorded beyond that. From the code, each peptide was located with `re.finditer(f'(?={peptide})', ...)`, and a lookahead pattern cannot use the regex engine's literal prefix search.

## Why this fix
Repeated `find(peptide, i + 1)` gives the same overlapping matches as the lookahead. Recording +1 at a start and -1 at an end replaces the per-occurrence slice additions. Empty peptides are skipped, since they matched everywhere but added nothing. We added tests for overlapping and repeated occurrences, empty and missing peptides, and an empty protein. We also compared 200,000 random cases on 2-, 3- and 20-letter alphabets against the old code, with identical masks and dtype, and wrote a Lean proof of equivalence. One documented difference remains: peptides with regex metacharacters were matched as patterns before and are matched literally now. Peptides are documented as plain one-letter sequences.

## Outcome
Merged on 2026-11-04 with no review comments recorded.
