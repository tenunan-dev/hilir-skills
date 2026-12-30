---
name: hilir-mygis
description: Use the mygis Malaysia GIS MCP server (mygis.hilir.app) — 40 read-only tools over free/open and official data: worldwide geocoding/reverse geocoding, Malaysia admin/cadastral chain, land cover/use, forest and Sarawak overlays/land context, terrain/EEZ bathymetry, road routing, worldwide sea routes/ports/door-to-door shipping days, static/satellite maps with Wayback history, 44 self-hosted snapshot layers (including 16 Sarawak internal, offline OSM-roads and OSM-POIs fallbacks), Malaysia historical weather/2–100 yr storm extremes/tropical cyclones/tides & coastal storm surge, offshore wave climate/ocean currents/WOA23 water-column & seabed/cable route profiling, the construction-site lens and site_report. Use when asked for any Malaysia location, engineering site, climate/storm, coastal tide/surge, or offshore metocean/seabed question.
---

# mygis MCP (Malaysia GIS & Metocean)

mygis is a **read-only** GIS & metocean toolkit for Malaysia over free/open and official data
(OSM, JUPEM, PLANMalaysia, Forestry FMRS, DOE, Esri, GEBCO, JPPH, Sarawak State Geomatics
Centre, JMG MyGEMS, Statistics Canada, AAFC, USGS, GEM, BCER, AER, NOAA GSOD/GHCN-D/IBTrACS,
NASA POWER, PSMSL, UHSLC, Deltares/Copernicus GTSM/CoDEC, `api.data.gov.my`) plus **44 self-hosted
snapshot layers** (16 Sarawak internal, 2 AER Alberta internal), the NRCan land-cover raster
overlay, and the **self-hosted Malaysia Metocean backend**. **Every tool requires the
`catalog:read` scope; nothing writes.** Coordinates are decimal degrees `[lat, lon]` and every
result carries attribution and `retrieved_utc` — keep the attribution in anything you show a user.

## Connection

| | |
|---|---|
| MCP endpoint | `POST https://mygis.hilir.app/mcp` (full 40 tools) · `POST https://mygis.hilir.app/mcp/copilot` (compact Copilot Studio profile; same auth) |
| Web map | `https://mygis.hilir.app/` (same app, same credential) |
| Auth header | `Authorization: Bearer <credential>` — `x-api-key: <credential>` is accepted identically |
| Credential | A hilir Access JWT with `aud = https://mygis.hilir.app` (the resource origin, **never** the client name `mygis`), or a person's estate key with `catalog:read`. Obtain/refresh at [access.hilir.app](https://access.hilir.app) |
| Accept header | `application/json, text/event-stream` (responses may arrive as SSE `data:` lines) |
| Rate limit | Per-caller 60/min — the budget follows the verified caller (user `sub` for a JWT, key hash for an estate key), so refreshing an access token does **not** reset it; exceeding returns `429` with `Retry-After` |

**Stateless Streamable HTTP — no session handshake.** Every POST is standalone: no
`mcp-session-id`, no `initialize`/`notifications/initialized`. Send the method straight:

```bash
TOKEN="…"   # Access JWT (aud https://mygis.hilir.app) or estate key with catalog:read
H=(-H "Authorization: Bearer $TOKEN" -H "accept: application/json, text/event-stream" \
   -H "content-type: application/json")

curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' https://mygis.hilir.app/mcp
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"place_detect","arguments":{"lat":2.7358,"lon":101.6686}}}' https://mygis.hilir.app/mcp
```

MCP client config (Claude Code, VS Code, Cursor, Copilot agents — same shape everywhere):

```json
{ "mcpServers": { "mygis": {
    "type": "http",
    "url": "https://mygis.hilir.app/mcp",
    "headers": { "Authorization": "Bearer <Access token or estate key>" }
} } }
```

Credential rules that were deliberately settled and must not be "simplified":

- **There are no `sk-` keys.** They were deleted estate-wide; never reintroduce or invent them.
- A 401 means missing/expired/wrong-audience; a 403 means the credential is valid but lacks
  `catalog:read` (`{"error":"forbidden"}` shape). Never widen a scope to make a call work —
  refresh the credential instead.
- **Don't hammer a bad key.** Key-shaped bearers are introspected at Access, which caps its
  endpoint at 50 req/10 s per edge+IP; mygis opens a local 10 s circuit on repeated
  401/403/429. If a 401 persists, wait it out and mint a fresh key at Access — retrying the
  same key rapidly blocks your IP longer.
- **Rate limits follow the identity, not the token string.** Minting a fresh access token
  every few minutes does not buy a fresh budget — that is deliberate (a rotating token used
  to multiply one caller's allowance).
- The browser map's public routes are limited separately per IP: `/api/layers/:id/features`
  at `RATE_LIMIT_PER_MIN` (60/min default) and `/api/tiles/*` at 10× that (600/min minimum),
  because one map view fetches many tiles. A `429` there while scripting tiles is normal —
  back off, don't retry in a loop.
- Scripted probes against hilir hosts must send a real User-Agent — Cloudflare answers
  library-default `python-urllib` fingerprints with error 1010 (curl is fine).

## The 40 tools, by what you're actually doing

**LOCATE** — `geocode` name/address → coordinates **worldwide** (MyGeoName first for Malaysia,
Nominatim for the rest; optional `country_code`); `reverse_geocode` coordinates → address
worldwide; `place_detect` one call: place name + address + geocode round-trip drift, plus
Malaysia-only admin chain + JUPEM UPI hierarchy when the point is in Malaysia — the
"where is this coordinate" answer; `admin_lookup` state/daerah/Parlimen (P.xxx)/DUN (N.xxx)
at a point, offline and instant (for Sarawak, also the official March 2022 state division/
district/sub-district served from internal `sarawak-admin-*` snapshots first with live relay
fallback, flagging any disagreement against the federal district in `conflicts`; federal
territories have **no DUN** — absence is by design); `cadastral_lookup` JUPEM UPI
negeri/daerah/mukim/seksyen with codes (admin hierarchy, **NOT** lot parcels; seksyen absent
outside gazetted cities); `mukim_lookup` FMRS mukim + forest district, with `source` naming the
dataset — `FMRS (<service>)`, or `JUPEM UPI (MyGDI, 2017)` plus `fmrs_error` when the state
service is down. An answering FMRS service with no polygon returns nulls and says the area is
empty in the source: that is not an outage.

**WHAT IS THERE** — `whats_here` every OSM feature at the point (≤40 items); `land_cover`
Sentinel-2 10 m class (Trees/Built/Crops/Water/…) with auto-retry of the previous year on
no-data; `land_cover_stats` % + ha mix over a bbox or radius (grid-sampled estimate, not a
census); `features_in_area` raw simplified GeoJSON for a bbox/polygon/radius (≤5000
features, bbox ≤0.25 deg², OSM ways only — no multipolygon expansion);
`poi_search`/`nearest`/`road_access` OSM + OSRM. **These OSM/Sentinel-2/OSRM tools work
worldwide.** `land_use` i-Plan planning category (~2017 epoch, **Peninsular only**,
dev-server backed — transient timeouts error cleanly, retry); `doe_landuse` DOE 2018
(**Johor only, partial** — a point outside the digitised area returns `covered: false` with a
note, not an error); `doe_klang` factories/chemical inventory (CAS numbers)/public
complaints (**Klang study area only** — empty elsewhere means not covered, not nothing
there); `forest_status` HSK reserve name, forest district, gazettement date/number/ha,
compartment, function class (Peninsular; a **stopped or token-gated FMRS service answers
`reserveStatus: "unknown"` with a `reason`, never "not in a reserve" and never an
exception** — coverage is per state: Selangor, Johor, Perlis and Terengganu answer today
while 8 states are stopped upstream); `sarawak_land_status` Sarawak overlays (PFE, logging/oil-palm
concessions, LPF, RSPO, protected areas, peatland, plus live 2022 PFE gazette) and `land_context`
(division/district/sub-district, T735 land-use code, mficord soil, JMG geology, last-published
water-level/rainfall stations, villages, settlements, and JKR roads — served from 16 internal
`sarawak-*` snapshots first with live relay fallback; for multi-decade weather/storm/tide history
use the Metocean tools below).

**PROJECT SITE LENS — start with `construction_site`**: structure-plan zoning (density,
height limit, plinth %, gazette), the cadastral lot, flood zone with its ARI return period,
slope band + hazard class, brownfield, telco/drains nearby, elevation + contour band,
imagery date. Blank source fields come back `null` and are named in `unstated`;
`not_available` lists what mygis cannot answer (soil/geology, groundwater, utility capacity,
permits, cost) — quote those honestly instead of guessing. Then `road_access` for the road
that serves the site (OSM class/name/ref/surface, distance to nearest **mapped vertex** — a
lower bound, not a survey). Its `source` says which data answered — `overpass` (live),
`snapshot` (the self-hosted `osm-roads-malaysia` extract, with `extracted_at`) or
`cache-stale` (a previous answer, with `cached_at`) — quote the source and date; `nearest` POIs ranked by road distance/drive time (44 category
presets, ≤20 results); `poi_search` raw POI search (44 presets or OSM tags, ≤50 results,
`include_road_distance:true` adds drive data per result). Both `poi_search` (the 27 preset
categories the POI extract covers) and `nearest` degrade instead of failing when Overpass
is down: they fall back to the `osm-pois-malaysia` snapshot (labelled `source: "snapshot"`
with `extracted_at`) and then to cache-stale — the presets with no snapshot coverage
(fuel, places of worship, transport stops, landuse logistics) decline instead of reporting
an empty snapshot as a live finding; quote the source instead of calling the answer live OSM; `jpph_comparables` valuation-
**reference** buildings within a radius — reference records, never transactions.

**SNAPSHOT LAYERS (self-hosted, no upstream call)** — `layers_list` is the catalogue first:
id, group, **scope**, country, feature count, fields, bbox, source, licence, **access**,
extraction date (**44 layers today** — `count` and `groups` in the reply are the live
truth); `layer_query` fetches features near a point nearest-first (`radius_km` in km). Filter the
catalogue with `layers_list(scope:…)`; `scope`
separates the Malaysia thematic layers (`malaysia`, including 16 `sarawak-*` `access: "internal"`
layers) from the **Overseas** panel
(`overseas`: Canada — StatCan boundaries, AAFC ecumene/soils, BCER/AER oil & gas;
Suriname/regional/global — USGS + GEM). Note: the Malaysia Metocean backend is **not** a
`layer_query` snapshot — call `weather_history`, `storm_history`, or `tide_and_surge` instead.
Coverage is per layer: Malaysia zoning/lots are Melaka extracts, brownfield the Sepang area of Selangor, contours Johor,
flood/slope Peninsular-wide, telco/drains Perak; BCER is British Columbia only; AER is Alberta
and `access: "internal"` (non-commercial, do not republish). Canada land cover is a raster map overlay
(`canada_landcover`), not a `layer_query` snapshot — **check a layer's bbox before
treating an empty result as a finding**. Groups: planning, safety, land-property,
**transport** (`osm-roads-malaysia` + `osm-pois-malaysia` — the `road_access` and
`poi_search`/`nearest` offline fallbacks), utilities, energy, terrain. A query that
stops at a size cap returns `truncated: true` and
`scanned_rows` — then `count` is a floor, never "nothing here". On contour layers each hit
carries `elevation_m` — the surveyed 5 m band, not a spot height — plus a contour summary.

**TERRAIN & WATER** — `elevation` DEM at a point (±10 m) with optional profile along
waypoints (gain/loss/min/max). Its vertical datum is mixed or unknown (`elevation_datum`), so never
use it, or the same height in `site_report` and `construction_site`, for drain, sewer or flood
levels: those need a site survey. `seabed_depth` GEBCO value across the full Malaysian EEZ &
offshore South China Sea basins (`0.5–9.5°N, 97.5–121.0°E`; `elevationM` negative = metres
below sea level; ≈450 m cells, not for navigation). `tide_and_surge` gives tidal datums,
sea-level rise and storm surge relative to local MSL; do not subtract an `elevation` height from
them to get freeboard.

**METOCEAN (self-hosted, internal team via MCP `catalog:read`; never on public `/api/layers`)** —
All 3 tools accept either `location` (matched directly against 205 Malaysian districts, ports,
terminals & cities plus aliases like `'Port Klang'`, `'PTP'`, `'Samalaju'`, `'KK'`, `'Kuantan'`,
`'Kuala Lumpur'` with MyGeoName/Nominatim fallback — no prior `geocode` needed) **or** explicit
`lat` + `lon` (Malaysia box `0.5..8.0°N, 98.5..120.5°E`; never pass only `lat` or only `lon`):
- `weather_history`: 31 NOAA GSOD stations (1949–2025) + 16 QC'd GHCN-D GSN stations paired with
  95 NASA POWER `0.5°×0.625°` reanalysis cells (1981–2025). Returns monthly climatology, NE/SW/
  inter-monsoon totals, decadal rain/temp trends, top-15 declustered rainstorms & wind events,
  GEV (`|c|<=0.15`)/Gumbel `2/5/10/20/30/50/100`-yr return periods (1d/2d/3d/5d rain in mm & max
  wind/gust in m/s), optional `start_date`..`end_date` (`YYYY-MM-DD`) daily slice (daily rows
  capped at 366 with `truncated: true`, while `summary` covers the full window), and optional live
  `api.data.gov.my` 7-day forecast/warnings (`include_live_forecast: true`).
- `storm_history`: 722 NOAA IBTrACS v04r01 (WP+NI, 1883–2026) tropical cyclone tracks within
  `radius_km` (25–1500, default 300 km), annual frequency, monthly/decadal counts, closest &
  strongest tracks, paired with local convective/monsoon rainfall & wind extremes.
- `tide_and_surge`: enforces **same-basin coastal snapping** across 6 basins (`strait_of_malacca`,
  `johor_strait`, `peninsular_east_coast`, `sarawak`, `sabah_west`, `sabah_east`) so East/West
  coasts never cross-snap. Pairs 20 JUPEM/PSMSL RLR gauges (17 UHSLC hourly, 15-constituent
  harmonic fit) with 347 GTSM-ERA5-E (1950–2024) + CoDEC (1979–2017) coastal nodes. Returns
  Formzahl/regime, datums in **m rel. local MSL** (`hat_m`, `mhws_m`, `mhwn_m`, `msl_m`, `mlwn_m`,
  `mlws_m`, `lat_m`), linear SLR trend (`slr_mm_per_yr`) & 12-month monsoon steric cycle, top-15
  surges, 1–100 yr extreme still-water & surge return periods, offline harmonic tide prediction
  (`predict_start` ISO UTC, `predict_hours` 6–168), and optional historical hourly obs/tide/surge
  slice (`history_start`..`history_end`, capped at 31 days). Inland sites `>30 km` from coast
  carry a `warnings` flag.

**OFFSHORE METOCEAN & SEABED (Malaysian EEZ `0.5–9.5°N, 97.5–121.0°E`, MCP `catalog:read`)** —
Accept `location` (e.g. `'Central Luconia'`, `'Gumusut-Kakap'`, `'PM3 CAA'`, `'MTJDA'`, `'Balingian'`,
`'Baram Delta'`, `'Sabah Trough'`, or Malaysian ports/cities) **or** `lat` + `lon`:
- `wave_climate`: 63 Open-Meteo Marine 5-yr daily wave hindcast nodes (2022–2026) + 640 Zenodo
  24392871 ERA5 100-yr wind-wave environmental contour cells (+ SSP5-8.5 delta). Returns monthly/
  monsoon `Hs`/`Tp`/dir, wind-sea vs swell %, 8-sector rose, marine workability (`Hs < 1.0..3.0 m`),
  screening 1–100 yr `Hs`/`Hmax`, and optional live 7-day forecast (`include_live_forecast: true`).
- `ocean_currents`: 1,330 NOAA AOML Global Drifter cells (annual/12-month `U`/`V`/speed/dir/SST,
  eddy RMS/EKE, `p95`/`p99`) + 149 NOAA WOA23 1.00° annual & seasonal (JFM/AMJ/JAS/OND) T/S/EOS-80
  density vertical profiles (optional `depth_m` interpolation) + optional live 7-day forecast.
- `seabed_profile`: SRTM15+ v2.4 (15 arc-sec ~450 m depth + 3×3 Horn slope/aspect/roughness +
  physiographic zone & slope-hazard class), Dutkiewicz et al. (2015) surficial lithology, GlobSed v2
  total sediment thickness, and TeleGeography submarine cables (`cable_search_radius_km`), supporting
  point mode and pipeline/cable `waypoints` route corridor profiling.

**MAPS** — `static_map` renders a PNG and returns it inline; choose the base **deliberately**
via `purpose:'plot'` (satellite — what is on the land), `'terrain'` (JUPEM 1:50k relief),
`'context'` (street + labels), `'pair'` (both, for side-by-side recon); explicit
`satellite`/`topo`/`views`/`labels` override the preset and the response's `basemap` block
reports what actually applied — cite it. `subject:"Kertih, Terengganu"` geocodes and frames
in one call: MyGeoName first for Malaysia, then Nominatim, so **overseas subjects work**
(no hidden country filter). An ambiguous name returns
`{"ambiguous": true, "candidates": [...]}` instead of guessing — re-run with `center+zoom`
on the intended hit, or make the subject more specific; if both geocoders fail it returns an
error telling you to pass `center`/`bbox` instead. `layers:[ids]` draws snapshot layers under your own
markup — including Overseas ids (Canada, Suriname, regional/global), not only Malaysia
layers (≤3 layers × 150 features; they query the **rendered viewport**, so zoom decides
coverage). `grid:true` + `scale_bar:true` give georeferenced output (bbox + metres/pixel +
pixel↔lat/lon transform in the JSON — read coordinates off the grid and feed them to
`measure`). Image ≤1024×1024. `imagery_info` satellite capture date/resolution without
rendering (cite it with any "measured on the map" claim); `imagery_history` which Esri
Wayback releases (2014→today) carry imagery at the point + a tile template.

**MEASURE & ROUTE** — `measure` exact geodesic distance/path length, or area (m², ha) +
perimeter of a closed polygon — use it instead of estimating off pixels; `route` road
distance/time + geometry (OSRM **car profile only** — fine for planning, not HGV weight/
height aware); distances without road routing are straight-line unless stated.

**SHIP** — `port_lookup` World Port Index (3,669 ports, 2017 edition) by name, alias or UN/LOCODE,
or nearest a point: harbour size/type, rail connection, max vessel length, channel/anchorage/pier
depth bands in metres (size is physical, not throughput). `sea_route` port-to-port nautical miles
worldwide over a global lane graph, the canals/straits used, and sailing days for a `vessel_type`
or `speed_kn` (low/typical/high, + sea margin, + Suez/Panama allowances; no port time). `avoid`
reroutes: `['suez']` or `['bab_el_mandeb']` → Cape of Good Hope, `['panama']`. `shipping_estimate`
door-to-door for an inland city/site: picks the port, adds road (OSRM, truck = car × 1.25, 10 h/day)
or rail (labelled ESTIMATE, no rail router), port dwell, weekly sailing wait, sea days — every leg
a low/typical/high range — and says when road all the way is faster. Ocean legs are within ~5% of
published tables; short regional legs can be overstated — read `warnings`.

**AGGREGATE & STATUS** — `site_report` one call = the whole point recon, grouped the way a
decision maker reads it (land planning, tenure, safety/environment, terrain/imagery,
utilities, marine, property); snapshot layers feed their own group, queried within 1 km,
capped at 3 hits, distances to the feature **CENTROID** (no point-in-polygon — proximity is
not containment). A capped snapshot scan says `truncated: true` with `scanned_rows`
(count is a floor) — in `site_report` those two fields appear per snapshot block, only
when that block's scan was capped.
Per-source best-effort: an `{ error }` inside a group never fails the call. When two
sources in the reply disagree (e.g. DUN `N.20` from zoning vs `N.22` from the bundled
boundaries) a top-level `conflicts` array names **both** values and both sources — neither
is preferred, so never pick one silently. `service_status` probes FMRS **twice** (the
token-gated national HSK overlay and **every per-state service**, each listed under
`state_services[]` with its own status), the **whole Overpass mirror
pool** (`ok` = at least one answered; `fallback` names what still serves when none did —
`road_access` reads the roads snapshot, `poi_search`/`nearest` the POIs snapshot), OSRM,
gisdev, JUPEM UPI and JPPH; each failure is
tagged `error`, `auth_required` or `stopped` (cached 5 min, `force:true` re-probes) —
**the first triage step: a timeout is not "nothing there" until a probe says the source
answered**.

## The agent loop

```
place_detect(lat, lon)                 → the coordinate is anchored to a citable place
layers_list()                          → valid snapshot layer ids + their coverage bbox
construction_site(lat, lon)            → the project lens in one call
layer_query(layer, lat, lon)           → a specific snapshot layer near the point
weather_history / storm_history / tide_and_surge(location) → climate, 2–100 yr extremes, tides & surge
road_access / nearest / poi_search     → serving road + logistics
static_map(purpose:'plot', layers:[…], grid:true, scale_bar:true) → show it
measure(points)                        → exact numbers for anything you estimated
```

For plain "what is at this point" recon, swap `construction_site` for `whats_here` +
`land_cover` + `land_use` + `forest_status`/`sarawak_land_status` (or just call
`site_report` once). Compare plots: `land_cover_stats` per plot, `measure` each polygon's
area, `route`/`sea_route` between them, one static_map marking both.

When the task starts from a **name** rather than a coordinate, `static_map(subject:…)` does
geocode + frame + labelled marker in one call (works overseas); it returns candidates
instead of an image when the name is ambiguous, so resolve the candidate first.

## Honesty rules (carry into every answer)

- **A missing value is not a fact.** Blanks and 0 return `null` and are named in `unstated`.
- **No coverage is not evidence of absence.** Each result block carries its own source list
  and error/coverage note — an empty answer from an out-of-area layer says "not covered",
  and a `truncated: true` scan means "there may be more", not "nothing else".
- **A conflict is not a choice.** `site_report.conflicts` keeps both values with both
  sources; carry both into your answer instead of picking the one you like.
- **A coverage miss is an answer.** `doe_landuse.covered: false`, an empty snapshot block (with
  `coverage.outside_layer_bbox`), a null mukim from a service that answered — these are "not
  covered / not mapped", not failed calls and not evidence of absence.
- **`forest_status` unknown ≠ outside a reserve.** `reserveStatus: "unknown"` with a
  `reason` is an upstream condition (state service stopped, token required, timeout).
- Extracts are **planning-grade, not survey-grade**; DEM is ±10 m; GEBCO is ≈450 m cells.
- Metocean daily/reanalysis rain smooths sub-hourly cloudbursts — verify statutory drainage/wind design against DID HP1/HP26, MSMA 2nd Ed, and MS 1553; tide heights are in **m rel. local MSL** (NOT Admiralty Chart Datum/LAT) and GTSM still-water excludes wave setup/SLR — verify marine design with JUPEM.
- `jpph_comparables` are reference records, **not transactions and not a valuation**.
- Nothing here is a title search, a valuation, a permit or a geotechnical opinion.
- Proximity in snapshot results is to the feature centroid, not containment.
- Keep the attribution that comes with results.

## Gotchas (each has cost a debugging session)

- **Overpass-backed tools can be slow** on the public instance: on a timeout, retry
  **once** (the query keeps running and caches), then shrink the radius — don't loop. A
  failure now lists **every** mirror it tried (`all 3 endpoints failed: <host>: <reason>`),
  so quote that and check `service_status` instead of blaming the data. Three tools now
  degrade instead of failing when every mirror is down: `road_access` answers from the
  shipped `osm-roads-malaysia` snapshot or cache-stale, and `poi_search` (the presets the
  extract covers) and `nearest` answer from the `osm-pois-malaysia` snapshot
  (`source: "snapshot"`, with `extracted_at`) then cache-stale. `whats_here` and
  `features_in_area` still depend on live Overpass — retry once, then reduce the radius.
  Check `source` before calling any of these answers "live OSM".
- **Radius units differ by tool, and a wrong key is silently dropped.** `poi_search` takes
  `radius_m` (metres, default 1000), while `nearest`, `road_access`, `layer_query`, and
  `storm_history` take `radius_km` (kilometres: defaults 10, 2, 5, and 300). Passing
  `radius_km` to `poi_search` does not error — the schema strips the unknown key, the
  search silently uses 1 km, and the answer looks like "no POIs here". When an empty
  list surprises you, read `area.radius_m` in the reply before doubting the data.
- FMRS's point-in-polygon queries silently return nothing for a plain 4326 point; the server
  already wraps points in a small envelope — so if `forest_status`/`mukim_lookup` return
  nothing while `service_status` shows the state's FMRS service answering, the area simply
  has no polygon there. FMRS availability is **per state** and changes upstream: on
  2026-12-11 the probe showed Selangor, Johor, Perlis and Terengganu answering while Melaka,
  Pahang, Kedah, N. Sembilan, Penang, Kelantan, Perak and W.P. Kuala Lumpur were stopped.
  `service_status` is the live truth — quote it rather than this list.
- `land_use` rides a dev server: transient timeouts are normal, retry cleanly; don't treat a
  timeout as "unplanned land".
- `admin_lookup`/`cadastral_lookup` are offline and instant — use them to sanity-check a
  geocode before trusting downstream results.
- JUPEM topo basemap is legible only around z13–15; use it for relief and contours, not
  labels.
- A 503 or an outage across a whole mirror family is possible — `service_status` first.
- Anything a source answers HTTP 200 with an error body (FMRS stopped) surfaces here as an
  explicit `unknown` verdict — never quietly downgraded to a negative finding.

## How the figures are worked out

<https://www.hilir.app/methods/mygis> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- Distances use a sphere (up to about 0.6% off near Malaysia), whatever the tool text says about exact WGS84. `land_cover_stats` hectares are too high away from the equator (about 1% in Malaysia, 74% at 55° north); its percentages are right.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server with the **MCP onboarding wizard**
  (Tools → Add a tool → New tool → Model Context Protocol): Server URL
  `https://mygis.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key →
  Header → `X-API-Key`** (value: a dedicated estate key with `catalog:read`; never paste
  the key into chat). The minimal endpoint exposes three tools: **`mygis_tools`** (catalogue of all 40
  tools; `tool:<name>` gives full description and input schema), **`mygis_call`**
  (`{ tool, arguments_json }`, runs any tool with its own schema validation), and
  **`mygis_result`** (`{ cursor }`, fetches subsequent pages of a large text result
  until `done:true`; concatenating pages reconstructs the complete result).
  `static_map` image blocks come back as short-lived HTTPS `image_urls` plus
  metadata (public capability URLs, 1-hour expiry — treat as short-lived
  secrets; no auth header needed to fetch). No data or capability is omitted. Paste this skill's operating guidance (compact
  version) into the agent's **Instructions** or a Topic. Allow 12–24 h for Copilot
  Studio's tool list to refresh after adding/renaming tools; Power Platform data policy
  and Microsoft 365 admin approval may be required.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows below still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
