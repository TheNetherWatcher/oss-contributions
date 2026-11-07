# perf: avoid quadratic placeholder handling in SentenceTokenizer
NaturalNode/natural · https://github.com/NaturalNode/natural/pull/799 · performance · open · opened 2026-11-07

## What we did
natural's SentenceTokenizer rebuilt a RegExp for every placeholder on every sentence, so tokenising grew with sentences x placeholders. Two module-level regexes and a single replace pass with a map-lookup callback replace the per-placeholder loops in splitOnPlaceholders/revertReplacements/revertDelimiters. Also fixes a '$&' in URLs being mangled by string-replacement patterns (test added).

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
The cost was algorithmic, not constant-factor, so the fix removes the nested loop rather than micro-tuning it. Using a replace callback instead of replacement strings is also what fixes the '$&' bug for free.

## Results
10 sentences 2.6x; 200 sentences (25 KB) 28 -> 1.2 ms (~24x); 1000 sentences (123 KB) 680 -> 6 ms (~112x). 80k-input differential identical.

## Outcome
Open, awaiting review.
