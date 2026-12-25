# perf(logger): build default log line without fmt.Sprintf
gin-gonic/gin · https://github.com/gin-gonic/gin/pull/4925 · performance · merged · opened 2026-11-07

## What we did
gin's default request logger built every log line with one big fmt.Sprintf call, costing several allocations per request. The default LogFormatter now appends each field to a byte buffer (strconv/append helpers) and converts once; output is byte-identical (48,600 input combinations compared, colour on/off, IPv6, non-ASCII, quoting).

## How we caught it
Found in a self-directed hot-path scout across active repos (reading the module's source, not the issue tracker), then confirmed with a before/after benchmark and a differential test comparing old and new output on large generated inputs.

## Why this fix
Sprintf is the whole cost here: it boxes every argument and re-parses the format string per request. Appending keeps the exact format string semantics without touching the public LogFormatter API, so custom formatters are unaffected. Three open PRs touch logger.go (#4652, #4892, #4917) but none change the formatter body; the PR notes #4652 removes the last fmt use, so whichever merges second drops the import.

## Results
Logger middleware benchmark 560 -> 300 ns, 9 -> 4 allocs; formatter alone 736 -> 399 ns, 14 -> 1 alloc.

## Outcome
Merged on 2026-12-24.
