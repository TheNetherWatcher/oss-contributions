# Speed up edit_distance with bit-parallel Levenshtein
nltk/nltk · https://github.com/nltk/nltk/pull/4017 · performance · open · 2026-11-04

## What we did
`edit_distance` filled a full (n+1) x (m+1) table and called `_edit_dist_step` per cell. For the default settings (`substitution_cost=1`, `transpositions=False`) it now uses Myers' bit-parallel algorithm (Hyyrö's formulation) on plain Python ints, so there are no new dependencies. Anything the bit masks can't handle falls back to the existing DP unchanged: unhashable tokens (still raise `TypeError`), tokens not equal to themselves such as NaN, and an empty `s1`. `transpositions=True`, other substitution costs and `edit_distance_align` are untouched.

## How we caught it
Self-sourced. No issue is linked. It came from a scouting pass for hot paths in widely used libraries, where the cell-by-cell DP stood out. Our notes record that a maintainer had earlier rejected a compiled dependency for this (#3233), so a pure-Python approach was chosen.

## Why this fix
A pure-Python algorithmic change gets large speedups without breaking the no-dependency stance, and routing every non-representable case back to the old code keeps behaviour and errors identical. PR benchmarks (Python 3.12, M4 Pro) show 7.6x at 8 chars, 20x at 50, 115x at 300 and 263x at 1000. A scan of 3,000 words is 7.7x faster and 100-token sentence pairs 38x faster. Outputs matched on 20,000 random string and token-list pairs. New tests in `test_distance.py` do a randomized comparison with the DP around 64-bit boundaries, and cover Unicode, mixed `1`/`1.0`/`True`, custom `__eq__`/`__hash__`, NaN and unhashable tokens (92 tests pass). A Lean 4 proof, linked from the PR, shows the loop equals the DP value for every non-empty `s1`.

## Outcome
Open. No reviews or maintainer comments yet.
