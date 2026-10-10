# text: keep wrapped lines within wrapLen when a wide rune would overflow

- **Repo:** jedib0t/go-pretty (3554★)
- **PR:** https://github.com/jedib0t/go-pretty/pull/435
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-10
- **Closed/merged:** 2026-10-19
- **Issue:** jedib0t/go-pretty#434
- **Diff:** +96 -10 in 3 files
- **Languages:** Go

## What

Wrapped text could exceed wrapLen with wide (CJK) runes, and combining marks were split off.

## How

appendChar breaks the line before a rune when lineLen+RuneWidth > wrapLen; wrapHard/wrapSoft end lines at >= wrapLen; wide rune that never fits gets its own line; tests in text and table.
