# Speed up the SAT and SAB export of large ACIS bodies

- **Repo:** mozman/ezdxf (1606★)
- **PR:** https://github.com/mozman/ezdxf/pull/1572
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +53 -18 in 7 files
- **Languages:** Python

## What

Saving a 3D solid searched the whole record list for every link between records, and adding a face walked through all earlier faces.

## How

Looks up record numbers in a dict and adds all faces of a mesh in one pass.

## Impact

8,192 faces: SAT export 70.7 s to 0.53 s, SAB export 72.3 s to 1.04 s. Exported records identical on all compared meshes.
