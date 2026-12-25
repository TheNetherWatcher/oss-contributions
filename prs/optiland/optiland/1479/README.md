# feat(rays): aim at the center of an offset stop aperture
optiland/optiland · https://github.com/optiland/optiland/pull/1479 · feature · closed-unmerged · opened 2026-12-24

## What we did
Ray aiming centered the rays on the stop surface even when the stop had an offset aperture, so part of the opening got no rays. Adds aim_at_aperture_center=True for the iterative and robust modes; paraxial aiming raises a clear error.

## How we caught it
Open issue #940; the maintainer agreed to an opt-in option and assigned it.

## Why this fix
Opt-in, as the maintainer asked, so existing results don't change.

## Results
Rays fill the offset aperture; same OPD as moving the whole stop. Tests run on NumPy and PyTorch.

## Outcome
Closed without merging on 2026-12-24.
