# Document and test what the XQRS backsearch skip relies on
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/598 · test and documentation hardening · merged · 2026-10-31

## What we did
We added a comment above the backsearch skip in `XQRS._backsearch` that names what its correctness depends on. We also added `test_xqrs_backsearch_skip_assumptions`, which checks those two properties after every update. The properties are that a noise update does not change the backsearch inputs, and that `_update_qrs` moves `last_qrs_peak_num` to the current peak. Behaviour is unchanged.

## How we caught it
Issue #597, filed by maintainer Tom Pollard while reviewing our earlier PR #596. He noted the skip was safe only because of those two properties and that a future change could break it with no test noticing. He supplied the comment text.

## Why this fix
A comment alone would not stop a regression, so the test checks the properties directly. We first tried comparing the skip against a full rescan, but it still passed when we broke either property, because the data never reached the cases where they matter. The direct test uses record 100 with a 2-minute low-amplitude gap followed by scaled-down beats, so backsearch finds real QRS complexes. It fails if `_update_noise` recalculates `qrs_thr`, and fails if `_update_qrs` sets `last_qrs_peak_num = peak_num`. After the review, the noise check compares `(qrs_thr, last_qrs_ind)` instead of `qrs_thr` alone, to cover the comment fully.

## Outcome
Merged within an hour of opening. Tom Pollard approved, saying checking the two assumptions directly made sense.
