# Filter negligible probabilities before sorting in top-p sampling
huggingface/candle · https://github.com/huggingface/candle/pull/4121 · performance · open · opened 2026-11-15

## What we did
LogitsProcessor::sample_topp sorted the full vocabulary (150k entries) every token even though top-p keeps only a few hundred. Indices below (1-p)/N are dropped before the stable sort when N>1024; if the kept mass reaches p the dropped probs are zeroed (as the cutoff would), otherwise it falls back to the full sort, so tokens are identical for the same seed. Checked on 55k sample_f calls against the old code.

## How we caught it
Codex scout surveyed recent sampling papers (Qrita 2026, FlashInfer sorting-free sampling) and mapped prefilter-before-sort to candle's CPU sampler; issue #2147 already flagged the sort.

## Why this fix
A deterministic threshold with an exact-mass check keeps the output bit-identical while avoiding the O(V log V) sort in the common peaked case.

## Results
Full sample() on real Qwen2.5 logits 2943 -> 421 us/token (7x); flat distributions 5-12% slower.

## Outcome
Open, awaiting review.
