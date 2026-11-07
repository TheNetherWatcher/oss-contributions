# Strip www from site host when generating cookie domain and setDomains

- **Repo:** matomo-org/matomo (22010★)
- **PR:** https://github.com/matomo-org/matomo/pull/25429
- **Type:** bug
- **Status:** open
- **Opened:** 2026-10-02
- **Closed/merged:** -
- **Issue:** matomo-org/matomo#19844
- **Diff:** +25 -0 in 2 files
- **Languages:** PHP

## What

Tracking code generated *.www.example.org for cookie domain and setDomains when the site URL starts with www.

## How

TrackerCodeGenerator strips a leading www. from the host before building values (leaves www.com alone); adds a data-provider test case.
