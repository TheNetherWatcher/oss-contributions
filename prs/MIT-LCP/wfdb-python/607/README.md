# Pack format 16, 24 and 32 samples without per-byte arrays
MIT-LCP/wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/607 · performance/memory · merged · 2026-10-31

## What we did
`wr_dat_file` used to pack formats 16, 24 and 32 by masking each sample into a separate int64 array per byte, interleaving them and casting to uint8. That cost about 4 bytes of memory per byte written, plus an up-front copy of the whole signal. We now convert to explicit little-endian 16/32-bit integers and view them as bytes (dropping the top byte for format 24), the way format 80 already worked. Formats 80 and 212 now compute their offsets out of place, so the up-front copy is gone and the caller's array is still never modified. The written files are unchanged.

## How we caught it
Not self-found: issue #464 (filed by DishanH) reported a memory blow-up (over 40 GB) when writing a very large merged record with `wrsamp`. A maintainer (bemoody) replied that the packing code looked far more complicated than needed and likely reducible to one or two numpy calls, without so many copies.

## Why this fix
It follows the maintainer's suggestion and fixes the cause, which was the per-byte intermediate arrays, rather than chunking the output as the reporter's workaround did. The explicit `<` dtype keeps the bytes little-endian on any machine. The copy was only there because 80 and 212 mutated the array in place, so removing the mutation made removing the copy safe. New `TestWrDatFile` tests compare bytes for every writable format against a sample-by-sample reference. They cover odd and even lengths, min and max values, Fortran-ordered and sliced input, and expanded multi-frequency signals, and they check the input isn't modified. They pass on main too, and fail if the byte order or the format 24 dropped byte is changed.

Benchmark in the PR (4 h x 8 ch at 500 Hz): format 16 went from 331 to 25 ms and from 1978 to 110 MiB peak. Format 24 went from 613 to 188 ms and 3021 to 385 MiB. Format 32 went from 840 to 56 ms and 3955 to 220 MiB. Formats 80 and 212 are roughly flat on time and memory.

## Outcome
Merged within about two hours. Reviewer tompollard independently confirmed byte-identical output against main for formats 80, 212, 16, 24, 32 and 516 and similar memory savings.
