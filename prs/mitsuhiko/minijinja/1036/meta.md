# fix(contrib): detect comments after unterminated entities in striptags

- **Repo:** mitsuhiko/minijinja (2828★)
- **PR:** https://github.com/mitsuhiko/minijinja/pull/1036
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-11-21
- **Closed/merged:** 2026-11-27
- **Issue:** mitsuhiko/minijinja#1035
- **Diff:** +5 -1 in 3 files
- **Languages:** Rust,Markdown

## What

striptags leaked comment text when a comment followed an unterminated entity: "AT&T<!-- a > b -->ok"|striptags gave "AT&T b -->ok" instead of "AT&Tok".

## How

When an entity without a ; was ended by <, the state machine jumped straight to the plain tag state and skipped the <!-- check. It now moves to the tag-start state, same as a < from normal text. Two cases added to test_striptags and a CHANGELOG entry under Unreleased.

## Impact

The new case fails without the fix; the existing "Hello &amp< World!&gt;" case still gives "Hello &". make test, make lint and make format-check pass.
