# [6.x] Fix global header :has() rule slowing down large publish forms

- **Repo:** statamic/cms (4925★)
- **PR:** https://github.com/statamic/cms/pull/16093
- **Type:** performance
- **Status:** closed-unmerged
- **Opened:** 2026-11-27
- **Closed/merged:** 2026-11-27
- **Issue:** https://github.com/statamic/cms/issues/16091
- **Diff:** +3 -2 in 1 file
- **Languages:** CSS

## What

A global header rule added with Forms 2, `header:has(.global-header-slot:not(:empty)) [data-global-header-search] > :not(svg)`, made Chrome restyle the whole control panel page on unrelated class changes. Large publish forms went from ~20 ms to ~190 ms per change, so dragging sets stuttered.

## How

Named the hidden children (`> :is(span, kbd)`) instead of the catch-all `:not(svg)` subject. Same elements hide in the same slot states; the `:has()` stays.

## Impact

Built CP stylesheet, ~20k-node page, Chrome 158: class toggle 371 ms -> 37 ms (~10x), vs 27 ms with the rule removed. Computed display of search children checked in both slot states.
