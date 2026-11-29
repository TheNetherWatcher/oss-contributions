# PPL eval: honor --batch_size, skip logits copy, sum token losses in fp32

- **Repo:** SamsungLabs/LittleBit (1181★)
- **PR:** https://github.com/SamsungLabs/LittleBit/pull/29
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-29
- **Closed/merged:** 2026-12-03
- **Issue:** -
- **Diff:** +10 -11 in 1 file
- **Languages:** Python

## What

The PPL loop ignored --batch_size, copied the full logits tensor each step, and summed bf16 per-chunk means, under-reporting PPL.

## How

Batch chunks, shift labels instead of logits, reduction='none' with an fp32 sum.

## Impact

Matches fp32 reference within 0.003% on CUDA; fixes ~0.4% low PPL on MPS; speed and memory unchanged.
