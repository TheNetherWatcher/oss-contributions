# Speed up MeshBuilder.separate_meshes() for many parts
mozman/ezdxf · https://github.com/mozman/ezdxf/pull/1573 · performance · open · opened 2026-12-25

## What we did
Splitting a mesh into its separate parts compared each face with every part found so far. Finds connected faces through a table of shared edges.

## How we caught it
Found while timing the solid export for #1572, which splits meshes first; not reported before.

## Why this fix
Every shared edge is followed once, so the time follows the size of the mesh and not the number of parts.

## Results
3,200 cubes: 2.66 s to 0.08 s. Same parts in the same order on 400 random meshes; faces inside a part now keep the mesh's order.

## Outcome
Open.
