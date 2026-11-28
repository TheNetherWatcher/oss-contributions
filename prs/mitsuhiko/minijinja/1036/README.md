# fix(contrib): detect comments after unterminated entities in striptags
mitsuhiko/minijinja · https://github.com/mitsuhiko/minijinja/pull/1036 · bug · merged · opened 2026-11-21

## What we did
striptags leaked comment text when a comment followed an unterminated entity: "AT&T<!-- a > b -->ok"|striptags gave "AT&T b -->ok" instead of "AT&Tok". When an entity without a ; was ended by <, the state machine jumped straight to the plain tag state and skipped the <!-- check. It now moves to the tag-start state, same as a < from normal text. Two cases added to test_striptags and a CHANGELOG entry under Unreleased.

## How we caught it
Self-filed: we found it while reading the code, opened issue #1035 with a reproduction, then sent this PR against it.

## Why this fix
Reusing the tag-start state means comments are detected the same way wherever the < comes from.

## Results
The new case fails without the fix; the existing "Hello &amp< World!&gt;" case still gives "Hello &". make test, make lint and make format-check pass.

## Outcome
Merged on 2026-11-27.
