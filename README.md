# FRNSW Multi-Station Map School (v0.1.2 Prototype)

A zero-API-key, static browser prototype for Fire and Rescue NSW (FRNSW) street identification and local turnout familiarisation. Completely separate from the Station 001 Google Maps v1.9.6 app.

## Features
- **Zero API keys / secret-free:** Powered by [MapLibre GL JS](https://maplibre.org/) with keyless public basemaps:
  - **NSW SIX Maps Base** (`NSW_Base_Map` ArcGIS raster tiles)
  - **NSW SIX Maps Imagery** (`NSW_Imagery` ArcGIS raster tiles)
  - **CARTO Positron / Voyager / Dark Matter** (keyless GL vector styles)
- **Strict 2D lock:** `pitch: 0`, `bearing: 0`, rotation disabled so street polylines never drift on deep zoom.
- **Pilot Station Selector (Metro East 1):**
  - `001` City of Sydney (`213–217 Castlereagh St, Sydney NSW 2000`)
  - `003` The Rocks (`166 Kent Street, The Rocks NSW 2000`)
  - `004` Darlinghurst (`100–102 Victoria Street, Darlinghurst NSW 2010`)
  - `038` Pyrmont (`147 Pyrmont Street, Pyrmont NSW 2009`)
- **Live Overpass Fetching + Offline Cache:** Fetches roads, one-way tags, tram/light-rail ways, and house numbers within a configurable radius (~1.5 km) using `overpass-api.de` (with mirror fallback), `localStorage` caching, and manual `.json` upload/export fallback.
- **Core Drills:**
  - **Explore Mode:** Station badge, turnout boundary ring, clickable street inspector (one-way, class, tram/light-rail flag, house-number range & alternating check), toggleable one-way arrows, and local override markers.
  - **Blind Street ID Drill:** Random named street highlighter (excludes numeric-only names `/^\d+$/`), zoom-responsive line halo, 4-choice quiz, streak/accuracy tracker, and keyboard shortcuts (`1`–`4`, `N`/`Enter`, `R`).

## Adding a New Station
Append a single object to `stations` in `stations.json` (and mirror it in `DEFAULT_STATIONS` inside `index.html` for standalone single-file use):

```json
{
  "number": "010",
  "name": "Redfern",
  "zone": "ME1",
  "staffing": "Permanent",
  "address": "...",
  "phone": "...",
  "lat": -33.892,
  "lng": 151.204,
  "turnoutRadiusM": 1500,
  "turnoutPolygon": null,
  "overrides": {
    "fireLaneExits": [],
    "tramCorridors": [],
    "notes": ""
  }
}
```

## Deploy to GitHub Pages
1. Upload `index.html`, `stations.json`, `.nojekyll`, and `README.md` to a new GitHub repository root.
2. In **Settings → Pages**, set source to **Deploy from a branch** (`main` / `/ (root)`).
3. Open the published Pages URL. No build step or API secrets required.

## Note on CARTO Basemaps
As of late 2026, CARTO raster tiles require a free API key, while CARTO **GL vector styles** (`https://basemaps.cartocdn.com/gl/*-gl-style/style.json`) remain keyless. This prototype uses the keyless GL vector styles for Positron, Voyager, and Dark Matter alongside keyless NSW SIX Maps raster tiles.
