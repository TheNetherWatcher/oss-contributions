# Fold scale vectors into the binary factors at inference load (up to 4.3x per layer on CUDA)

- **Repo:** SamsungLabs/LittleBit (1181★)
- **PR:** https://github.com/SamsungLabs/LittleBit/pull/28
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-29
- **Closed/merged:** 2026-12-03
- **Issue:** -
- **Diff:** +82 -12 in 4 files
- **Languages:** Python

## What

After load, LittleBitLinear still applied six scale vectors one by one: 4 matmuls and ~6 elementwise ops per residual layer.

## How

fold_for_inference() builds W_in/W_out once in fp32 (main + residual stacked), so a layer is 2 matmuls; packed save stays byte-identical; sign via torch.where on cached ±1.

## Impact

CUDA bf16 2-4.3x per layer, MPS 1.2-3.3x; memory unchanged.
