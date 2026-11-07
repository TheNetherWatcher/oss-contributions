# fix(browser): don't let backend infobars expand vertically
getting-things-gnome/gtg · https://github.com/getting-things-gnome/gtg/pull/1389 · bug fix (GTK 4 layout) · merged · 2026-10-24 (opened 2026-10-22)

## What we did
We removed one line, `infobar.set_vexpand(True)`, from `_new_infobar()` in the main window. Backend error banners, such as the CalDAV sync error, now take their natural height instead of about half the window.

## How we caught it
Issue #1360, filed by another user (azmeuk). They mistyped a CalDAV password, got the error banner, and noted it used far more vertical space than needed, with a screenshot. We traced the cause by reading the code.

## Why this fix
The `set_vexpand(True)` call came from porting the GTK 3 `pack_start(infobar, True, True, 0)` in an earlier commit. In GTK 4, `vexpand` propagates up to parent widgets, so `vbox_toolbars` became expandable and `main_vbox` split the free height between it and the task list. That is the root cause, so removing the flag is the fix and no sizing workaround is needed. We did not run it in a GTK session and said so in the PR. We suggested a check with a wrong CalDAV password.

## Outcome
Merged on 2026-10-24. The reviewer (diegogangl) commented "LGTM, thanks!".
