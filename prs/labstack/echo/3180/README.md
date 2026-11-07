# ExtractIPFromXFFHeader: handle IPv6 zone in the peer address
labstack/echo · https://github.com/labstack/echo/pull/3180 · bug fix · open (changes requested, addressed, awaiting re-review) · opened 2026-10-16

## What we did
When the direct peer is a link-local IPv6 address with a zone, such as `[fe80::1%eth0]:8080`, `ExtractIPFromXFFHeader` returned the proxy's address and ignored `X-Forwarded-For`. We now strip the zone before parsing, so the real client IP from the header is returned. `isTrustedPeer` in `scheme.go` reuses the same helper.

## How we caught it
Self-sourced. We filed issue #3179 with a small repro test after noticing that `isTrustedPeer` already strips the zone, but the XFF extractor did not.

## Why this fix
`net.ParseIP` rejects zoned addresses. The XFF loop read the `nil` result as an unparseable record and returned `directIP` early. Stripping the zone at that point is the root cause fix, and it reuses the approach already in `scheme.go`.

A reviewer (atharvaSharma17) requested changes with two edge cases:
- Our first helper cut everything after `%`. That would accept junk like `127.0.0.2%garbage`.
- With `TrustLinkLocal(false)`, an untrusted zoned peer gave different `RealIP()` values depending on whether an XFF header was present.

We reworked it. `stripIPv6Zone` now uses `netip.ParseAddr` and only drops the zone from a genuine scoped IPv6 address, so malformed input still falls back to the direct IP. An untrusted direct peer is returned unchanged. We added regression cases for both. Four new `TestExtractIPFromXFFHeader` cases cover the zoned-peer fix and these two follow-ups. The all-trusted-zones case is also covered. The PR says `go test -race ./...` and `go vet` pass, and that the first two new cases fail on master.

## Outcome
Still open. We pushed the fixes and asked the reviewer to look again on 2026-11-06. No maintainer merge decision is recorded yet.
