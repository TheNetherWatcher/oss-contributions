# Fold scale vectors into the binary factors at inference load (up to 4.3x per layer on CUDA)
SamsungLabs/LittleBit · https://github.com/SamsungLabs/LittleBit/pull/28 · performance · merged · opened 2026-11-29

## What we did
fold_for_inference() builds W_in/W_out once in fp32 (main + residual stacked), so a layer is 2 matmuls; packed save stays byte-identical; sign via torch.where on cached ±1.

## How we caught it
Profiled the inference path after #27 and saw the ±1 factors already dense in memory while scales were still applied per call.

## Why this fix
The factorisation W = diag(u1)·U·diag(u2·v1)·V·diag(v2) folds exactly, so precomputing it at load costs nothing at runtime and keeps the on-disk format.

## Results
RTX 4090 (RunPod) and Apple MPS microbenchmarks per LittleBitLinear across token counts; fp16 left on the old overflow-safe path.

## Outcome
Merged on 2026-12-03.
