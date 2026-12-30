---
name: hilir-mep
description: Run Malaysian building-services (MEP) engineering calculations through the HILIR Building Services MCP server (mep.hilir.app) — MS 1525:2019 OTTV/RTTV envelope checks, MS 1910:2017 sprinkler hydraulics with EN 12845 and optional NFPA 13 criteria, EnergyPlus 26.2.0 single-room design-day cooling load, and ASHRAE psychrometrics. Use whenever the user asks for OTTV or RTTV, a sprinkler hydraulic check, a room cooling load, moist-air properties, or Malaysian MEP design checks.
---

# HILIR Building Services — Malaysian MEP calculators over MCP

`mep.hilir.app` is a calculation service (5 tools): numbers in, numbers out,
**nothing is stored** — every result is reproducible from its inputs alone. One registry
feeds the web page (`/`), REST (`/api/*`) and MCP (`/mcp`, Streamable HTTP, stateless —
one-shot `initialize` / `tools/list` / `tools/call` work with no session). Every tool is
self-describing: trust the tool description and `mep_info` over memory, and trust
`tools/list` over this file.

`initialize` returns the full operating guide — workflow, standards, units, cross-service
chains and honest limits. Every `tools/list` entry carries `annotations` (`readOnlyHint:
true`, `destructiveHint: false`, `idempotentHint: true`, `openWorldHint: false`): a host
may cache, repeat or auto-approve calls.

## Connect

```
URL:      https://mep.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://mep.hilir.app`) carrying scope **`mep:run`** — the single scope every route
and tool checks. A `401` = no/invalid credential; a `403` = verified caller lacking the
scope (fix the grant, do not retry); a `503` = the service is misconfigured or Access is
unreachable (fail-closed, never a fabricated identity).

Discovery (anonymous): `/.well-known/oauth-protected-resource` (RFC 9728). Health:
`GET /healthz` → `{"status":"ok","service":"hilir-buildingservices","tools":5,...}`.
Direct `/mcp` replies are capped at 12,000 characters; split large `walls_json` /
`roof_json` batches or use `POST /api/calc/<tool>` for the full result.

## The loop

1. **`mep_info` first** — version, modules, standards and the exact tool inventory.
2. **Pick the calculator** from the table below; read its tool description and
   `inputSchema` before calling (fields, units and JSON shapes are printed there).
3. **Call with explicit units.** SI throughout: areas m², U-values W/m²K, heat transfer
   W/m², temperature °C, pressure Pa (bar for sprinkler pressure), flow L/min. Complex
   arrays/objects are passed as JSON strings validated server-side.
4. **Report the basis with every number**: `standard` (and `engine` where present),
   `headline`, `status`, echoed inputs and every `warnings[]` entry. A `status: fail` is
   the answer; never round it away or present it as a pass.

## Reading a result

| Field | Meaning |
|---|---|
| `standard` | Code/edition or basis applied (e.g. `MS 1525:2019`, `MS 1910:2017`, `NFPA 13-2022`, `MS 1525:2019 Clause 8.1`, `ASHRAE Handbook — Fundamentals 2021`) |
| `engine` | Engine and pinned version where one is used (EnergyPlus 26.2.0, WNTR 1.5.0 / EPANET 2.2) |
| `headline` | One-line answer, safe to quote |
| `status` | `pass` \| `fail` \| `ok` — `fail` is a successful check whose answer is that the design fails |
| `warnings[]` | Failed or marginal checks and modelling caveats |
| `inputs`, `units`, `assumptions` | Echoed inputs, units and assumptions |

## The 5 tools

| Tool | Module | Use it for |
|---|---|---|
| `mep_info` | general | Version, modules, standards and tool inventory — call first |
| `ottv_rttv_check` | envelope | MS 1525:2019 OTTV and RTTV: `walls_json` (orientation, gross_area_m2, wwr, wall_u_value, window_u_value, solar_absorptivity, shading_coefficient) and/or `roof_json` (opaque_area_m2, skylight_area_m2, u_value, mass_class, orientation, slope_band, skylight fields) |
| `sprinkler_hydraulics` | fire | WNTR/EPANET network check: `standard` (default `ms1910`), `hazard_class`, `system_type` wet/dry, `sprinkler_area_m2`, `network_json`, optional overrides |
| `cooling_load_room` | cooling | EnergyPlus 26.2.0 single-room design-day peak sensible/total cooling load from `room_json` |
| `psychrometrics` | air | Moist-air properties from `dry_bulb_c`, `pressure_pa` and exactly one of `relative_humidity_pct` or `wet_bulb_c` |

All 5 names above are the server's `tools/list` as of writing; trust `tools/list` /
`mep_info` over this list when they disagree.

## Rules that bite

### Envelope (`ottv_rttv_check`)

- `walls_json` and `roof_json` are JSON **array strings**; up to 100 segments each. Supply
  at least one of them. `orientation` is north, northeast, east, southeast, south,
  southwest, west or northwest (abbreviations such as `N`, `SE` are accepted).
- OTTV per wall is $15\alpha(1-WWR)U_w + 6\cdot WWR\cdot U_f + 194\cdot OF\cdot WWR\cdot SC$;
  building OTTV is the gross-wall-area-weighted average and the limit is **50 W/m²**.
  `solar_absorptivity` ($\alpha$) is required; `shading_coefficient` is required when
  `wwr > 0`. Non-permanent shading is excluded from SC.
- RTTV is $(A_r U_r T_{Deq} + A_s U_s (5) + A_s SC (323\,OF))/(A_r + A_s)$; the limit is
  **25 W/m²** only when skylights exist. `mass_class` is `light` (<50 kg/m², $T_{Deq}=24$ K,
  roof U limit 0.4) or `heavy` (>50 kg/m², $T_{Deq}=20$ K, roof U limit 0.6). `slope_band`
  is `5-30`, `35-45`, `50-55` or `60-65`; interpolate in the standard for other angles.
- This checks only the MS 1525:2019 envelope clauses; it does not check lighting, ACMV
  equipment efficiency or energy management.

### Sprinklers (`sprinkler_hydraulics`)

- **Malaysia's standard is `ms1910` (default)**: MS 1910:2017, required by UBBL 1984
  By-law 228 (Amendment 2021) and aligned with EN 12845. `en12845` uses the same Table 3
  criteria. `nfpa13` is an optional alternative using NFPA 13-2022 Table 19.2.3.1.1; in
  Malaysia NFPA 13 requires prior JBPM approval and the result warns about it.
- **Hazard classes:** MS 1910 / EN 12845: `light`, `ordinary1`..`ordinary4`,
  `high_process1`..`high_process3`. NFPA 13: `light`, `ordinary1`, `ordinary2`, `extra1`,
  `extra2`. A class not tabulated for the chosen standard requires explicit
  `design_density_mm_min`, `design_area_m2` and `k_factor_lpm_sqrtbar` overrides.
- **Design criteria (MS 1910:2017 Table 3):** LH 2.25 mm/min over 84 m²; OH1 5.0 over 72
  (dry 90); OH2 5.0 over 144 (dry 180); OH3 5.0 over 216 (dry 270); OH4 5.0 over 360
  (dry not allowed); HHP1 7.5 over 260 (dry 325); HHP2 10.0 over 260; HHP3 12.5 over 260.
  K factors (Table 38): LH 57, OH 80, HHP 80/115 L/min/√bar. NFPA 13: 4.1 over 140, 6.1
  over 140, 8.1 over 140, 12.2 over 230, 16.3 over 230 (mm/min over m²); dry systems
  increase area by 30 %.
- **`network_json` shape:** `source` (`name`, `head_m` or `pressure_bar` + `elevation_m`),
  `junctions` (`name`, `elevation_m`), `pipes` (`name`, `from`, `to`, `length_m`,
  `diameter_mm`, `roughness_c`, optional `minor_loss`), `sprinklers` (`name`, `node`) and
  optional `design_nodes` (node names; default all sprinklers). Names use letters, digits,
  underscore, dot or hyphen (1–32 chars). The source is a fixed head, not a pump curve.
- **Required per head:** flow = `design_density_mm_min * sprinkler_area_m2`; pressure =
  `(flow / k_factor)^2`. Each design sprinkler discharges $Q=K\sqrt{P}$. The tool applies
  a stricter per-sprinkler check than MS 1910 Clause 12.4.1 (which uses the four most
  closely adjacent sprinklers), and fails when fewer design sprinklers are listed than
  `ceil(design_area_m2 / sprinkler_area_m2)`.
- **Velocity:** default `max_velocity_m_s = 10` (MS 1910 Clause 12.2.3 general limit);
  above 10 m/s fails, above 6 m/s warns for valve/flow-device screening. Pipe C values
  must be chosen from MS 1910 Table 22 (mild/galvanized steel 120, copper/stainless 140).
- **Not modelled:** pre-calculated pipe sizing tables (Clause 12.3), remote-area shape and
  location rules (12.4.2–12.4.3), equivalent lengths of fittings (Table 23), water-supply
  duration, tanks, pumps, control valve sets, or the Clause 12.4.1 four-sprinkler density
  check. This is a fully calculated-system check, not a complete MS 1910 design.

### Cooling load (`cooling_load_room`)

- MS 1525:2019 Clause 8.1.1 requires the ASHRAE Handbook procedures or an equivalent
  method; EnergyPlus 26.2.0 is used as the equivalent heat-balance simulation. Default
  outdoor design follows Clause 8.1.3: **33.3 °C dry bulb / 28.0 °C wet bulb** (the 2019
  revision; 2014 used 27.2 °C wet bulb). Default cooling setpoint is 24 °C (inside the
  recommended 24–26 °C range).
- `room_json` requires `length_m`, `width_m`, `height_m`. Optional: `wall_u_value` (1.5),
  `roof_u_value` (0.5), `floor_u_value` (1.5), `floor_adiabatic` (true),
  `ground_temperature_c` (26), `wall_solar_absorptance` (0.6), `roof_solar_absorptance`
  (0.6), `windows` (max one per wall: `wall`, `width_m`, `height_m`, `u_value`, `shgc`,
  `sill_m` 0.9), `lights_w_m2` (10), `equipment_w_m2` (15), `occupants` (default
  floor_area/10), `occupant_sensible_w` (75), `occupant_latent_w` (55),
  `cooling_setpoint_c` (24), `heating_setpoint_c` (20),
  `outdoor_air_l_s_per_person` (0), `infiltration_ach` (0), and `design_day` overrides.
- If `outdoor_air_l_s_per_person` is 0 the result warns that ventilation load is absent.
  Supply it for a design load with outdoor air. `design_day` accepts `max_db_c`,
  `wet_bulb_c`, `daily_range_k`, `wet_bulb_range_k`, `pressure_pa`, wind, solar tau,
  month/day and site coordinates; MS 1525 does not prescribe an hourly profile, so the
  daily ranges and pressure are stated assumptions.
- This is a single rectangular zone on one design day with constant gains, IdealLoads,
  no ducts, fans, chillers or central plant. It is not an annual energy or compliance
  model.

### Psychrometrics

- `dry_bulb_c` 0–60 °C; `pressure_pa` default 101325 (50000–120000 Pa). Give exactly one
  of `relative_humidity_pct` (0 < RH ≤ 100) or `wet_bulb_c` (0 to dry_bulb_c). Wet bulb
  and dew point are solved from ASHRAE Fundamentals 2021 Chapter 1 equations; no
  enhancement factor is applied. No specific Malaysian Standard prescribes these
  property formulas; MS 1525 refers to the ASHRAE Handbook for ACMV load procedures.

## Limits — state these honestly

- Advisory engineering calculations only. A qualified engineer must review and sign
  them. The service does not claim approval by BOMBA, JBPM, Suruhanjaya Tenaga or any
  local authority.
- Verify the exact paid MS 1525:2019 and MS 1910:2017 clause wording for a submission.
- No live CAD, BIM, document store or history: if the user needs a calculation kept,
  hand back the inputs + result in a document.
- Not yet available: multi-zone/floor cooling, water-supply sizing, duct sizing and room
  acoustics.

## How the figures are worked out

<https://www.hilir.app/methods/mep> explains, for people, the standards, formulas, limits
and assumptions behind the results. It is public and needs no sign-in. When someone asks
how a number was calculated or how far to trust it, answer from that page and give them
the link; put the link in any report that quotes a result.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server (Streamable HTTP, credential in the
  connector's auth header; API key → Header → `X-API-Key` with the estate key, or
  `Authorization` → `Bearer <key>`) and paste this skill's body into the agent's
  **Instructions** (or a Topic) as operating guidance.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403, the
  credential or its scope is wrong — ask the human; do not retry with a guessed key.
