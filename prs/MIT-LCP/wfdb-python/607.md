# Pack format 16, 24 and 32 samples without per-byte arrays

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/607
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** MIT-LCP/wfdb-python#464
- **Diff:** +90 -58 in 3 files
- **Languages:** Python

## What

wr_dat_file packed formats 16/24/32 with ~4 bytes of memory per byte written plus a full signal copy.

## How

Converts signal to little-endian int16/int32 and views as bytes (dropping top byte for format 24); formats 80 and 212 compute offsets out of place so the upfront copy is removed; byte-exact tests added.

## Impact

Format 16: 331->25 ms and 1978->110 MiB; 24: 613->188 ms, 3021->385 MiB; 32: 840->56 ms, 3955->220 MiB (4h x 8ch at 500 Hz)
