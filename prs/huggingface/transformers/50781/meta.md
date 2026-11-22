# Skip added-token trie scan when no token can match

- **Repo:** huggingface/transformers (168993★)
- **PR:** https://github.com/huggingface/transformers/pull/50781
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-15
- **Closed/merged:** 2026-11-18
- **Issue:** -
- **Diff:** +15 -0 in 2 files
- **Languages:** Python

## What

Trie.split walked every character and built a set per step on every Python-backend tokenizer call, even when no added token could match (all start with '<' and the text has none).

## How

Early return for an empty trie, or a single-root trie whose root character isn't in the text (one C-level `in` check); otherwise the old matcher runs unchanged. Matched old output on 20k random cases and 180 full tokenizer calls.

## Impact

MarianTokenizer (opus-mt) 32x1000 chars 5.05 -> 2.29 ms (2.2x); ByT5 1.5-1.9x; SigLIP ~1.4x.
