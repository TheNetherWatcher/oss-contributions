# Add int/long vectorized fast paths to MemoryExtensions multi-value search methods

- **Repo:** dotnet/runtime (18413★)
- **PR:** https://github.com/dotnet/runtime/pull/133853
- **Type:** performance
- **Status:** open
- **Opened:** 2026-09-14
- **Closed/merged:** -
- **Issue:** dotnet/runtime#131367
- **Diff:** +422 -0 in 3 files
- **Languages:** C#

## What

IndexOfAny/IndexOfAnyExcept/LastIndexOfAny/LastIndexOfAnyExcept 2- and 3-value overloads fell back to scalar code for int- and long-sized T.

## How

Adds sizeof(T)==sizeof(int)/sizeof(long) dispatch branches to existing vectorized SpanHelpers.*ValueType helpers across 16 methods in MemoryExtensions.cs; adds tests.

## Impact

Up to ~4x (int) and ~2x (long) on x64, ~2.7x/~1.4x on Arm64 for notfound/end cases; small ~0.5-1.8ns setup cost when match at index 0.
