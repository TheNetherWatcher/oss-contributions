# Free the value when a lazy prototype property fails to set up

- **Repo:** quickjs-ng/quickjs (4191★)
- **PR:** https://github.com/quickjs-ng/quickjs/pull/1937
- **Type:** bug
- **Status:** open
- **Opened:** 2026-11-21
- **Closed/merged:** -
- **Issue:** quickjs-ng/quickjs#1852
- **Diff:** +43 -1 in 2 files
- **Languages:** C

## What

When JS_SetPropertyInternal2() finds a lazily created (autoinit) property on the prototype chain and setting it up runs out of memory, it returned -1 without freeing val.

## How

The prototype branch now goes to the same fail label the own-property branch a few lines up already uses, which frees val. Adds set_property_autoinit_proto_oom in api-test.c.

## Impact

Without the fix the test fails with Assertion failed: (list_empty(&rt->gc_obj_list)) and the leaked Object in the dump; with it api-test passes (Debug + ASan, and Release). run-test262 and test262-fast match master apart from one pre-existing test_std.js pipe-timing failure on macOS, present on master too.
