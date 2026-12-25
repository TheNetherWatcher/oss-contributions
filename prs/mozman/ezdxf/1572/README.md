# Speed up the SAT and SAB export of large ACIS bodies
mozman/ezdxf · https://github.com/mozman/ezdxf/pull/1572 · performance · open · opened 2026-12-25

## What we did
Saving a 3D solid searched the whole record list for every link between records, and adding a face walked through all earlier faces. Looks up record numbers in a dict and adds all faces of a mesh in one pass.

## How we caught it
Found by reading the ACIS export code and timing it on growing sphere meshes; not reported before.

## Why this fix
No last-face reference is stored on the shell, so it cannot go stale when faces are relinked by hand.

## Results
8,192 faces: SAT export 70.7 s to 0.53 s, SAB export 72.3 s to 1.04 s. Exported records identical on all compared meshes.

## Outcome
Open.
