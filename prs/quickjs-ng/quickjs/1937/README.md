# Free the value when a lazy prototype property fails to set up
quickjs-ng/quickjs · https://github.com/quickjs-ng/quickjs/pull/1937 · bug · open · opened 2026-11-21

## What we did
When JS_SetPropertyInternal2() finds a lazily created (autoinit) property on the prototype chain and setting it up runs out of memory, it returned -1 without freeing val. The prototype branch now goes to the same fail label the own-property branch a few lines up already uses, which frees val. Adds set_property_autoinit_proto_oom in api-test.c.

## How we caught it
Taken from an issue (#1852) reporting a leak when a lazy property on the prototype runs out of memory.

## Why this fix
No overlap with #1783, which changes JS_AutoInitProperty() itself; this only changes what the caller does when it fails.

## Results
Without the fix the test fails with Assertion failed: (list_empty(&rt->gc_obj_list)) and the leaked Object in the dump; with it api-test passes (Debug + ASan, and Release). run-test262 and test262-fast match master apart from one pre-existing test_std.js pipe-timing failure on macOS, present on master too.

## Outcome
Open, awaiting review.
