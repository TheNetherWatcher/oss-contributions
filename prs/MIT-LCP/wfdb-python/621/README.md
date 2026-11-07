# Read remote FLAC files with fewer requests
wfdb-python · https://github.com/MIT-LCP/wfdb-python/pull/621 · performance · merged · 2026-11-01

## What we did
`NetFile` now doubles the size of its next request, up to 8 MB, when a read continues exactly where the buffer ended. Reads elsewhere in the file go back to the normal 32 kB request. `buffering=0` and `buffering=-2` are unchanged. Remote FLAC reads therefore need far fewer HTTP requests.

## How we caught it
External issue #426, filed by vitaldb. Reading mimic4wdb records over HTTP was very slow compared with mimic3wdb and mitdb. We traced it to soundfile reading FLAC in 8 kB sequential pieces. `NetFile` fetched 32 kB per request, so every 32 kB cost one round trip, and PhysioNet takes a second or more per request.

## Why this fix
Waiting on round trips was the cost, so we cut requests rather than speed up the download. The doubling readahead applies only to sequential reads. Random access is unchanged, and at most about twice the needed data is downloaded. It helps any reader that reads in small pieces, not only FLAC. We left the transfer itself alone because PhysioNet speed varied a lot during testing.

Measurements from the PR:
- 3 FLAC files (9.4 MB) from mimic4wdb: 292 requests down to 20.
- One 7.4 MB file: 229 requests down to 8.
- 5.4 MB file on a local server with 0.2 s per request: 165 requests and 34.7 s down to 8 requests and 2.0 s.
- The whole record from the issue (22 segments) now reads in about 4 minutes with 209 requests. Before, our run took over 10 minutes and then failed with a libsndfile seek error. We didn't keep the traceback, so the cause is unknown.

Tests: the dummy server now records Range headers. `test_sequential_reads` reads 2 MB in 8 kB pieces and asserts at most 8 requests (64 before). `test_readahead_reset` checks that a read after a seek uses a 32 kB request again.

## Outcome
Merged. tompollard tested a 2.7 MB FLAC record: a full read went from 82 requests to 7 with the same bytes downloaded, and reads from the middle were unchanged.
