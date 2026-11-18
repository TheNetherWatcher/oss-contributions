# Fix CPU 4-bit dequantization for non-contiguous weight and absmax
bitsandbytes-foundation/bitsandbytes · https://github.com/bitsandbytes-foundation/bitsandbytes/pull/2149 · bug · open · opened 2026-11-18

## What we did
CPU dequantize_4bit passed packed weight and absmax to the native kernel without making them contiguous; the kernel reads flat arrays, so strided views (e.g. quantize_4bit out=/absmax= buffers) decoded wrong. Call .contiguous() on A and absmax at the CPU op boundary; contiguous inputs keep the no-copy path. 156 new stride/offset tests (96 fail on main), 1,000 seeded equivalence cases.

## How we caught it
Codex scout auditing packed-layout assumptions at the native-kernel boundary of the CPU backend (prompted by NF4 dequant / T-MAC papers); found by reading ops.py against cpu_ops.cpp flat-index loops.

## Why this fix
Same approach as the CUDA fix in #1859 and the 8-bit blockwise fix in #2140; normalizing at the op boundary covers native and fallback paths with one copy only when needed.

## Results
Seeded repro 490/512 wrong elements (max err 6.8) -> 0; contiguous timings unchanged.

## Outcome
Open, awaiting review. Issue #2148 filed first.
