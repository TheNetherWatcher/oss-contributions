# Fix split_dim_used, vectorize binary_unpacker, binarize legacy checkpoints at load
SamsungLabs/LittleBit · https://github.com/SamsungLabs/LittleBit/pull/27 · bug · merged · opened 2026-11-21

## What we did
Three small fixes in LittleBit quantization: split_dim_used read an unregistered attribute and always raised AttributeError, binary_unpacker looped over word columns in Python, and legacy-format checkpoints re-ran sign() on U/V on every forward call. split_dim_used reads the registered _split_dim_final buffer; binary_unpacker shifts the whole (rows, words, 1) tensor at once; load_quantized_model binarizes U/V (and U_R/V_R) once for legacy checkpoints and sets _binarized = True, same as the packed path.

## How we caught it
Self-filed: we found it while reading the code, opened issue #26 with a reproduction, then sent this PR against it.

## Why this fix
Each fix is independent and keeps outputs bit-identical, so the legacy-checkpoint path now matches what the packed path already does.

## Results
binary_unpacker 2-9x faster on typical layer shapes; legacy checkpoints 10-25x faster per layer at single-token decode (tables in issue #26). Packed round trip equal on random +-1 tensors incl. padding cases; forward output identical before and after binarizing; split_dim_used returns 88 / 32 instead of raising.

## Outcome
Merged on 2026-11-22.
