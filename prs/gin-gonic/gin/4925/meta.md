# perf(logger): build default log line without fmt.Sprintf

- **Repo:** gin-gonic/gin (89593★)
- **PR:** https://github.com/gin-gonic/gin/pull/4925
- **Type:** performance
- **Status:** merged
- **Opened:** 2026-11-07
- **Closed/merged:** 2026-12-24
- **Issue:** -
- **Diff:** +93 -9 in 2 files
- **Languages:** Go

## What

gin's default request logger built every log line with one big fmt.Sprintf call, costing several allocations per request.

## How

The default LogFormatter now appends each field to a byte buffer (strconv/append helpers) and converts once; output is byte-identical (48,600 input combinations compared, colour on/off, IPv6, non-ASCII, quoting).

## Impact

Logger middleware benchmark 560 -> 300 ns, 9 -> 4 allocs; formatter alone 736 -> 399 ns, 14 -> 1 alloc.
