# Select the UI locale through the LOCALE environment variable
huginn/huginn · https://github.com/huginn/huginn/pull/3781 · feature · merged · 2026-10-15 (opened 2026-10-09)

## What we did
We added a `LOCALE` environment variable that sets `config.i18n.default_locale`, defaulting to `en`, the same way `TIMEZONE` works. It is documented in `.env.example`. We also changed the production fallbacks from `true` to `[:en]`. If `LOCALE` names a locale that no loaded translation provides, Huginn now fails at boot with a message pointing to `ADDITIONAL_GEMS`.

## How we caught it
This was one item on a checklist in maintainer knu's issue #3748, "Make UI translations pluggable as add-on gems". The item reads "Let the locale be chosen per instance (an environment variable) and later per user." We did the per-instance part.

## Why this fix
- Fallbacks to `true` mean "fall back to the default locale". Once `LOCALE` is changed, a partial translation would show "translation missing" instead of English. Pointing the fallbacks at `[:en]` avoids that.
- Failing at boot mirrors the existing invalid-`TIMEZONE` behavior. Without it, every `t()` call would raise `I18n::InvalidLocale` at request time.
- Per-user selection and loading locale files from gems were left out as separate checklist items.
- Tests are in `spec/lib/ui_locale_spec.rb`. We ran them with `navigation_helper_spec.rb` and both passed. We also checked boot with `LOCALE=en`, `LOCALE=zz` (fails with the message) and `LOCALE=ko` with a test locale file.

## Outcome
Merged six days after opening. knu approved with "Looks fine. Thanks!"
