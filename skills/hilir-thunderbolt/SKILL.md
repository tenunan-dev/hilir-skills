---
name: hilir-thunderbolt
description: Electrical power-systems calculation engine over the hilir-thunderbolt MCP server — a single-line-diagram data model with AC load flow, IEC 60909-0 short circuit, cable ampacity and voltage-drop checks, cable selection from five makers' catalogues, IEC 60255 protection coordination and relay time settings, panel phase balancing, static motor starting, N-1 contingency, IEEE 1584-2018 arc flash, SLD export, and estate project storage (append-only revisions, archive, name-confirmed purge). Use when a task involves buses, transformers, cables, cable sizing, fault levels, voltage drop, breaker or relay settings, panel phase balance, incident energy, or single-line diagrams — and state the study case (3ph/2ph, max/min) with every fault figure.
---

# hilir-thunderbolt — electrical studies over a network document

> **Legacy endpoint.** `thunderbolt.hilir.app/mcp` (35 tools, including Worker-served project storage) remains live. The successor family is HILIR Electrical at `ele.hilir.app`: `hilir-ele-model` (authoring), `hilir-ele-grid` (load flow/fault/harmonics/transient) and `hilir-ele-equipment` (cables, protection, motors, arc flash).

One MCP server, 35 tools (30 engine + 5 Worker-served project tools). The server
computes from a network document you author as data; nothing is inferred from a
picture you did not specify. Call `get_capabilities` first — it lists what is
implemented, what is deliberately NOT, the refusal conditions, and the unit of
every field.

## 1. Authoring loop (stateless)

Authoring tools (`create_network`, `add_bus`, `add_source`, `add_transformer`,
`add_cable`, `add_load`, `add_motor`, `add_breaker`, `update_element`,
`remove_element`, `set_assumptions`) are **stateless**: each takes the whole
`network` document and returns the modified one. **Thread the returned document
into the next call** — the reply is a wrapper `{ok, network, assumptions}`, so
pass `network` onward or the solver refuses with
`invalid_network: Extra inputs are not permitted`. The engine stores nothing
itself.

- Start from `get_example_network` (a known-valid shape — `radial_lv`,
  `mv_ring`, `gen_utility`; `list_example_networks` for the catalogue) or
  `create_network`, then change the values. Buses first — everything attaches
  by bus id.
- Batch edits: `apply_changes` threads the document internally in one round-trip.
- A field you cannot name: `get_network_schema` gives the field-level schema.
- Ratings are nameplate values, not study results. Nameplate vs bus voltage
  mismatches are reported as notes (the result is then scaled by the tap
  ratio) — relay those notes, they change the answer.

## 2. Before any study

`validate_network` first: zero solver cost, catches dangling references,
duplicates, unreachable nodes. Its `notes` are not errors — they are warnings
that change the answer and must reach the user. A refusal (`ok:false`) means the
document cannot be solved at all; fix it before paying for a study call.

## 3. Studies and their gotchas

| Tool | Returns | Non-negotiable care |
|---|---|---|
| `run_loadflow` | bus voltages, branch loading, losses, violations | Report nothing if `converged:false`. Loading is measured against **derated** ampacity — a cable with no `max_i_ka` is reported `n/a`, never invented. |
| `run_shortcircuit` | IEC 60909 I_k″, i_p, I_th, S_k″ per bus | State **fault type (3ph/2ph/1ph) and case (max/min) with every figure**. Use max to size switchgear, min to check protection will still operate. |
| `run_cable_check` | derated ampacity utilisation + voltage drop | A check of the cable you declared; to choose a size use `select_cable`. `null` in a check means "data absent", never "passed". |
| `select_cable` | smallest size in one maker's catalogue that passes current, voltage drop and short circuit, with the check that decided it and the printed page | One maker per call, chosen with `maker`. See "Cable selection specifics" below. |
| `run_coordination` | series-pair selectivity on IEC 60255 curves | The 0.2 s margin is a **design default, not a standard**. Devices that cannot be evaluated are listed in `unchecked` with the reason — never silently dropped. |
| `suggest_relay_settings` | smallest time multiplier per upstream device that keeps the margin | `margin_s` is required and comes from the user, as do curve and pickup. Holds for the one fault type and case given. Suggestions only — the document is not changed. |
| `balance_panel_phases` | phase per single-phase load; imbalance before and after | Takes a **list of loads, not a network**. `before` is `null` unless every load says which phase it is on now. Neutral current and harmonics are not calculated. |
| `run_motor_start` | static locked-rotor voltage dip | **Not a dynamic starting study** — no acceleration, inertia, or time-to-speed. Say so when quoting the dip; the 15 % limit is a usual DOL design target, not a standards claim. |
| `run_contingency` | N-1 over cables, transformers, optionally sources | Single outages only — N-2 is not implemented. |
| `run_arc_flash` | IEEE 1584-2018 incident energy + AFB | Needs the breaker document's `arc_flash` block, set through `add_breaker`'s `arc_flash_*` arguments (`configuration`, `gap_mm`, `working_distance_mm`, enclosure `height/width/depth`, optional `clearing_time_s`). Without it the breaker is listed in `skipped`, not computed. Refused for DC and >15 kV. |

### Short-circuit specifics

- **1ph needs zero-sequence data on every element on the fault path** (`x0x_ratio`/
  `r0x0_ratio` on the utility, `r0/x0/c0` on cables, `vk0/mag0/si0` on transformers).
  It is refused, never approximated, until present — a Dyn11 blocks zero sequence
  between LV and HV. A transformer's `vector_group` (e.g. `Dyn11`) is accepted as
  written: the clock number sets the phase shift and the letters form the
  zero-sequence group, so do **not** strip the number yourself or replace `Dyn11`
  with a guessed group.
- `case='min'` needs `ssc_min_mva` on every utility source; a generator-only
  network cannot do short circuit (a utility infeed with `ssc_mva` is required);
  a generator needs `rdss_ohm`. All refused rather than guessed.
- For `1ph` only `ikss_ka` is produced — quote I_k1 alone; i_p, I_th, S_k″ and
  κ are null with a note.
- kA values are **not comparable across transformers** — each bus's figure comes
  from its own voltage factor and topology. Never sum or average fault currents.

### Cable selection specifics

- Ask which maker the user buys from, and pass it as `maker`. Hi-Essence is used when it is left out:

  | `maker` | Conductor | Cable | `laying` |
  |---|---|---|---|
  | `hi_essence` (Malaysia) | copper | 0.6/1 kV XLPE and PVC; XLPE to 33 kV | `free_air`, `direct_buried` |
  | `universal_cable` (Malaysia) | copper, aluminium | XLPE, 0.6/1 to 33 kV, 132 and 275 kV | `free_air`, `direct_buried` |
  | `nexans` (UK) | copper, aluminium | XLPE, 6.6 to 33 kV | also `duct` |
  | `prysmian_au` (Australia) | copper, aluminium | XLPE, 3.3 to 33 kV | also `duct` |
  | `alfanar` (Saudi Arabia) | copper, aluminium | 0.6/1 kV XLPE and PVC; XLPE from 6.6 to 230 kV | also `duct`, to 33 kV |

- To compare makers, call once for each. Never mix one maker's rating with another's factors.
- Ask the user, never assume: `laying`, `clearing_time_s` (up to 5 s), and `armoured` up to 1 kV and wherever the maker
  rates both kinds. A cable in the ground or in a duct has `installation: "buried"` and also needs
  `soil_resistivity_k_m_per_w` and `depth_m`.
- Give `device_rating_a` (the breaker or fuse rating) whenever it is known. Without it, overload protection of the
  cable is **not** checked, and the result says so.
- A cable on a wall or in conduit is refused, because no maker here publishes a rating for it. Do not substitute the
  free-air rating; it is too high. A duct rating is for one cable, or one group of three single cores, per duct.
- Set `x_ohm_per_km` on the cable where the maker prints none: `hi_essence` above 1 kV, and `alfanar` at 0.6/1 kV and
  above 33 kV.
- `nexans` soil above 1.5 K·m/W is refused, and its catalogue is a distributor's copy: tell the user to check the result
  against Nexans' current one.
- Above 33 kV only the conductor is checked. The metal sheath, its bonding and the charging current are not; say so.
- Set `grouping_factor` on the cable when other loaded cables run beside it; 1.0 means none do.
- The network is not changed. After the user agrees, pass `change` to `update_element`, then run the studies again.
- Relay every entry in `notes` and `sizes_left_out`. Some printed ratings look like misprints:
  71 are left out over the five makers, and three from Hi-Essence are used with a warning.
- Quote the maker, document and printed page from `source` with the size.

### Arc flash specifics

- Per breaker: bolted fault from the 3ph/max study, arcing current (worst of the
  full and reduced cases), clearing time from the breaker's own IEC 60255 curve
  (or the document's explicit `arc_flash.clearing_time_s` — set through
  `add_breaker`'s `arc_flash_clearing_time_s` argument), incident energy, AFB, and
  `min_arc_rating_cal_cm2`. Every breaker that produces no location — including
  one with no `arc_flash` geometry — is listed in `skipped` with the reason, so
  `skipped: []` means every breaker was computed.
- **PPE selection is NFPA 70E Art. 130's call** — the table method is a different
  method, not interchangeable with the incident-energy result. Report the
  incident energy and the PPE arc rating it implies; do not label a result with
  a PPE category.
- Do not check engine figures against a remembered standard worked example —
  reconstructing IEEE 1584 annexes from memory produces plausible wrong numbers.

## 4. Assumptions — echo them with every number

`set_assumptions` changes what every study assumes; each study result echoes the
assumptions actually used. Quote the echo when handing figures over. Two need
the user's word, never a silent default:

- `lv_tolerance_percent` (6 or 10) sets the IEC 60909 c factor for LV buses —
  **ask which band the installation is designed to**.
- `motor_contribution` — excluding motors from I_k″ is a legitimate conservative
  choice, but it must be **stated** whenever the result is quoted.
- `tk_s` (clearing time for I_th), `conductor_endtemp_c` (70 °C for PVC, 90 °C
  conservative default for XLPE), and the ambient/soil temperatures derate
  ampacity and the minimum case — they are not decorative.

## 5. Persistence (Worker-served, estate storage)

The five project tools are answered by the Worker from estate D1, not the
engine; ownership is the caller's own subject. `get_capabilities` states the same
story under `project_storage`, and `initialize` appends it to the instructions:

- `project_list` — my projects (id, name, latest revision, last updated);
  `include_archived: true` also returns the archived ones.
- `project_save` — without `project_id` creates revision 1; with `project_id`
  appends a new revision (**append-only**, number minted server-side; `note`
  ≤ 200 chars). `test: true` marks a throwaway project.
- `project_open` — newest revision of an **active** project, full study-ready
  network document. An archived project does not open.
- `project_archive` — soft delete: hidden from `project_list` and not loadable,
  the data survives. There is no un-archive tool.
- `project_purge` — hard delete of the project, its revisions and its stored
  studies. A `test: true` project goes without ceremony; anything else needs
  `confirm` set to the project's **exact name**. This app keeps no signed or
  issued artefact, so nothing is protected by a signature — purge only when the
  data should really disappear, and prefer `project_archive` otherwise.

Use these to keep a document across conversations or to version a study
(append a revision per design case rather than overwriting).

## 6. Export

- `export_diagram` — JSON geometry (buses, branches, devices, bbox) for an SLD
  viewer or a CAD service.
- `export_svg` — an SVG picture; write the `svg` string to a file to open it.
- Positions (`x`/`y`) are presentation-only canvas coordinates. Unplaced
  elements render on a deterministic auto-grid and are listed in `at_origin` —
  that is a layout gap, not an engineering one. **DXF is not produced**; for a
  real single-line drawing use the CAD library, not this one.

## 7. Rules that keep answers defensible

- Never report numbers from a non-converged solve; the result says why it did
  not converge.
- Never approximate a refused study. If the engine refuses (zero-sequence
  missing, min case without `ssc_min_mva`, generator without `rdss_ohm`), fetch
  the data from the user or the datasheet instead of estimating it.
- The engine will not invent ampacity (`max_i_ka` must come from the datasheet)
  and does not reproduce IEC current tables. `select_cable` uses the
  published ratings of the one maker you name; do not quote its result for another maker's cable.
- Not implemented (do not read into output): harmonics/transients/EMT, N-2,
  dynamic motor starting, fuse melting curves, DC arc flash, DXF. If a task
  needs one of these, say so instead of stretching a study.
- Out-of-scope on purpose: apart from `select_cable`, the engine does not size
  equipment for you — it checks what you declare. Combine with `hilir-techlib.find_figures` for
  equipment ratings and cost basis, and `hilir-cad` for drawing deliverables.

## All 35 tools (exact names)

- Authoring (stateless — thread the returned `network` into the next call):
  `get_capabilities`, `create_network`, `list_example_networks`, `get_example_network`,
  `get_network_schema`, `add_bus`, `add_source`, `add_transformer`, `add_breaker`,
  `add_cable`, `add_load`, `add_motor`, `remove_element`, `update_element`,
  `apply_changes`, `set_assumptions`, `validate_network`
- Studies: `run_loadflow`, `run_shortcircuit`, `run_cable_check`, `select_cable`, `run_coordination`,
  `coordination_curves`, `suggest_relay_settings`, `balance_panel_phases`, `run_motor_start`, `run_contingency`, `run_arc_flash`
- Export: `export_diagram`, `export_svg`
- Project storage (Worker-served, estate store): `project_save`, `project_list`,
  `project_open`, `project_archive`, `project_purge`

Call `get_capabilities` once per session — it lists what is implemented, what is refused
by design, and the units. Trust `tools/list` over this list when they disagree.

## How the figures are worked out

<https://www.hilir.app/methods/thunderbolt> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- Arc-flash clearing time comes from the breaker attached to the bus. An arc on that breaker's supply side is cleared by the next device upstream and takes longer.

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
