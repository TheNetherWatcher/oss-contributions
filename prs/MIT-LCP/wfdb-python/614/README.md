# Allow None for annotations without notes in wrann
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/614 · bug fix · merged · 2026-10-31

## What we did
`wrann` now accepts `None` entries in `aux_note` and writes them exactly like empty strings. We added a test and a changelog entry.

## How we caught it
The maintainer (tompollard) found it while reviewing #605. The `wrann` docstring and the `Annotation` example say an aux note can be `None`, but passing `[None, "(VT", None]` raised `TypeError: Subelements of the aux_note field must be strings`.

## Why this fix
The writer already handled `None`, because `compact_fields` turns empty notes into `None` before writing. Only `check_field` rejected it, so we made it skip `None` for `aux_note`. We kept the docstring as is, since the code now matches it. Making the code match the documentation seemed better than changing the docs. The test writes files with `None` and `""` notes, checks they are byte-identical, and checks both read back as `""`. It fails on main.

## Outcome
Merged the same day, approved by tompollard with no change requests.
