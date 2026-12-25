# Speed up MeshBuilder.separate_meshes() for many parts

- **Repo:** mozman/ezdxf (1606★)
- **PR:** https://github.com/mozman/ezdxf/pull/1573
- **Type:** performance
- **Status:** open
- **Opened:** 2026-12-25
- **Closed/merged:** -
- **Issue:** -
- **Diff:** +54 -41 in 2 files
- **Languages:** Python

## What

Splitting a mesh into its separate parts compared each face with every part found so far.

## How

Finds connected faces through a table of shared edges.

## Impact

3,200 cubes: 2.66 s to 0.08 s. Same parts in the same order on 400 random meshes; faces inside a part now keep the mesh's order.
