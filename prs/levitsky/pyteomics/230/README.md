# Use compiled regexes in parse() and Composition
levitsky/pyteomics · https://github.com/levitsky/pyteomics/pull/230 · performance · open · opened 2026-11-07

## What we did
pyteomics stored its parser regexes as strings and re-looked them up per residue in parse() and Composition. Compile the patterns once at module level and skip the regex entirely for bare one-letter residues. Test added for rejection of unknown residues/modifications. Changelog left to the maintainer, per repo norm.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
re's internal cache still costs a lookup and call per residue; precompiled patterns and a fast path for the overwhelmingly common one-letter case remove that without changing the grammar.

## Results
calculate_mass(sequence) 2.2x, Composition 2.2x, parse 4.2x, formula 1.5x; 9,510 outputs identical.

## Outcome
Open, awaiting review.
