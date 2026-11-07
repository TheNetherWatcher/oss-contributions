# [X86] Use VNNI kernels for DA8W4 linear on AVX512-VNNI CPUs without AMX (30-170x)

- **Repo:** pytorch/ao (3023★)
- **PR:** https://github.com/pytorch/ao/pull/5045
- **Type:** performance
- **Status:** open
- **Opened:** 2026-10-31
- **Closed/merged:** -
- **Issue:** pytorch/ao#4243
- **Diff:** +194 -4 in 2 files
- **Languages:** C++,Python

## What

da8w4_linear_cpu ran a scalar fallback on AVX512-VNNI CPUs without AMX.

## How

Prepacks weight in VNNI4 layout when AVX512_VNNI is available and adds vpdpbusd micro-kernels (M<=4 small-M kernel; M>4 unpacked weight blocks with 8-row tiles, int8 xor 0x80 with compensation); bitwise identical output, new test.

## Impact

44x-157x faster on AMD EPYC 9V45 (e.g. M=256,N=K=4096: 988 ms -> 6.45 ms); 32x-176x on EPYC 9V74
