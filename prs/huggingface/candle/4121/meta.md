# Filter negligible probabilities before sorting in top-p sampling

- **Repo:** huggingface/candle (21324★)
- **PR:** https://github.com/huggingface/candle/pull/4121
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-15
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +98 -1 in 2 files
- **Languages:** Rust

## What

LogitsProcessor::sample_topp sorted the full vocabulary (150k entries) every token even though top-p keeps only a few hundred.

## How

Indices below (1-p)/N are dropped before the stable sort when N>1024; if the kept mass reaches p the dropped probs are zeroed (as the cutoff would), otherwise it falls back to the full sort, so tokens are identical for the same seed. Checked on 55k sample_f calls against the old code.

## Impact

Full sample() on real Qwen2.5 logits 2943 -> 421 us/token (7x); flat distributions 5-12% slower.
