# PPL eval: honor --batch_size, skip logits copy, sum token losses in fp32
SamsungLabs/LittleBit · https://github.com/SamsungLabs/LittleBit/pull/29 · bug · merged · opened 2026-11-29

## What we did
Batch chunks, shift labels instead of logits, reduction='none' with an fp32 sum.

## How we caught it
PPL numbers on MPS disagreed with an fp32 cross-entropy reference while benchmarking #28.

## Why this fix
Summing per-token losses in fp32 is the standard exact formulation, and shifting labels avoids the copy for free.

## Results
Qwen3-0.6B wikitext2 on RTX 4090 and MPS, compared against an fp32 reference.

## Outcome
Merged on 2026-12-03.
