# Defer layers control list rebuild while collapsed
Leaflet/Leaflet · https://github.com/Leaflet/Leaflet/pull/10585 · performance · merged · opened 2026-11-14

## What we did
Adding layers one by one to LayersControl rebuilt the whole list each time, and every rebuild also ran _checkDisabledLayers per item, so adding n layers was quadratic (25 s for 2000 overlays on a collapsed control). _checkDisabledLayers runs once per _update; while the control is collapsed (list hidden) addOverlay/addBaseLayer only mark the list stale and expand() rebuilds it once before measuring height. Expanded controls, removeLayer and map events still update synchronously.

## How we caught it
Picked from the tracker (#10266) during a perf-issue vetting round, then profiled in headless Chromium.

## Why this fix
A hidden list can't be seen or focused, so rebuilding it on every add is pure waste; deferring to expand() keeps keyboard and screen-reader behaviour intact (test tabs to a pending layer and toggles it). Expanded-control quadratic cost left for an offered follow-up.

## Results
Collapsed: 2000 overlays 25.2 s -> 0.3 ms + 13 ms on expand; collapsed:false 2000 overlays >30 s -> 14.5 s.

## Outcome
Merged 2026-11-14.
