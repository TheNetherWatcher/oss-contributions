# Skip added-token trie scan when no token can match
huggingface/transformers · https://github.com/huggingface/transformers/pull/50781 · performance · open · opened 2026-11-15

## What we did
Trie.split walked every character and built a set per step on every Python-backend tokenizer call, even when no added token could match (all start with '<' and the text has none). Early return for an empty trie, or a single-root trie whose root character isn't in the text (one C-level `in` check); otherwise the old matcher runs unchanged. Matched old output on 20k random cases and 180 full tokenizer calls.

## How we caught it
Codex scout following the HF 'Tokenmaxxing BERT' no-op-detection idea through the Python tokenizer path; real-world reach checked on opus-mt Marian models before opening.

## Why this fix
Most Python-backend tokenizers have a single '<' trie root, so a native containment check proves no match without touching the matcher.

## Results
MarianTokenizer (opus-mt) 32x1000 chars 5.05 -> 2.29 ms (2.2x); ByT5 1.5-1.9x; SigLIP ~1.4x.

## Outcome
Open, awaiting review.
