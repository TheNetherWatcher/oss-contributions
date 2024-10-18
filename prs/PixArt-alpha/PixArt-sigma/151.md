# Fixed error when calculating latents using VAE

- **Repo:** PixArt-alpha/PixArt-sigma (1944★)
- **PR:** https://github.com/PixArt-alpha/PixArt-sigma/pull/151
- **Type:** bug
- **Status:** closed-unmerged
- **Opened:** 2024-10-18
- **Closed/merged:** 2026-10-31
- **Issue:** -
- **Diff:** +1 -1 in 1 files
- **Languages:** Python

## What

LoRA training script fails because VAE input lacks a batch dimension.

## How

Adds an extra leading dimension to the image tensor before VAE encoding in train_pixart_lora_hf.py so shape is (B,C,H,W).
