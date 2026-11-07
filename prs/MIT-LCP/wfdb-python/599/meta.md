# Fix record name and add write_dir in csv2ann

- **Repo:** MIT-LCP/wfdb-python (859★)
- **PR:** https://github.com/MIT-LCP/wfdb-python/pull/599
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-31
- **Closed/merged:** 2026-10-31
- **Issue:** MIT-LCP/wfdb-python#595
- **Diff:** +67 -11 in 4 files
- **Languages:** Python

## What

csv2ann derived a wrong record name for paths with dots and had no output directory option.

## How

Record name now os.path.splitext(os.path.basename(file_name))[0] as in csv_to_wfdb; adds write_dir argument (end of signature) passed to wrann; tests and docs.
