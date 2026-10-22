# fix(browser): don't let backend infobars expand vertically

- **Repo:** getting-things-gnome/gtg (605★)
- **PR:** https://github.com/getting-things-gnome/gtg/pull/1389
- **Type:** bug
- **Status:** merged
- **Opened:** 2026-10-22
- **Closed/merged:** 2026-10-24
- **Issue:** getting-things-gnome/gtg#1360
- **Diff:** +0 -1 in 1 files
- **Languages:** Python

## What

CalDAV error infobar took about half the window height in GTK 4.

## How

Removed infobar.set_vexpand(True) in _new_infobar() (a leftover from a GTK 3 port) so it takes natural height. Not tested in a GTK session.
