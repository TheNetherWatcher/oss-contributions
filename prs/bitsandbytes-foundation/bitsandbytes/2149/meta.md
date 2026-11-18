# Fix CPU 4-bit dequantization for non-contiguous weight and absmax

- **Repo:** bitsandbytes-foundation/bitsandbytes (8543★)
- **PR:** https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2149
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-18
- **Closed/merged:** -
- **Issue:** https://github.com/bitsandbytes-foundation/bitsandbytes/issues/2148
- **Diff:** +73 -0 in 2 files
- **Languages:** Python

## What

CPU dequantize_4bit passed packed weight and absmax to the native kernel without making them contiguous; the kernel reads flat arrays, so strided views (e.g. quantize_4bit out=/absmax= buffers) decoded wrong.

## How

Call .contiguous() on A and absmax at the CPU op boundary; contiguous inputs keep the no-copy path. 156 new stride/offset tests (96 fail on main), 1,000 seeded equivalence cases.

## Impact

Seeded repro 490/512 wrong elements (max err 6.8) -> 0; contiguous timings unchanged.
