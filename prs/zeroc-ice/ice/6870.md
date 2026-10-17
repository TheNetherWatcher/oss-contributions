# Remove dead IceStorm and IceGrid property names

- **Repo:** zeroc-ice/ice (2201★)
- **PR:** https://github.com/zeroc-ice/ice/pull/6870
- **Type:** dead-code
- **Status:** merged
- **Opened:** 2026-10-17
- **Closed/merged:** 2026-11-04
- **Issue:** zeroc-ice/ice#6741
- **Diff:** +6 -10 in 3 files
- **Languages:** C++, XML

## What

PropertyNames listed IceStorm/IceGrid properties no code reads.

## How

Removes four entries from PropertyNames.xml and regenerates PropertyNames.cpp via makeprops.py; compile-checked only.
