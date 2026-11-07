# Reject aux notes that can't be written in wrann
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/605 · bug fix (input validation) · merged · 2026-10-31

## What we did
`wrann` now raises a `ValueError` before writing anything if an aux note is longer than 255 characters or has characters outside Latin-1. The byte encoder now writes `value.encode("latin-1")` and takes the length from the encoded bytes. Valid notes produce the same output as before. The docstring and changelog now state the limits.

## How we caught it
Not tied to an issue (self-sourced). The PR shows a repro: a 256-character note wrapped the length byte, so reading back gave 130 annotations instead of 2. A note containing the euro sign came back as a different character. The cause is a cast to `uint8`, which wraps silently.

## Why this fix
The WFDB format stores the note length in one byte, and `rdann` decodes each byte as Latin-1. Those two facts define which notes can round-trip. Failing early with a clear error is better than silently corrupting the file, and truncating or replacing characters would hide data loss. Tests cover a 255-character round trip, Latin-1 characters, and both invalid cases raising without creating a file. The invalid-note tests fail on `main`. The maintainer confirmed that record 100's annotations and the Latin-1 example give byte-identical files to `main`.

## Outcome
Merged 2026-10-31 after we resolved a changelog conflict. The maintainer also noted a separate mismatch: the docstring allows `None` aux notes but the check rejects them. That was left for later.
