# Add ASCII fast paths to hot string functions

- **Repo:** sheredom/utf8.h (2000★)
- **PR:** https://github.com/sheredom/utf8.h/pull/151
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-01
- **Closed/merged:** 2026-11-09
- **Issue:** -
- **Diff:** +203 -23 in 2 files
- **Languages:** C

## What

Every byte went through full codepoint decoding even for ASCII.

## How

Scalar ASCII fast paths in utf8str/chr, utf8casestr, utf8casecmp, utf8len/nlen, utf8valid, lwr/upr (constexpr-compatible).

## Impact

utf8casestr 0.13->2.98 GB/s; utf8lwr/upr 0.25->3.7; utf8str 0.53->4.1; utf8valid 1.02->3.86; utf8len 1.28->4.02
