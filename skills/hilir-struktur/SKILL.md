---
name: hilir-struktur
description: Analyse structures and run Eurocode design checks through the HILIR Struktur MCP server (struktur.hilir.app) — 85 tools for 3D frames, slabs and walls; concrete, steel, composite, fire, class-4 and joint checks; footings, piles, raft, retaining systems, walls and slopes; earthquake detailing and pushover; wind, wind fatigue, wave impact, marine mooring and offshore jackets/floaters; road and railway bridges, time history and dynamic wind; jetties and breakwaters; bar bending schedules; and sewers, storm drains, detention, culverts, hydrograph routing and earthworks to Malaysian guides. Use when the user asks to analyse or size a structure, foundation, bridge, jetty, jacket or floater, check a member or connection to Eurocode, schedule rebar, size a sewer, drain, OSD tank or culvert, compute cut and fill, or produce a calculation sheet.
---

# HILIR Struktur — structural analysis and Eurocode checks over MCP

`struktur.hilir.app` analyses 3D structures and checks them, mainly to the Eurocodes, with
NORSOK, API and ABS rules offshore. Models are stored as projects with numbered revisions,
and every analysis and check is kept as a record with hashes.

The default code basis is the **EN recommended values** (`en-recommended`). The pack
**`ms-na`**, chosen in `project_create` with `code_pack`, holds the Malaysian National Annex
values that were found (MS EN 1990, 1992-1-1 and 1993-1-1, read from SCIA's annex pages, not
the annexes): expressions 6.10a and 6.10b, alpha_cc 0.85, wind psi0 0.5. Elsewhere it keeps EN
values, and `code_pack_info` says which. **No result is a statement of compliance with MS EN**:
say so with the answer.

## Connect

```
URL (compact Copilot Studio): https://struktur.hilir.app/mcp/copilot   (struktur_tools, struktur_call, struktur_result)
URL (full MCP):               https://struktur.hilir.app/mcp
Function endpoints:           /mcp/model, /mcp/design, /mcp/ground, /mcp/bridges, /mcp/marine, /mcp/offshore, /mcp/civil
Headers:                      Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The full `/mcp` endpoint lists all 85 tools. The compact `/mcp/copilot` profile exposes three plain
tools: `struktur_tools` lists every tool and with `tool` returns its schema and example;
`struktur_call({tool, arguments_json})` runs any tool; `struktur_result({cursor})` continues large
results until `done`. The function endpoints list only their own 15–30 tool allowlist and share the
same projects, revisions and records; every endpoint checks the `struktur:run` scope.

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://struktur.hilir.app`) carrying the scope **`struktur:run`**, the single scope
every tool checks. `401` = missing or invalid credential; `403` = valid credential without
the scope (fix the grant, do not retry).

Open without a credential: `GET /healthz`, `/llms.txt` (the operating guide) and
`/.well-known/oauth-protected-resource`. Projects are private to the account.

## Units and signs

Metres, kN, kNm, kN/m and kPa; section sizes in **mm**; strengths in MPa. Global Z is up, so
**gravity loads are negative Z**. Axial tension is positive, and so is sagging major-axis moment.

## The loop

1. **`get_capabilities`** once: analysis types, checks, what is missing, size limits.
2. **`project_create`** (`test: true` for throwaway work). It starts at revision 1.
3. **Build the model**: `frame_generate` for a regular building, another generator from the
   table of routes, or `get_model_schema` and `model_apply` for anything else.
4. **`combinations_generate`**, then **`model_validate`**. Fix every error before analysing.
5. **`analysis_run`**. Short runs answer at once; otherwise poll `analysis_status` with the
   `record_id` (it can wait up to 45 seconds).
6. **`results_get`** for forces, reactions and displacements.
7. **`member_check`** or **`panel_check`** on that `record_id`, then `service_check`.
8. **`calc_sheet`** for the calculation sheet; `export_payload` for drawings and quantities.

`get_model_schema` with a `tool` name returns that tool's full argument schema. Use it
before the larger tools: the descriptions in `tools/list` are shortened.

## Routes by type of structure

| Structure | Order of calls |
|---|---|
| Building frame | `frame_generate` (`slab_thickness` adds slabs) → `combinations_generate` → `analysis_run` → `member_check`, `panel_check` → `service_check` |
| Foundation | `combinations_generate` with `include_geo` → `analysis_run` → `footing_check` or `pile_check` (`record_id` and node, or typed loads) |
| Earthquake | `analysis_run` with `response_spectrum` and `seismic` → the usual checks → `results_get` view `seismic` for drifts |
| Tall building | `stages_generate` → `analysis_run` staged; for wind, modal analysis → `tall_building_wind` → its level forces back as load cases |
| Jetty | `jetty_generate` → `wave_loads_generate` → `combinations_generate` → `analysis_run` → `member_check`, `pile_check`; ship loads from `berthing_check`, `mooring_check` |
| Seawall or breakwater | No model: `rock_armour_check`, `wave_overtopping`, `caisson_wave_check`, `caisson_floating`, `scour_check`, `slope_check` |
| Girder bridge | `girder_bridge_generate` → `prestress_generate` → `traffic_loads_generate` → `combinations_generate` → `analysis_run` → `prestressed_girder_check` |
| Cable bridge | `cable_bridge_generate` → `analysis_run` nonlinear with the tuning it returns → `model_apply` with `cable_lengths_from` → `traffic_loads_generate` with state `DEAD` → `combinations_generate` → `analysis_run` nonlinear → `cable_check`; modal and `bridge_deck_wind` for wind |
| Jacket | `jacket_generate` → `wave_loads_generate` → `combinations_generate` with rules `norsok` → `analysis_run` nonlinear → `tubular_member_check`, `tubular_joint_check`, `offshore_pile_check`; `jacket_fatigue_check` separately |
| Floater | No model: `floater_stability` → `floater_mooring_check` without loads → `floater_motions` with that record → `floater_mooring_check` with loads and offsets |
| Gravity base | `floater_motions` with `fixed` for wave forces → `gravity_platform_check` |
| Pushover | plane steel frame in the model → `pushover_analysis` with `gravity` cases held and `lateral` cases pushed |
| Rebar take-off | `bar_schedule` (BS 8666 shape codes) → masses to `hilir-5mresources` |
| Sewerage | `sewer_design` (MSIG) for the network → `pump_station_design` for a pumping station and rising main |
| Stormwater | `storm_drain_check` (MSMA IDF and rational method) → `osd_design` for on-site detention → `culvert_check` (HDS-5) at crossings |
| Earthworks | `earthworks_volume` between surveyed ground and a platform or design surface |

## The 85 tools

- **Discovery (3):** `get_capabilities`, `get_model_schema`, `code_pack_info`
- **Projects (5):** `project_create`, `project_list`, `project_open`, `project_archive`
  (hide or restore), `project_purge` (permanent; a real project needs `confirm` = exact name)
- **Model (7):** `model_apply`, `model_edit` (one item at a time), `model_validate`, `combinations_generate`, `stages_generate`, `results_summary`, `project_compare`
- **Generators (5, each replaces the model):** `frame_generate`, `jetty_generate`,
  `girder_bridge_generate`, `cable_bridge_generate`, `jacket_generate`
- **Loads (7):** `wind_pressure`, `seismic_spectrum`, `wave_conditions`,
  `wave_loads_generate`, `traffic_loads_generate`, `prestress_generate`, `railway_traffic_generate`
  (EN 1991-2 LM71/SW/0/SW/2 span effects and dynamic factor)
- **Analysis and output (7):** `analysis_run` (`linear`, `second_order`, `nonlinear`, `staged`,
  `modal`, `response_spectrum`), `analysis_status`, `results_get`, `run_record`, `calc_sheet`,
  `export_payload`, `time_history_analysis` (linear SDOF Newmark from an accelerogram)
- **Members and joints (12):** `section_properties`, `member_check` (`rc_beam`, `rc_column`,
  `steel`), `panel_check`, `service_check`, `connection_check`, `cable_check`, `composite_beam_check`
  (EN 1994-1-1 simply supported steel-concrete beam: studs, degree of connection, plastic bending),
  `fire_check` (EN 1993-1-2 unprotected steel standard fire: heating, critical temperature, bending),
  `seismic_detailing_check` (EN 1998-1 DCM/DCH detailing screening), `class4_section_check` (EN 1993-1-5 plate effective width),
  `section_library` (standard IPE/HE/UB/UC section properties) and `wind_fatigue_check` (Weibull wind fatigue screening)
- **Ground (7):** `footing_check`, `pile_check`, `retaining_wall_check`, `sheet_pile_check`,
  `slope_check`, `raft_check` (rigid raft bearing and elastic settlement screening),
  `retaining_systems_check` (MSE/soil-nail external stability screening)
- **Dynamic wind (3):** `tall_building_wind`, `slender_structure_wind` (stacks, flares,
  masts), `bridge_deck_wind`
- **Prestressed girders (2):** `prestressed_girder_check` (cast in place, post-tensioned),
  `precast_girder_check` (typed moments, optional slab cast on top)
- **Marine and coastal (8):** `berthing_check`, `mooring_check`, `rock_armour_check`,
  `wave_overtopping`, `caisson_wave_check`, `caisson_floating`, `scour_check`, `wave_impact_check`
- **Offshore (10):** `tubular_member_check`, `tubular_joint_check`, `offshore_pile_check`,
  `jacket_fatigue_check`, `fatigue_check` (one steel detail of any structure),
  `gravity_platform_check`, `floater_stability`, `floater_motions`, `floater_mooring_check`,
  `dynamic_mooring_check` (SDOF mooring surge screening)
- **Pushover and rebar (2):** `pushover_analysis`, `bar_schedule`
- **Drainage and earthworks (7):** `sewer_design`, `pump_station_design`, `storm_drain_check`,
  `osd_design`, `culvert_check`, `earthworks_volume`, `hydrograph_routing_check` (level-pool pond routing)

Trust `tools/list` over this list when they disagree.

## Reading a check

| `status` | Meaning |
|---|---|
| `pass` / `fail` | Everything that matters was checked |
| `incomplete` | Something that matters was **not** checked; `not_checked` says what. Never report it as a pass |
| `design_output` | The tool sized steel that nobody has confirmed. Choose real bars, send them back, and get a pass or fail |

Always pass on `not_checked`, `outside_scope`, `assumptions` and the code pack basis.

## Rules that bite

- **Every edit names `base_revision` and makes a new revision.** A `conflict` error means
  the model has moved on: open the project again and reapply. Generators and
  `combinations_generate` also raise the revision, so use the number they return.
- **Generators replace the whole model.** Run them first, then edit.
- **Never invent site data.** Soil values, ground acceleration, water levels, waves, currents
  and special vehicles come from the user's investigations or the authority: ask. If you used
  `wave_conditions` in place of a metocean study, say so.
- **Concrete checks need `cover`**, and effective length factors are yours to choose.
- **Preloaded bolts:** `connection_check` takes `preload` for a `fin_plate` or `end_plate` with
  8.8 or 10.9 bolts. Category B (no slip in service) needs service loads too; category C is no
  slip at the ultimate limit state. Ask for the friction class, or a tested slip factor, and the
  hole type: never assume them. Only normal round holes are covered, and laps, splices and
  column bases take no preload.
- **Drainage inputs are the designer's:** population equivalent, runoff coefficients, the
  rainfall station (or its IDF constants), region and terrain for OSD, and every level. Levels
  come from a survey: `earthworks_volume` refuses anything but a ground or lidar survey, and
  mygis elevation is never good enough. Sewer flows are those of MSIG Volume I (2025): 210 L per
  person per day and peak constant 3.4. For a design approved on the 2009 edition pass `criteria`
  with 225 and 4.7, and say which edition was used.
- **On-site detention:** ask whether the site is in a town of MSMA Table 5.A2 and pass `town`. The
  smaller discharge and the larger storage govern, so leaving it out can be unsafe.
- **Pushover** is for plane steel frames, first order. Pass on its warnings: a hinge above 25%
  of Npl means the real collapse load is lower.
- **Waves on members take Hmax, not Hs.**
- **EN 1997-1 needs three load sets.** Without `include_geo`, the ground checks lack theirs.
- **`second_order` refuses loads above the elastic critical load.** That is a finding about
  stability, not a tool fault.
- **Too many combinations?** Name the ones that matter in `combinations`.
- **Cables:** use `nonlinear` or `staged`. A modal analysis needs `nonlinear.state`.
- **Long checks run as jobs.** `jacket_fatigue_check` and `floater_motions` may answer with a
  `record_id` and status `queued` or `running`. Poll `analysis_status` with it: once the job is
  done it returns the whole check, with `run: completed` and `status` as the verdict.
- **Floater panels:** `floater_motions` uses about 700 panels by default, at most 1,500, and at most
  1,000 with `points` above water (the air gap). Run it again with a different `panels` when a
  natural period lies near the waves, and report both.
- **Jacket fatigue** uses the stress concentration factors of DNVGL-RP-C203 (2016) Appendix B and
  the ABS T curves. Results from before version 0.7.1 (2026-12-20) had uncorrected factors: run
  them again.

## Limits — state these honestly

- A design aid: the responsible engineer checks and signs the design.
- 3,000 nodes, 5,000 members, 800 panels and 250 combinations.
- Material stays linear in `analysis_run`: no yielding or cracking; only a linear SDOF time history is offered. Pushover
  covers plane steel frames only. No fire design, class 4 steel sections, or seismic ductile detailing.
- No stiffened or hollow-section steel joints.
- Drainage: steady peak flows (no sewer surcharge), culverts full at the outlet, earthworks without
  batters; `hydrograph_routing_check` routes a user inflow through user storage/rating curves only.
- `fire_check` is EN 1993-1-2 unprotected steel section bending only (no protected steel, buckling or concrete fire).
  `class4_section_check` screens one plate; `seismic_detailing_check` screens EN 1998-1 geometry and hoop rules only;
  `retaining_systems_check` is external stability of an MSE/soil-nail block only (no internal pull-out or global stability).
- Concrete is uncracked unless you set `stiffness_factor`, and no initial sway imperfection
  is added: apply equivalent horizontal loads yourself.
- Offshore: fatigue steps regular waves through a linear structure (no wave spectra). Floater
  motions are linear, with no slow or mean wave drift: give those forces to
  `floater_mooring_check` as `loads`. Moorings are static, stability is intact only (for damage,
  run it again without the flooded space), and gravity bases have no pore pressure build-up.
- `get_capabilities` lists everything under `not_available` and `simplifications`. Read both
  before promising a check.

## Working with the other Hilir apps

You carry the data between servers; none of them call each other.

- **Site, terrain and metocean screening**: `hilir-mygis`. It has no soil investigation data.
- **Drawings**: send the `export_payload` elements to a `ga` drawing in `hilir-cad`.
- **Quantities and cost**: send the concrete, formwork and steel quantities to `hilir-5mresources`.

## How the figures are worked out

<https://www.hilir.app/methods/struktur> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- The default values are the Eurocode recommended ones. The Malaysian set is partly filled and came from secondary sources.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add `https://struktur.hilir.app/mcp/copilot` as the MCP server
  (Streamable HTTP, API key header `Authorization: Bearer <credential>` or `X-Api-Key:
  <credential>`). Use `struktur_tools`, `struktur_call` and `struktur_result`; paste
  `docs/COPILOT-AGENT.md` (or this skill's body) into the agent's **Instructions**. For direct
  tool calling add one function endpoint (e.g. `/mcp/design`) instead. Keep the enabled tool set
  small; a smaller, purpose-specific agent is more reliable.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows above still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
