# [CPU] Speed up sub-byte DequantizeLinear (int4/uint4/int2/uint2)
microsoft/onnxruntime · https://github.com/microsoft/onnxruntime/pull/33784 · performance · open · opened 2026-10-31

## What we did
The CPU DequantizeLinear for Int4x2/UInt4x2/Int2x4/UInt2x4 was a single-threaded per-element loop calling `GetElem()` on input and zero point. We kept the same per-element math and restructured the loops: unpack 512 elements at a time into an int8 buffer with a vectorizable loop, then dequantize it. We also split the output into disjoint chunks on the op thread pool and track row/block position with counters for short rows. Output is bit-identical.

## How we caught it
Self-sourced, from reading the kernel (including a TODO about threading) and looking for slow scalar paths. Not recorded in more detail.

## Why this fix
The float expression is unchanged, so results cannot drift. The PR reports speedups on a 4096x4096 tensor of 4-12x single-threaded on GCC and 1.6-4.6x on MSVC, with more from threads; very short rows gain little single-threaded. Tests compare every code path with a scalar reference at zero tolerance (`SubByteMatchesReference_*`); old vs new matched on 3000 random shapes across GCC, Clang and MSVC. A hand-modelled Lean proof is linked, with the caveat that tests are what tie it to the real code. Review feedback shaped the result: a maintainer asked for `lintrunner -a`, and Copilot review led to reusing zero points within a block, a 32-bit block-count overflow fix, and splitting oversized blocks for threading. We declined to save and restore the denormal mode per shard, since ORT sets it per process and thread pool and that is better handled there.

## Outcome
Open at the time of writing; no maintainer approval recorded yet.
