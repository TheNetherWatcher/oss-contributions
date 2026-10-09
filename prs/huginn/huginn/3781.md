# Select the UI locale through the LOCALE environment variable

- **Repo:** huginn/huginn (50308★)
- **PR:** https://github.com/huginn/huginn/pull/3781
- **Type:** feature
- **Status:** merged
- **Opened:** 2026-10-09
- **Closed/merged:** 2026-10-15
- **Issue:** huginn/huginn#3748
- **Diff:** +47 -3 in 6 files
- **Languages:** Ruby

## What

Lets admins pick the UI locale per instance through a LOCALE env var.

## How

LOCALE sets config.i18n.default_locale (default en) in application.rb, production fallbacks changed to [:en], new initializer/lib/ui_locale.rb fails boot if the locale has no loaded translations; documented in .env.example.
