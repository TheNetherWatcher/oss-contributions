# Fix parameter handling in csv_to_wfdb
wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/600 · bug fix · merged · 2026-10-31

## What we did
We reworked `csv_to_wfdb` so it builds one `Record` in both modes. With `record_only=False` it writes that record with `wrsamp`. With `record_only=True` it returns it. Parameters that used to be silently ignored (`dat_file_name`, `counter_freq`, `base_counter`, `skew`, `byte_offset`, `adc_res`, `adc_zero`, `block_size`) now reach the header. A `_per_channel` helper broadcasts scalars, including NumPy scalars, to all channels. Defaults apply only when an argument is `None`, so an explicit `0` is kept. `samps_per_frame`, `init_value` and `checksum` are now computed from the samples and ignored if passed. We also corrected the docstring.

## How we caught it
Not self-sourced. Maintainer tompollard filed #592, #593 and #594 while reviewing #591. They list the ignored parameters, the `type(x) is int` broadcasting and `if not x:` default bugs, and the wrong docstring text.

## Why this fix
#592 suggested building a single record, which removes the drift between the two code paths. Parameters derivable from the samples were deprecated rather than honoured, because honouring them could write inconsistent headers. With default arguments, `100.hea` and `100.dat` from `sample-data/100.csv` are byte-identical to `main`. The PR notes that `record_only=True` output changes. `adc_res` now defaults to the resolution of `fmt`, 16 instead of 12. `init_value` is rounded, not truncated. `checksum` is over the digital samples. We added seven tests.

Review feedback shaped the result. `_per_channel` now rejects `bool` with a `TypeError`, since `True` passed as a number wrote `True(0)/mV` into the header. The ignored-argument warning became a `FutureWarning` because `DeprecationWarning` is hidden when called from library code. We also added a missing-values test and a clear error for a CSV with no rows.

## Outcome
Merged after review and a rebase over #599. The maintainer noted it also fixes CSVs with missing values, which crashed on `main`.
