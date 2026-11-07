# docs(it): translate GUIDs and authorization note for API1:2023
OWASP/API-Security · https://github.com/OWASP/API-Security/pull/172 · docs/translation · merged · opened 2026-09-12, merged 2026-09-21

## What we did
We translated the Italian edition's note on GUIDs/UUIDs for API1:2023 (Broken Object Level Authorization) from English into Italian. The note had been left in English as a placeholder. Only one file changed: three lines swapped for their Italian equivalents, including the "Nota" heading.

## How we caught it
Another contributor's issue (#171, filed by ErezYalon) tracked the untranslated placeholder. The placeholder text itself asked translators to translate it. The PR body says the same note had already been translated for Turkish in #166.

## Why this fix
Translating the placeholder is the only fix, since the English text was a stopgap added so the note would not be missed. We kept the meaning and the structure of the two bullets unchanged: GUIDs mitigate enumeration but a disclosed ID is public, and every request must check authorization independently. No tests apply to this change. Not recorded beyond that; this is from the diff and the issue.

## Outcome
Merged on 2026-09-21. A reviewer (stefanoamorelli) approved it the day after it was opened. No requested changes.
