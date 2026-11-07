# Vectorize int/long dispatch in multi-value IndexOfAny/LastIndexOfAny (MemoryExtensions)
dotnet/runtime · https://github.com/dotnet/runtime/pull/133853 · performance · open · opened 2026-09-14

## What we did
The 2- and 3-value `IndexOfAny`, `IndexOfAnyExcept`, `LastIndexOfAny` and `LastIndexOfAnyExcept` overloads already sent `byte`- and `short`-sized types to the vectorized `SpanHelpers.*ValueType` helpers. `int`- and `long`-sized types fell through to the scalar path. We added the missing `sizeof(T) == sizeof(int)` and `sizeof(T) == sizeof(long)` branches across all 16 overloads in `MemoryExtensions.cs`, mirroring the existing ones. Results do not change, only which path runs.

## How we caught it
Not self-sourced. Issue #131367, filed by Rob-Hague, noted the gap and asked whether it was intentional. A maintainer-side commenter said it might be deliberate, since these methods target UTF-8/UTF-16 text and the scalar fallback is loop-unrolled, so a comparison was needed. Maintainers said they would take a PR backed by benchmarks.

## Why this fix
The `SpanHelpers` helpers are already generic over all four sizes, so the fix is only dispatch, with no new vector code. Because of the maintainers' concern, we benchmarked both paths in an isolated BenchmarkDotNet harness (algorithms copied verbatim, not a modified corelib build). We used lengths 2 to 65536 and three match positions, on Arm64 (Apple Silicon) and x64 (AVX2 and AVX-512). For not-found and end-match cases the vectorized path wins once length passes about one vector. The PR text reports up to about 4x (int) and 2x (long) on x64, and about 2.7x and 1.4x on Arm64. The only regression is a fixed setup cost of roughly 0.5 to 1.8 ns when the match is at index 0. The full data is in a comment on the issue.

An automated review asked for `long` coverage, because the existing multi-value tests only instantiate `int`. In response we added `IndexOfAny_TwoAndThreeInt64` and `LastIndexOfAny_TwoAndThreeInt64`. They use lengths straddling vector and tail boundaries, and their targets share low 32 bits with the filler values, so only a full 64-bit compare passes.

## Outcome
Open at the time of writing. CI was started and the CLA was agreed. The automated review recommended approval apart from the test request, which was then addressed. No human maintainer review is recorded yet.
