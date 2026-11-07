# perf: sweep-line Timeline.co_iter and Timeline.segmentation (~26x faster DER on long files)
pyannote/pyannote-core · https://github.com/pyannote/pyannote-core/pull/116 · performance · open · 2026-10-31

## What we did
We replaced the quadratic scans in `Timeline.co_iter` and `Timeline.segmentation` with single-pass sweeps. `co_iter` keeps a sorted candidate list from `other` and drops segments that can no longer intersect a later one. `segmentation` tracks a running maximum end time. Output is unchanged: same pairs, same order.

## How we caught it
Self-sourced, through profiling and not through an issue. `co_iter` sits under `crop`, `get_overlap` and `Annotation.__mul__`, so under every `pyannote.metrics` computation. On a 4k-segment file, `DiarizationErrorRate` spent 92% of its time in `co_iter`, with about 70M `Segment.intersects` calls. We also noted the related older issue #14.

## Why this fix
The old loop re-scanned every segment of `other` that started before the current one ended, which is O(n*m). The sweep keeps the same stopping bound and only prunes what provably cannot match later. Benchmarks used synthetic diarization with 4 speakers and about 15% overlap: DER at 8,000 segments went from 14.8s to 0.58s, IER from 13.1s to 0.39s, and DER with `collar=0.5, skip_overlap=True` from 27.0s to 0.74s. Metric values were identical to the last digit. Correctness checks:
- New tests compare both methods against naive references on random timelines. These include ties, nested, touching and sub-`SEGMENT_PRECISION` segments.
- Differential fuzzing against the old code over 78k cases, including `set_precision`, zero-length and invalid segments, found no differences.
- A Lean 4 proof of equivalence is published in lean-perf-proofs.

## Outcome
Open. No reviews or comments yet.
