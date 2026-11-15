# Speed up StopStringCriteria init and fix its cache never hitting
huggingface/transformers · https://github.com/huggingface/transformers/pull/50780 · performance · open · opened 2026-11-15

## What we did
StopStringCriteria's LRU cache keyed on tuple(get_vocab()) order, but fast tokenizers return the vocab in a different order each call, so the cache never hit and every generate(stop_strings=...) redid the full vocab preprocessing; the matching function also sliced and compared at every offset. Sort the vocab before building the cache key, and use str.find to jump to offsets whose boundary character matches before running the same check. Matching output identical on ~330k token/stop pairs; new test proves cache reuse with a reordered vocab.

## How we caught it
Codex scout looking at constrained-decoding precompute costs (XGrammar-inspired) benchmarked repeat calls and noticed zero cache hits; confirmed the get_vocab ordering bug by hand.

## Why this fix
Canonical ordering fixes the cache without changing its identity semantics, and the find-based skip removes most Python-level work on cold calls.

## Results
Qwen2.5, 7 stop strings: 1340 -> 415 ms first call, 1237 -> 75 ms repeat (first 1.6-3.2x, repeat 4.9-20x).

## Outcome
Open, awaiting review.
