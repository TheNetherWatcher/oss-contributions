# [X86] Use VNNI kernels for DA8W4 linear on AVX512-VNNI CPUs without AMX (30-170x)
pytorch/ao · https://github.com/pytorch/ao/pull/5045 · performance · open (CLA check being re-run) · opened 2026-10-31

## What we did
On x86 CPUs with AVX512-VNNI but no AMX (Ice Lake, Cascade Lake, AMD Zen 4/5), `da8w4_linear_cpu` prepacked weights in the plain layout and ran a scalar fallback loop. We now prepack in VNNI4 layout whenever AVX512-VNNI is available. Without AMX we use `vpdpbusd` micro-kernels instead. For M<=4 that is the existing small-M kernel. For larger M we unpack the weight block once and run 8-row tiles. Symmetric int8 activations are fed as `a ^ 0x80` with `128 * compensation` subtracted. AMX and non-VNNI builds are unchanged.

## How we caught it
Issue #4243 was filed by someone else (aadwived). It reported no packed-kernel ops for DA8W4 on x86 CPUs, and a maintainer said contributions were welcome. Our notes say we ranked it as the top int8 pick. We confirmed the scalar fallback from the code and measured it.

## Why this fix
The kernel was only optimized for AMX, so the fix targets the missing platform instead of adding a separate op. Outputs are bitwise identical to the scalar path across 268 shape, bias and activation combinations. Timings on an AMD EPYC 9V45 (no AMX, 2 threads) went from 4 to 1500 ms down to 0.09 to 10 ms, about 44x to 157x. We added `test_da8w4_linear_op_matches_reference`, which compares against a float64 reference for many M values covering all row-tail paths. The existing 58 tests pass. The integer identities behind the trick are machine-checked in Lean 4 (linked in the PR). Not measured: Ice Lake hardware. The PR asks for numbers there.

## Outcome
Open. The only recorded activity is the CLA bot. We signed the CLA and asked for the check to be re-run. No maintainer review yet.
