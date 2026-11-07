# perf: avoid quadratic placeholder handling in SentenceTokenizer

- **Repo:** NaturalNode/natural (10882★)
- **PR:** https://github.com/NaturalNode/natural/pull/799
- **Type:** performance
- **Status:** open
- **Opened:** 2026-11-07
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +24 -22 in 2 files
- **Languages:** JavaScript,TypeScript

## What

natural's SentenceTokenizer rebuilt a RegExp for every placeholder on every sentence, so tokenising grew with sentences x placeholders.

## How

Two module-level regexes and a single replace pass with a map-lookup callback replace the per-placeholder loops in splitOnPlaceholders/revertReplacements/revertDelimiters. Also fixes a '$&' in URLs being mangled by string-replacement patterns (test added).

## Impact

10 sentences 2.6x; 200 sentences (25 KB) 28 -> 1.2 ms (~24x); 1000 sentences (123 KB) 680 -> 6 ms (~112x). 80k-input differential identical.
