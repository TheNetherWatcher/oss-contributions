# [CPU] Speed up sub-byte DequantizeLinear (int4/uint4/int2/uint2)

- **Repo:** microsoft/onnxruntime (22257★)
- **PR:** https://github.com/microsoft/onnxruntime/pull/33784
- **Type:** performance
- **Status:** open
- **Opened:** 2026-10-31
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +406 -57 in 2 files
- **Languages:** C++

## What

CPU DequantizeLinear for int4/uint4/int2/uint2 was a single-threaded per-element loop using GetElem.

## How

Unpacks 512 elements at a time into an int8 buffer with a vectorizable loop, runs dequant over it, splits output into chunks on the op thread pool (TryParallelFor), and tracks row/block position by counters; bit-identical output; tests vs scalar reference.

## Impact

4096x4096: 4-12x (1 thread) / 7-21x (4 threads) on EPYC 7763 GCC15; 2-8x/4-14x Clang; 3-7x/10-23x Neoverse-N2; 1.6-4.6x/3-9x MSVC; 6-12x/16-35x on M4 Pro
