# Improving performance of xan from -f=json

- **Repo:** medialab/xan (1.6k★)
- **PR:** https://github.com/medialab/xan/pull/1282
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-12-11
- **Closed/merged:** 2026-12-11
- **Issue:** -
- **Diff:** +71 -29 in 4 files
- **Languages:** Rust

## What

xan from -f=json serialized tape values without the AmortizedSerializer already used for parquet (d048226, related to #1235); floats after the sample also used Display while sampled rows used serde_json.

## How

New serialize_json_tape_value next to serialize_parquet_field, used in both the single-threaded and parallel paths. Rows after the sample now use the sampled number format; from_ndjson_numbers_after_sample covers it.

## Impact

1M-row ndjson, hyperfine, M4 Pro: mixed 506 -> 420 ms (17%), float-heavy 438 -> 357 ms (19%). Output change: the same column no longer shows 1.0 then 1, or 1e+21 then 1000000000000000000000. cargo test, clippy, fmt clean.
