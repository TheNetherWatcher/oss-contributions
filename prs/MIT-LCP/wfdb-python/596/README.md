# Speed up XQRS backsearch
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/596 · performance fix · merged · 2026-10-31

## What we did
Made `XQRS` backsearch remember the last peak it checked and start the next backsearch after it, so rejected peaks in a long QRS-free stretch are no longer rescanned at every new peak. We added a test and a changelog entry.

## How we caught it
Self-sourced from the open slowdown report #352 (records with a long bad section taking hours). Reading `_backsearch`, we saw that when it finds nothing, `last_qrs_peak_num` stays put, so each later peak rescans the same range plus one more, which is quadratic.

## Why this fix
It targets the root cause. A peak's backsearch result depends only on `qrs_thr`, `last_qrs_ind` and the signal, which change only in `_update_qrs`, and that always advances `last_qrs_peak_num`. Skipped peaks would have been rejected again, so detector state is identical. We checked this on 300 random old-vs-new cases (identical outputs and running parameters) and wrote a Lean proof of the argument (modelled abstractly). A new test inserts a noise gap into record 100, asserts no peak is checked twice, and fails on the old code.

## Outcome
Merged the same day. On record 100 with an inserted noise gap, we measured 10 min: 1.7 s to 0.4 s, and 40 min: 23.4 s to 1.3 s. The reviewer (tompollard) reproduced it (40 min: 28.2 s to 1.6 s). He raised follow-up #597 asking for a comment documenting two code assumptions the skip relies on. The PR says "Fixes the slowdown in #352", and it did not auto-close the issue.
