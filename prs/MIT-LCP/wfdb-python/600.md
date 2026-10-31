# Fix parameter handling in csv_to_wfdb

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/600
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** MIT-LCP/wfdb-python#592, #593, #594
- **Diff:** +282 -303 in 3 files
- **Languages:** Python

## What

csv_to_wfdb ignored many parameters (dat_file_name, counter_freq, skew, etc.), had wrong defaults/broadcasting and a misleading docstring.

## How

Builds one Record in both modes (wrsamp when writing, returned when record_only); adds _per_channel helper for scalar broadcasting, applies defaults only for None, computes init_value/checksum from samples, deprecates samps_per_frame/init_value/checksum; docstring fixed; default output byte-identical.
