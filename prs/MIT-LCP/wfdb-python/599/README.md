# Fix record name and add write_dir in csv2ann
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/599 · bug fix + feature · merged · 2026-10-31

## What we did
`csv2ann` now takes the record name from the CSV file name without directory and extension (`os.path.splitext(os.path.basename(...))`), the same as `csv_to_wfdb`. We added a `write_dir` argument (default: current directory), placed last in the signature so positional calls still work. We added tests (time onsets, sample onsets without a header, paths with dots) and listed `csv2ann` in the API docs.

## How we caught it
Issue #595, filed by maintainer Tom Pollard while he reviewed another PR. It named the problems: `file_name.split(".")[0]` turns `./x.csv` into an empty name and `data/v1.2/x.csv` into `data/v1`; there was no `write_dir`; no tests; no docs entry.

## Why this fix
`splitext`/`basename` fixes the root cause (naive splitting on dots) and matches `csv_to_wfdb`, which the issue said should write to the same place. The PR flagged one behaviour change (the file is no longer written next to the CSV) and offered `write_dir=None` as an alternative. The maintainer chose to keep the new behaviour: writing next to the CSV never worked for paths with a directory, because `wrann` rejects record names containing "/". He asked for a changelog entry, which we added. The two tests that exercise the fix fail on `main`.

## Outcome
Merged the same day (2026-10-31) after the changelog update.
