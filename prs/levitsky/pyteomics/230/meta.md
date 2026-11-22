# Use compiled regexes in parse() and Composition

- **Repo:** levitsky/pyteomics (164★)
- **PR:** https://github.com/levitsky/pyteomics/pull/230
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-11-16
- **Issue:** -
- **Diff:** +30 -16 in 3 files
- **Languages:** Python

## What

pyteomics stored its parser regexes as strings and re-looked them up per residue in parse() and Composition.

## How

Compile the patterns once at module level and skip the regex entirely for bare one-letter residues. Test added for rejection of unknown residues/modifications. Changelog left to the maintainer, per repo norm.

## Impact

calculate_mass(sequence) 2.2x, Composition 2.2x, parse 4.2x, formula 1.5x; 9,510 outputs identical.
