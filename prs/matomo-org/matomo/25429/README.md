# Strip www from site host when generating cookie domain and setDomains

matomo-org/matomo · https://github.com/matomo-org/matomo/pull/25429 · bug fix · open (awaiting review) · opened 2026-10-02

## What we did
When a site's first URL starts with `www.`, the tracking code generator produced `setCookieDomain("*.www.example.org")` for "Track visitors across all subdomains". The alias-URL option produced the same wildcard in `setDomains`. We now strip a leading `www.` from the host before building those values, so the output is `*.example.org`. A host such as `www.com` is left alone so it never becomes `*.com`.

## How we caught it
Issue by someone else: #19844, filed by Starker3 in 2022, reports that the generator sets wrong domains for sites using `www` in the hostname.

## Why this fix
Matomo treats `www.example.org` and `example.org` as the same site. The wildcard cookie domain should therefore cover the bare domain, and the `www.` prefix is what breaks it. The fix is in the generator (`TrackerCodeGenerator`), which is where the values are built, via a small helper that only strips `www.` when at least a second dotted label remains. We added a case to the existing `TrackerCodeGeneratorTest` data provider covering `https://www.example.org`, an uppercase `WWW.` host with a path, and `www.com`. The PR notes that the case fails without the fix, and that `TrackerCodeGeneratorTest` and the `TrackingCodeApiTest` integration test pass locally on MySQL 8. Alternatives considered are not recorded.

## Outcome
Still open, with no human review yet. The stale bot warned that the PR would auto-close in 28 days. We have pinged twice (2026-10-22 and 2026-11-06), asking for a `Do not close` label and for CI approval, since main CI hasn't run for an outside contributor. No measured impact applies.
