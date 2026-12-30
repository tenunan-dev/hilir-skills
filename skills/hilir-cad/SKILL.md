---
name: hilir-cad
description: Generate engineering drawings and 3D solids through the JELAS CAD MCP server (cad.hilir.app) — PFDs, P&IDs, ISA-5.4 instrument loop diagrams, site plot plans, BS/MS building/MEP plans & GAs, coastal (BS 6349) & offshore (ISO 19902/19904) structures, foundations/scaffolding/prelims/slopes/retaining walls/MSMA drains/DID rivers, piping isometrics, electrical single-line diagrams and parametric solids, with deterministic material take-offs delivered as issued A3/A1 sheets (SVG/PNG/PDF), DXF, DEXPI or STEP/STL. Use it whenever the user asks to draw, sketch, generate, revise or export any engineering drawing or layout; asks for a material take-off (MTO), line list, equipment/door/column/civil schedule or an H&MB stream table; asks to issue several sheets as one set, or to compare two revisions; asks for DXF, DEXPI, STEP or STL output; or wants a parametric 3D part. Do NOT use it for electrical analysis (HILIR Electrical owns load-flow/short-circuit) or flowsheet simulation (DWSIM) — this service draws and counts, it does not solve those.
---

# JELAS CAD — drawing generation over MCP

`cad.hilir.app` is a headless drafting service (41 tools — `tools/list` is the live count):
you edit a **validated drawing document**;
the engines (pyDEXPI, ezdxf, build123d) produce the deliverables, and every render/export
composes a real drawing sheet. You never draw pixels — you place elements and connect them.
The authoritative deep reference is the server's own guide — **read
https://cad.hilir.app/agent-guide before a complex drawing**; this skill is the working
summary. Every tool is self-describing: trust the tool description over memory.

## Connect

```
URL:      https://cad.hilir.app/mcp        (streamable HTTP; initialize issues an
                                            Mcp-Session-Id every later call must send)
Headers:  Authorization: Bearer <credential>
```

The credential is an **estate credential** from access.hilir.app (OAuth token or agent
key), scope `cad:generate`. In this workspace it is normally already connected via the
**hilir-libraries plugin** — the tools appear prefixed
`mcp__plugin_hilir-libraries_hilir-cad__…` (after a cad redeploy the session may need a
MCP reconnect; see the plugin's diagnosing-mcp flow). A 401 = credential missing/invalid;
403 = valid credential but missing scope — fix the grant, not the token.

The initialize response carries server `instructions` — the at-connection summary of this
same loop (symbol_library first, valve-`"through"` discipline, type matrix, sheet/set
rules, MTO, outputs hygiene, honest limits); read it before your first tool call. This
skill and `GET /agent-guide` carry the deep detail on top of it.

## The core loop — always close it

`symbol_library(type) → drawing_create → element_add / line_add (run_add for iso) → drawing_validate → drawing_render / drawing_view → drawing_export`

1. **`symbol_library(type)` first, every type.** Allowed kinds, required fields, nozzle
   keys and the line fields are not guessable — `tank` N1/N2, `pump` S/D, `heat_exchanger`
   SI/SO/TI/TO, `column` TOP/FEED/BOTTOM, valves I/O, instruments none. The response also
   states `element_fields` (`attrs`, `package_boundary` w/d), `line_fields`
   (`stream_no`, `circuit`, `kind:"signal"`) and the sheet rule.
2. **Place on a grid you choose.** P&ID/diagram units vs civil/plot/iso metres — they do
   not convert. Flow left→right, one row per process line, ≥80 units between equipment
   (symbols run to 100 wide and 140 tall — lay out by each kind's `extent` from
   `symbol_library`, not by origin, or two 80-wide tanks 40 units apart clash), placing
   instruments outside their equipment's extent (e.g. clear of a 102-tall tank). Overlapping equipment/valve/instrument
   outlines are **rejected at write time** with both refs — boundary kinds
   (`package_boundary`, `circuit`, `sample_point`, `tie_in`, `off_page`, `battery_limit`)
   are exempt because they enclose equipment.
3. **Validate after every batch** (`drawing_validate`). Render/export **refuse** invalid
   drawings — that is deliberate, not a bug.
4. **Deliver:** `drawing_render` (svg/png/pdf, content inlined while the reply stays
   under 64 KiB) or `drawing_view` (PNG as an image in the conversation) for the user to
   see; `drawing_export` for the engineering format (DEXPI for pfd/pid, DXF for
   plan/ga/plot/iso/sld/loop).

## Working discipline

- **Valves are placed as elements but mounted on lines.** The valve sits at its drawn
  position; the line passing through it lists it in `"through": ["v1"]`. A valve is
  **never** a line endpoint — write-time rejection, live.
- **Signals follow ISA-5.1** (`"kind": "signal"`): routed orthogonally to symbol
  perimeters with optional `"tag"` & direction arrow. Optional `"signal_type"`:
  `electrical` (dashed), `process`/`impulse` (thin solid; auto-inferred between
  equipment, primary flow/temp elements or pipe taps and sensing instruments),
  `pneumatic` (`//`), `software`/`data` (repeating `o`), `hydraulic` (`L`),
  `capillary` (`X`), `wireless`/`electromagnetic`/`sonic` (`~~~`), or `mechanical`.
  Instrument bubbles accept `"location"` (`field` | `panel` | `local_panel` |
  `aux` | `dcs` | `dcs_aux` | `sis` | `sis_aux` | `computer`), `"alarms"`,
  `"sil"`, `"range"`/`"setpoint"`, and `"io_type"`; `control_valve` supports
  `"actuator"` (`diaphragm` | `piston` | `electro_hydraulic`), `"fail_action"`,
  `"handwheel"`, `"positioner"`/`"solenoid"`, and `"limit_switches"`.
- **ISO 10628-2 piping & ISO 128-20 / ISO 6412-2 / ISO 7519 / IEC 60617 sheets:** P&ID process piping supports `line_style` (`primary` `0.75 mm`, `secondary`/`utility` `0.45 mm`, `future` dashed) and `insulation` (`H`/`C`/`P`/`ET`/`ST`), control valve `fail_action` (`FC`/`FO`/`FL`), PSV `set_pressure`, and valve-clear deduplicated labels; plots/GAs/plans support ISO gridlines (`grid`), linear dimensions (`dimension`), circular `tank`s, `pipe_rack`s with bents, `bund` containment, `foundation`s, `window`s, `stair`s, and steel/concrete `column`s; piping `iso` automatically renders ISO 6412-2 North arrow, segment length dims, elevation callouts (`EL`), flow arrows, weld dots & end flanges; `sld` renders crossed-diagonal IEC circuit breakers, `ct`/`vt`/`relay`/`fuse`/`vfd`/`ups`/`battery`/`capacitor`/`surge_arrester`/`earth`/`junction`, and cable `tag`/`size` labels.
- **Each nozzle carries one line only.** Nozzle keys come from `symbol_library`, not you.
- **An instrument bubble prints its own tag.** `"PIC 1101"` renders `PIC` over `1101`
  *inside* the circle — never add a separate label element for an instrument.
- **Annotate, don't fake.** `off_page` names its partner sheet (`partner`), `tie_in`
  marks an existing connection, `circuit` demarcates a design circuit (its `letter`),
  `sample_point` carries the analyser service; a line's `stream_no` prints as `[S1]`.
- **Always supply `size` and `spec` on lines/runs** — they feed the MTO line-list columns,
  not just the sheet.
- **Errors carry the problem list** (`isError: true`). Fix the document, re-call. Never
  work around a rejection.
- **Revision workflow:** `drawing_open` → `element_update`/`line_add`/`run_update` →
  `drawing_validate` → `drawing_render` + `drawing_export`. `drawing_duplicate` for a
  revision-from-copy, `drawing_rename` to re-key a document (its deliverables follow),
  and `drawing_diff(name_a, name_b)` to write the revision note from evidence.
- **Read narrowly when the document is big:** `element_list(name, kind?)`, `line_get`,
  and `drawing_open` only when you need the whole document.
- **Testing on the live estate:** experiment only on `hilir-test*` drawing names and
  `delete_output`/`drawing_delete` them afterwards. Never touch production drawings
  (e.g. `gas-chill-pfd`).

## Type matrix

| type | element kinds | export |
|---|---|---|
| `pfd` | the process set (`tank`, `pump`, `heat_exchanger`, `column` with `internals`: `trays`\|`packed`\|`demister`, `compressor`, `vessel_*`, `air_cooler`, `fired_heater` with `style`: `box`\|`cabin`\|`cylindrical` + `FUEL`/`AIR`/`PILOT`, `boiler`, `hrsg` with `FUEL`/`BLOWDOWN`, `flare` with `style`: `elevated`\|`enclosed` + `PILOT`/`PURGE`/`ASSIST`, `reactor`, `mixer`, `splitter`, `filter`, `ejector`, `instrument`, `interlock`, `battery_limit`), the **O&G/LNG/power/fired/ACMV/utility/rotating/static set** (`burner`, `electric_heater`, `incinerator`, `waste_heat_boiler`, `indirect_bath_heater`, `air_preheater`, `flare_seal_drum`, `chiller`, `ahu`, `expansion_tank`, `three_phase_separator`, `deaerator`, `plate_fin_exchanger`, `steam_turbine`, `gas_turbine`, `expander`, `cooling_tower`, `condenser`, `fan`, `adsorber`, `pig_launcher`, `gas_engine`, `generator`, `exhaust_stack`, `scr_catalyst_bed`, `dry_radiator`, `basin`, `oil_water_separator`, `reciprocating_pump`, `diaphragm_pump`, `rotary_pump`, `submersible_pump`, `reciprocating_compressor`, `screw_compressor`, `blower`, `motor_driver`, `gearbox`, `centrifuge`, `kettle_reboiler`, `spiral_exchanger`, `double_pipe_exchanger`, `spherical_tank`, `floating_roof_tank`, `cyclone`, `silo`, `dryer`, `ko_drum`, `package_boundary`), **valves, specialties, custody & F&G** (`control`, `gate`, `ball`, `check`, `relief`, `motor_valve`, `solenoid_valve`, `damper`, `balancing_valve`, `pressure_regulator`, `choke_valve`, `breather_valve`, `eccentric_reducer`, `conical_strainer`, `expansion_joint`, `flexible_hose`, `spacer`, `drain_vent`, `coriolis_meter`, `ultrasonic_meter`, `gas_detector`, `flame_detector`, `smoke_detector`, `manual_call_point`, `beacon_horn`), **boundaries & annotations** (`spec_break`, `utility_station`, `off_page`, `tie_in`, `circuit`, `sample_point`), plus equipment design callouts (`duty`, `capacity`, `power`, `design_p`, `design_t`, `dimensions`) and line `stream_no` (ISO diamond) / `slope` | DEXPI XML+JSON, SVG/PNG/PDF |
| `pid` | the PFD set **plus** remaining valve/primary/specialty detail (`globe`, `butterfly`, `plug`, `needle`, `three_way_valve`, `orifice_plate`, `venturi`, `flow_nozzle`, `magnetic_flowmeter`, `vortex_meter`, `turbine_meter`, `rotameter`, `thermowell`, `blind`, `reducer`, `strainer`, `rupture_disc`, `steam_trap`, `flame_arrestor`, `silencer`), `level_gauge`, and typed bubbles (`transmitter`, `controller`, `indicator`, `analyzer`) | DEXPI XML+JSON, SVG/PNG/PDF |
| `plan` / `ga` | `wall` (`fire_rating`), `door` (`single`\|`double`\|`sliding`\|`roller`, `fire_rating`), `window`, `stair`, `room`, `lift`, `ramp`, `riser`, `sanitary`, `duct`, `diffuser`, `acmv_unit`, `fire_damper`, `sprinkler`, `fire_equip`, `fire_alarm` (`exit_sign` KELUAR), `utility_pipe`, `drain_trap`, `db`, `elec_point`, `column` (`concrete`\|`steel`), `foundation`, `strip_footing`, `raft_foundation`, `ground_beam`, `diaphragm_wall`, `borehole` (BS 5930), `pile`, `pile_cap`, `beam`, `bracing`, `platform`, `ladder`, `opening`, `section_cut`, `elevation`, `spot_elevation`, `trench`, `manhole` (`gl`/`il`), `scaffold`, `scaffold_tower`, `catch_fan` (BS EN 12811 / DOSH BOWEC), `formwork`, `falsework`, `hoarding`, `site_facility`, `silt_fence`, `fence`, `retaining_wall`, `surface_drain`, `gpt`, `north`, `scale_bar`, `grid`, `dimension`, `equipment`, `pad`, `label` (+ `tank`, `pipe_rack`, coastal & offshore `water_level`, `splash_zone`, `seabed_profile`, `wave_rose`, `revetment`, `breakwater`, `sheet_pile`, `seawall`, `outfall`, `raker_pile`, `dolphin`, `fender`, `bollard`, `scour_protection`, `tubular_member`, `mudmat`, `pile_sleeve`, `conductor_bay`, `j_tube`, `boat_landing`, `anode`, `helideck`, `crane_pedestal`, `padeye`, `fpso_hull`, `turret`, `floater_hull`, `mooring_line`, `subsea_riser`, plus slope/river `slope_batter`, `soil_nail`, `slope_protection`, `horizontal_drain`, `river`, `flood_bund`, `weir`, `wingwall` on `ga`) — metres | DXF, SVG/PNG/PDF |
| `plot` | `boundary`, `road`, `tank`, `pipe_rack`, `bund`, `foundation`, `strip_footing`, `raft_foundation`, `ground_beam`, `diaphragm_wall`, `borehole`, `pile`, `pile_cap`, `beam`, `platform`, `trench`, `manhole` (`gl`/`il`), `scaffold`, `scaffold_tower`, `catch_fan`, `formwork`, `falsework`, `hoarding`, `site_facility`, `silt_fence`, `fence`, `slope_batter`, `soil_nail`, `slope_protection`, `horizontal_drain`, `retaining_wall` (`rc_cantilever`\|`gravity`\|`gabion`\|`mse_wall`\|`contiguous_pile`\|`secant_pile`\|`counterfort`), `surface_drain`, `river` (`reserve_width`), `flood_bund`, `weir`, `gpt`, `wingwall`, `section_cut`, `elevation`, `spot_elevation`, `fire_equip`, `utility_pipe`, `drain_trap`, `elec_point`, coastal & offshore site/field set (`water_level`, `seabed_profile`, `wave_rose`, `revetment`, `breakwater`, `sheet_pile`, `seawall`, `outfall`, `raker_pile`, `dolphin`, `fender`, `bollard`, `scour_protection`, `tubular_member`, `mudmat`, `pile_sleeve`, `conductor_bay`, `j_tube`, `boat_landing`, `anode`, `helideck`, `crane_pedestal`, `fpso_hull`, `turret`, `floater_hull`, `mooring_line`, `subsea_riser`), `grid`, `dimension`, `equipment`, `pad`, `tie_in`, `north` (`true_north_deg`), `scale_bar`, `label` — metres | DXF, SVG/PNG/PDF |
| `iso` | **runs only** (`run_add`): 3D direction-list runs (`dir`: N/S/E/W/NE/NW/SE/SW/up/down or `vec:[dx,dy,dz]` skew triangles; optional `valve`/`valve_tag`, `support`, `weld:"FW"`, `spool`, `slope`, `show_coords` per run/segment) with auto North, dims, ELs & weld dots | DXF, SVG/PNG/PDF |
| `sld` | `bus`, `transformer` (`kva`, `vector_group`, `impedance`), `breaker` (`drawout`, `rating`), `switch` (`H\|V`), `fuse`, `ct`, `vt`, `relay`, `vfd`, `ups`, `battery`, `capacitor`, `surge_arrester`, `rcd` (`RCCB\|RCBO\|ELCB`, `rating`, `sensitivity`), `ats`, `meter` (`kWh`), `earth`, `junction`, `motor`, `generator`, `source`, `load`, `label` + tagged/sized cable lines | DXF, SVG/PNG/PDF |
| `loop` | ISA-5.4 loop diagram: `zone`, `junction_box`, `field_device`, `control_valve`, `terminal_strip`, `barrier` (IS), `io_card`, `power_supply`, `dcs_block`, `earth`, `label` + shielded twisted-pair/pneumatic wiring | DXF, SVG/PNG/PDF |
| — | parametric solids via `solid_create` (14 kinds): `box`, `cylinder`, `pipe_spool`, `flange`, `plate`, `pressure_vessel`, `elbow`, `tee`, `reducer`, `i_beam`, `baseplate`, `tubular_node`, `padeye`, `mudmat` → STEP+STL+metrics | STEP/STL |

A **detailed PFD** is the normal deliverable: process equipment *and* the control,
on/off, check and relief valves a licensor package shows. The split that remains is
instrumentation detail — the extra valve styles and typed bubbles are `pid` only.

Key recipes live in the agent guide §5; the field lists above plus `symbol_library` cover
the rest. Two traps worth naming: on a flange, `bolt_circle` is a **radius** while
`bolt_circle_dia` is the PCD — give one, not both. Doors do **not** cut walls (Phase B):
draw the wall in two segments and place the door in the gap.

## The sheet

Every render and export composes a real sheet — the document is the content, the frame is
presentation, so DXF and DEXPI keep model coordinates while SVG/PNG/PDF get the sheet.

- **Paper:** **A3 landscape by default**; A1 with
  `drawing_set_title_block {"sheet_size": "A1"}` (any other value is refused). Content is
  scaled to fit the drawing area, centred, and clipped there, so nothing paints over the
  title block.
- **Frame:** double border (20 mm binding edge, 10 mm elsewhere), zone grid (one zone per
  ≤50 mm — 8×6 letters/numbers on A3), ISO-7200-style title block (180×59 mm) with
  project, dedicated client row, drawing no, revision, sheet, scale, drawn/checked/approved, date.
- **Revision table:** `title_block.revisions`, a list of `{rev, date, description, by}`.
- **Notes:** `title_block.notes` (wrapped into the notes area).
- **Stream table:** see below — it prints one row per supplied stream in the table band.
- A PDF export lands on the true paper size (A3 = 1190.55 × 841.89 pt).

Deliver the sheet, not a bounding box: `drawing_view` for the user to see it,
`drawing_export(fmt="pdf")` for the issue copy.

## Material take-off (MTO)

`mto_extract(name)` is computed **server-side from the validated document** — never
recompute it yourself; it cannot drift from what was validated.

- pfd/pid → line list (tag/size/spec/from/to), valve counts by kind, `equipment` (including
  `duty`, `capacity`, `power`, `design_p`, `design_t`, `dimensions`), and the
  instrument registers: `instruments` (`function`/`loop` parsed from the tag, plus any
  `attrs`), `analysers` (`measured_property`, `service`), `flowmeters` (`purpose`, `type`,
  `accuracy`, `criticality`), `design_circuits` (lines carrying a `circuit`).
  `pipe_length_m: null` — a schematic has no lengths. Buckets follow the symbol registry,
  not the kind spelling: typed bubbles (transmitter/controller/indicator/analyzer) are
  `instruments`, and blind, strainer, conical_strainer, orifice_plate, rupture_disc, reducer,
  eccentric_reducer, expansion_joint, flexible_hose, spacer, and drain_vent are `valves`.
- iso → pipe length per run + auto-counted elbows (one per direction change, by angle: `elbow_90`, `elbow_45`) +
  `field_weld`/`support_*` items + the `fittings`/`valves` you declare on the run
  (at `run_add` time or later via `run_update`).
- plan/ga/plot → wall centreline metres, door/column/pile/room schedules, `ductwork`,
  `utility_pipes`, `building_services` (sanitary/ACMV/fire/plumbing/electrical counts),
  `steel_beams`, `tubular_steel`, `tubular_steel_total_mt`, `anodes`, `coastal_works`,
  `sheet_piles`, `mooring_lines`, `subsea_risers`, `marine_offshore`,
  `concrete_volume_m3`, `rebar_est_kg`, `scaffolding`, `formwork_area_m2`, `falsework`,
  `preliminaries`, `slope_works`, `retaining_walls`, `surface_drains`, `river_works`,
  `platform_area_m2`, `trench_length_m`, `fence_length_m`,
  equipment footprints, site/road areas. sld → equipment counts + cable route length.
- `fmt:"csv"` writes `<name>-mto.csv` (downloaded via `get_output`); it carries one section
  per register above.

Honest boundary: fabrication-grade MTO (gaskets/bolts by flange spec, weld counts) still
needs commercial ISOGEN — this gives the line list, lengths, elbows and declared items.

## Sets, stream register, revision diff

- **H&MB stream register.** `drawing_set_stream_table(name, streams_json)` attaches the
  register the sheet prints — **supplied** data, not solved by this service: one row per
  stream, columns `id`, `name`, `phase`, `T`, `P`, `kg/h`, `kmol/h`, `m3/h`, `Nm3/h`, `MMSCFD`,
  `MW`, `density`, `vapor_frac`, `enthalpy` then every
  `composition` key in register order. Values are scalars; composition is the only object.
  Duplicate ids and nested values are refused. Pass `[]` to clear it.
- **Sheet sets.** `sheet_set_create(name, sheets_json, title?, namespace?)` orders member
  drawings as an issue set, stamps `sheet n/N` into each member's title block, and builds
  the index + legend (from the symbol categories actually used).
  `sheet_set_validate(name)` checks each sheet by its own engine, tag uniqueness inside the
  set namespace (a different namespace may reuse tags), reciprocal `off_page` connectors
  and unique `stream_no` across the set — and names the offending sheet. A partner may be
  the drawing name, `2`, `2/5` or `Sheet 2`.
- **Revision note.** `drawing_diff(name_a, name_b)` returns added, removed and changed
  elements/lines/runs with the field values on both sides, plus document-level changes
  (title, title block, stream register) — the evidence for a revision note.

## Retrieval & work-dir hygiene

Every writer returns the artifact **content** in its result while the **whole reply stays
under 64 KiB** (with `sha256`). Above that, the entry is metadata only — `filename`,
`bytes`, `mime`, `sha256`, `content_omitted` — plus a `hint`; fetch it with
`get_output(filename)` in 64 KiB chunks (bare filenames only, never a path; hard read
ceiling 64 MiB). **STL is always returned by reference** by default — a mesh is large and
rarely wanted inside a reply; the STEP still inlines when it fits the budget.

`list_outputs()` inventories deliverables with a namespaced owner (`drawing:<name>` /
`solid:<name>`) and an `orphan` flag. Attribution is the manifest entry, or — for files
that predate owner tracking — a stem matching a live drawing (`<name>.*`,
`<name>-mto.csv`); those are recorded on the next `list_outputs` and are **not** orphans.
`delete_output` removes one; **`prune_outputs(dry_run=True)` first, then
`dry_run=False`** to clear leftovers — a live drawing's files are never swept while the
drawing exists. `drawing_delete` removes the drawing's own outputs by default.

## Failure → action (top cases)

| You see | Do |
|---|---|
| `has no nozzle 'x'` | `symbol_library(type)`; use a listed nozzle key |
| `kind 'x' not allowed on <type>` | it is detail for another type — `pid` for the extra valve styles and typed bubbles |
| `cannot render/export invalid drawing` | `drawing_validate`, fix the listed problems |
| valve used as line endpoint / dangling ref | valves go inline via `"through"`; endpoints must be equipment nozzles or points |
| `export format 'x' not supported for <type>` | pid/pfd → `dexpi`; plan/ga/plot/iso/sld/loop → `dxf`; any → `svg`/`png`/`pdf` |
| `element 'x' is referenced by lines …` | `line_delete` those lines first |
| `sheet_size must be one of ['A1', 'A3']` | fix the title-block field, not the render call |
| `off-page … has no reciprocal connector` | add the matching `off_page` on the partner sheet |
| `tag 'X' appears on sheet 1 … and also on sheet 2` | rename one; tags are unique inside the set namespace |
| `bolt circle too small/too large` | `bolt_circle` is a radius; use `bolt_circle_dia` for PCD |
| `filename must be a bare file name` | `get_output`/`delete_output` take a filename, never a path |
| 401 / 403 | re-authenticate / fix the `cad:generate` grant |

## Limits — state these honestly to the user

- **No auto-layout**: you choose every coordinate — nothing places symbols for you.
  Overlapping outlines are refused at write time, but no clash-checking beyond the
  symbols you place is done for you.
- No wall/door boolean cuts, no dimension chains, no P&ID label collision avoidance.
- Isometrics are sketch-grade (direction-list projection, not fabrication isos).
- DEXPI export is structural (validated); property sets/classes are Phase B.
- The sheet is an A3/A1 frame with title block, revision table, notes and the stream
  table — there is **no BOM ballooning and no revision cloud**. Metric drawings
  (`plan`/`ga`/`plot`) honour a fitting `1:N` scale or auto-compute a standard scale with
  a `scale_warning`; schematics and isometrics remain `NTS` unless set.
- `drawing_validate` checks structural validity and PFD/P&ID connectivity (floating lines
  and unmounted valves are `INVALID`; single open stubs, unused nozzles and off-path
  valves return `VALID (with warnings)`).
- The stream table and the MTO registers are **supplied/derived data**; this service does
  not solve mass or energy balances — DWSIM does.
- **SLD draws and counts only** — sizing, protection coordination, arc flash and
  short-circuit results belong to HILIR Electrical.

## All 41 tools (by family)

- Discover: `symbol_library`, `drawing_list`
- Author: `drawing_create`, `drawing_open`, `drawing_duplicate`, `drawing_rename`,
  `drawing_delete`, `element_add`, `element_update`, `element_delete`, `element_list`,
  `line_add`, `line_update`, `line_delete`, `line_get`, `run_add`, `run_update`,
  `run_delete`, `drawing_validate`
- Deliver: `drawing_render`, `drawing_view`, `drawing_export`, `mto_extract`,
  `drawing_set_title_block`, `drawing_set_stream_table`
- Sets & revisions: `sheet_set_create`, `sheet_set_validate`, `drawing_diff`
- Import: `drawing_upload_start`, `drawing_upload_chunk`, `drawing_upload_finish`,
  `drawing_upload_abort`, `drawing_import`, `drawing_import_render`, `drawing_import_view`,
  `sld_import_network`
- Solids: `solid_create`
- Outputs: `list_outputs`, `get_output`, `delete_output`, `prune_outputs`

## Chaining the estate

- **DWSIM** mass/energy results (stream sizes, equipment) → become PFD/P&ID tags, the
  `drawing_set_stream_table` register, and `solid_create` vessel shells.
- **HILIR Electrical** — author and study the network at `https://ele.hilir.app/`, then draw the SLD; or import a
  validated HILIR Electrical network straight in via `sld_import_network` (nodes+edges).
- **hilir-mygis** site facts / measured boundary coordinates → `plot` type; note the
  boundary coordinates are *your input* — no connector supplies lot geometry.
- **hilir-5mresources** man-hours and cost norms take the MTO quantities from `mto_extract`
  as their quantities.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server as a custom connector (Streamable
  HTTP, credential in the connector's auth header), and paste this skill's body into the
  agent's **Instructions** (or a Topic) as operating guidance.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows below still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
