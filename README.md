# FRNSW Multi-Station Map School (v0.2.1)

A zero-API-key, static browser training app for Fire and Rescue NSW (FRNSW) street identification, turnout routing, and address number anchoring. Completely separate from the Station 001 Google Maps v1.9.6 app.

## Four Interactive Modes
1. **Explore:** Station badge, ~1.5 km turnout boundary ring, clickable streets (one-way, alternating/tidal, road class, tram/light-rail flag, house-number range & odd/even parity), toggleable one-way arrows, and local fire-lane overrides.
2. **Street ID Drill:** Random named street highlighter (excludes numeric-only names `/^\d+$/`), zoom-responsive halo, 4-choice quiz, streak/accuracy tracker, and keyboard shortcuts (`1`–`4`, `N`/`Enter`, `R`).
3. **Turnout Routing Drill:** In-browser **Dijkstra** road routing graph respecting one-way streets, `oneway=alternating` (amber/tidal), emergency tram/light-rail overrides, and per-station `overrides` (e.g. Station 001 Bathurst St fire-lane exit). Generic OSM emergency routing runs automatically for stations without custom local overrides (003, 004, 038). Step intersection-by-intersection with breadcrumb trail, Undo/Reset, hover preview, and comparison against the optimal route.
4. **Number Anchoring Drill:** Dispatches a real geo-tagged OSM address (`addr:housenumber` + `addr:street`), grades your click in metres (**≤20 m** Bullseye, **≤60 m** Close), reveals true pin + connecting error line, and tracks streak and running average error.

## Dual 2D Rendering Architecture (Zero API Keys)
- **Primary:** MapLibre GL JS (`v4.7.1`) with keyless **NSW SIX Maps Base/Imagery**, **CARTO GL Vector Styles**, and **Esri World Street** fallback. Locked flat top-down 2D (`pitch: 0`, `bearing: 0`).
- **Automatic Fallback:** HTML5 2D `<canvas>` tactical vector renderer kicks in automatically if MapLibre CDN or WebGL is blocked/slow, keeping all four modes fully interactive.

## Pilot Stations (ME1)
- `001` City of Sydney (`213–217 Castlereagh St, Sydney NSW 2000`)
- `003` The Rocks (`166 Kent Street, The Rocks NSW 2000`)
- `004` Darlinghurst (`100–102 Victoria Street, Darlinghurst NSW 2010`)
- `038` Pyrmont (`147 Pyrmont Street, Pyrmont NSW 2009`)

## Deploy to GitHub Pages
Upload `index.html`, `stations.json`, `.nojekyll`, and `README.md` to your repository root and enable **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.

## Emergency Driving Exemptions (v0.2.1)
- **Allow wrong-way on one-way streets** (NSW Road Rule 306) and **Allow tram / light rail corridors** toggles persist in `localStorage`.
- Clicking a restricted segment while its toggle is OFF opens an in-app confirmation prompt (**Allow Once**, **Always Allow (this session)**, or **Cancel**), logs `WRONG-WAY (Rule 306)` / `TRAMWAY` badges in the breadcrumbs and summary, and syncs Dijkstra's optimal route to the active toggles.
