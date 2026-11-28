# [6.x] Fix global header :has() rule slowing down large publish forms
statamic/cms · https://github.com/statamic/cms/pull/16093 · performance · closed-unmerged · opened 2026-11-27

## What we did
Changed one selector subject in the CP layout CSS from a catch-all (`:not(svg)`) to the named label and shortcut hint (`:is(span, kbd)`), keeping the `:has()` condition.

## How we caught it
Issue #16091 from a general finder run. The rule alone in a blank page was fast; loaded with the full built CP stylesheet it reproduced (~370 ms per class toggle). Variant testing showed the cost comes from a `:has()` ancestor plus any catch-all subject (`*`, `:not(...)`), not from `:not(:empty)`.

## Why this fix
Smallest change that keeps behaviour and needs no JS. The reporter's `data-*` attribute idea also works but needs syncing state with the Teleport. Scan of the built CSS showed this is the only `:has()` rule with a catch-all subject.

## Results
~10x faster style recalc on large forms (371 -> 37 ms), within ~10 ms of having no rule at all.

## Outcome
Closed without merging. Maintainer jaygeorge had been working on the same slowdown; he thanked us for pinning it on the catch-all subject under `:has()`, noted that tag-name targets were still about twice as slow as his alternative, and went with his own fix.
