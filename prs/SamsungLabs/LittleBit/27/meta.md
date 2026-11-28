# Fix split_dim_used, vectorize binary_unpacker, binarize legacy checkpoints at load

- **Repo:** SamsungLabs/LittleBit (745★)
- **PR:** https://github.com/SamsungLabs/LittleBit/pull/27
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-11-22
- **Issue:** SamsungLabs/LittleBit#26
- **Diff:** +14 -15 in 3 files
- **Languages:** Python

## What

Three small fixes in LittleBit quantization: split_dim_used read an unregistered attribute and always raised AttributeError, binary_unpacker looped over word columns in Python, and legacy-format checkpoints re-ran sign() on U/V on every forward call.

## How

split_dim_used reads the registered _split_dim_final buffer; binary_unpacker shifts the whole (rows, words, 1) tensor at once; load_quantized_model binarizes U/V (and U_R/V_R) once for legacy checkpoints and sets _binarized = True, same as the packed path.

## Impact

binary_unpacker 2-9x faster on typical layer shapes; legacy checkpoints 10-25x faster per layer at single-token decode (tables in issue #26). Packed round trip equal on random +-1 tensors incl. padding cases; forward output identical before and after binarizing; split_dim_used returns 88 / 32 instead of raising.
