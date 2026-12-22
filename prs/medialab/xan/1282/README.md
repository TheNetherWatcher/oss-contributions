# Improving performance of xan from -f=json
medialab/xan · https://github.com/medialab/xan/pull/1282 · performance · closed-unmerged · opened 2026-12-11

## What we did
xan from -f=json serialized tape values without the AmortizedSerializer already used for parquet (d048226, related to #1235); floats after the sample also used Display while sampled rows used serde_json. New serialize_json_tape_value next to serialize_parquet_field, used in both the single-threaded and parallel paths. Rows after the sample now use the sampled number format; from_ndjson_numbers_after_sample covers it.

## How we caught it
Follow-up to #1235 (json half; parquet was done in d048226).

## Why this fix
Reuses the existing serializer rather than a new one, and the format fix makes sampled and later rows consistent; maintainer offered the old formatting if preferred.

## Results
1M-row ndjson, hyperfine, M4 Pro: mixed 506 -> 420 ms (17%), float-heavy 438 -> 357 ms (19%). Output change: the same column no longer shows 1.0 then 1, or 1e+21 then 1000000000000000000000. cargo test, clippy, fmt clean.

## Outcome
Closed without merging on 2026-12-11.
