# perf: sweep-line Timeline.co_iter and Timeline.segmentation (~26x faster DER on long files)

- **Repo:** pyannote/pyannote-core (126★)
- **PR:** https://github.com/pyannote/pyannote-core/pull/116
- **Type:** performance
- **Status:** open
- **Opened:** 2026-10-31
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +140 -4 in 2 files
- **Languages:** Python

## What

Timeline.co_iter and Timeline.segmentation were O(n*m), dominating pyannote.metrics runs.

## How

Replaces both with single-pass sweeps (sorted candidate list for co_iter; running max end time for segmentation); output identical; tests vs naive reference and fuzzing.

## Impact

DER 14.8s to 0.58s at 8k segments (~26x); 27.0s to 0.74s with collar/skip_overlap
