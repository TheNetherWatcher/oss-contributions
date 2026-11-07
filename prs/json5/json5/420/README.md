# perf: return plain strings directly in stringify
json5/json5 · https://github.com/json5/json5/pull/420 · performance · open · opened 2026-11-07

## What we did
json5.stringify's quoteString walked every string character by character even when nothing needed escaping. A single regex test first; if the string has no characters needing escapes, it returns the quoted string directly (same quote-choice logic). CHANGELOG entry added, coverage stays 100%.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
Most real strings need no escaping, and a regex test runs in native code; falling back to the existing loop for the rest keeps every escaping rule untouched.

## Results
Repo benchmark: stringify small 1.93x, large 1.49x; text-heavy catalog 4.1x. 1.8M fuzz cases identical.

## Outcome
Open, awaiting review.
