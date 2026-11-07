# Fixed error when calculating latents using VAE
PixArt-alpha/PixArt-sigma · https://github.com/PixArt-alpha/PixArt-sigma/pull/151 · bug fix · closed-unmerged (closed by us as stale) · opened 2024-10-18

## What we did
We changed one line in the LoRA training script (`train_scripts/train_pixart_lora_hf.py`). It now adds a batch dimension to the pixel tensor with `unsqueeze(0)` before calling `vae.encode`. That should stop the VAE failing on a 3-D input during latent computation.

## How we caught it
Not recorded as an issue or repro. From the PR text, we hit a shape error when running the training script. The VAE expects `(batch, channels, height, width)` and the script was passing `(channels, height, width)`. The PR body says the fix mirrors how the LoRA training script already does it.

## Why this fix
It is a minimal fix at the failing call site. We did not record any alternatives, such as fixing the collate function or dataloader batching. From the diff alone, an `unsqueeze` at the call is the smallest change. We recorded no tests or benchmarks. There was no review or maintainer feedback.

## Outcome
Never reviewed or merged. No maintainer responded. We closed it on 2026-10-31 with the comment "Closing this as it has gone stale."
