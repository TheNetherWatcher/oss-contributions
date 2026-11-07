# Speed up decoding of annotation files in rdann
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/627 · performance · open · opened 2026-11-07

## What we did
rdann's decoder looped over the annotation byte array one numpy scalar at a time and built aux notes character by character with chr joins. Convert the bytes to a plain Python list once (.tolist()) and use int arithmetic in proc_ann_bytes and helpers; decode aux notes with bytes(...).decode('latin-1'). Towncrier changelog entry added. Also removes the numpy-2 OverflowError class from #493/#522.

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
numpy scalar indexing in a Python loop is far slower than plain ints, and uint8 scalar arithmetic is what overflowed under numpy 2; converting once fixes both. latin-1 decoding maps bytes 1:1, matching the old chr() behaviour exactly.

## Results
rdann end-to-end 1.8-2.6x (100.atr 4.1 -> 2.0 ms, 12726.wabp 16.5 -> 6.4 ms); identical fields on all sample annotation files.

## Outcome
Open, awaiting review.
