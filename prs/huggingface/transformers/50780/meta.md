# Speed up StopStringCriteria init and fix its cache never hitting

- **Repo:** huggingface/transformers (168993★)
- **PR:** https://github.com/huggingface/transformers/pull/50780
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-15
- **Closed/merged:** 2026-11-16
- **Issue:** -
- **Diff:** +59 -13 in 2 files
- **Languages:** Python

## What

StopStringCriteria's LRU cache keyed on tuple(get_vocab()) order, but fast tokenizers return the vocab in a different order each call, so the cache never hit and every generate(stop_strings=...) redid the full vocab preprocessing; the matching function also sliced and compared at every offset.

## How

Sort the vocab before building the cache key, and use str.find to jump to offsets whose boundary character matches before running the same check. Matching output identical on ~330k token/stop pairs; new test proves cache reuse with a reordered vocab.

## Impact

Qwen2.5, 7 stop strings: 1340 -> 415 ms first call, 1237 -> 75 ms repeat (first 1.6-3.2x, repeat 4.9-20x).
