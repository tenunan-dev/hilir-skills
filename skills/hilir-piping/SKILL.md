---
name: hilir-piping
description: Run industrial piping engineering calculations through the HILIR Piping MCP server (piping.hilir.app) — Crane TP-410 line sizing and pressure drop (liquid, gas, steam, two-phase), Crane fitting K-factors, API RP 14E erosional velocity screening, ASME B31.3 wall thickness and hydrotest pressure, and ASTM C680 insulation heat loss and thickness (personnel protection, condensation control). Use whenever the user asks to size a pipe line, check pressure drop or velocity, find erosion limits, calculate pipe wall thickness to B31.3, check a pipe schedule, or size insulation for heat loss, personnel protection or condensation.
---

# HILIR Piping — piping engineering calculators over MCP

`piping.hilir.app` is a calculation service (4 tools): numbers in, numbers out,
**nothing is stored** — every result is reproducible from its inputs alone. One registry
feeds three faces over the same tools: the web UI (`/`), REST (`/api/*`), and MCP
(`/mcp`, Streamable HTTP, stateless — one-shot `initialize` / `tools/list` / `tools/call`
work with no session). Every tool is self-describing: trust the tool description and
`piping_info` over memory, and trust `tools/list` over this file.

`initialize` returns a full operating guide — workflow, unit and pressure-datum
conventions, screening defaults, cross-service chains and honest limits — so read it
once instead of reconstructing usage from this file. Every `tools/list` entry carries
`annotations` (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`,
`openWorldHint: false`): a host may cache, repeat or auto-approve calls.

## Connect

```
URL:      https://piping.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://piping.hilir.app`) carrying scope **`piping:run`** — the single scope
every route and tool checks. A `401` = no/invalid credential; a `403` = verified caller
lacking the scope (fix the grant, do not retry); a `503` = the service is misconfigured or
Access is unreachable (fail-closed, never a fabricated identity).

Copilot Studio uses the compact 3-tool profile at `https://piping.hilir.app/mcp/copilot`
(`piping_tools`, `piping_call`, `piping_result`; 12,000-char pages, all 4 tools reachable).
Discovery (anonymous): `/.well-known/oauth-protected-resource` (RFC 9728). Health:
`GET /healthz` → `{"status":"ok","service":"hilir-piping","tools":4,...}`.

## The loop

1. **`piping_info` first** — version, modules, and the exact tool inventory.
2. **Pick the calculator** from the table below; read its tool description and
   `inputSchema` before calling (units, required fields and code data are printed there,
   not guessable).
3. **Call with explicit units.** Inputs are metric/SI numbers in the units the schema
   names: bar (gauge `*_bar_g` or absolute `*_bar_a` as named), °C, mm, m, m³/h, gpm,
   L/min, kg/h, kg/s. Pipe sizes use `nps_in` (inches) plus `schedule`.
4. **Report the basis with every number**: `standard`, `headline`, `status` and every
   `warnings[]` entry. A `status: fail` is the answer; never round it away or present it
   as a pass.

## Reading a result

Every calculator returns the same envelope plus its own numbers.

| Field | Meaning |
|---|---|
| `standard` | Code and edition applied (e.g. `Crane TP-410 (2009), API RP 14E`, `ASME B31.3-2016 §304.1.2`, `ASTM C680-08`) |
| `headline` | One-line answer, safe to quote |
| `status` | `normal` \| `warning` \| `fail` — `warning` is a marginal check, `fail` is a failed one |
| `warnings[]` | The checks behind that status, in words; advisory notes live here too |
| `formula` | The equations the number came from |
| `inputs`, `units`, `assumptions` | Echoed inputs, units and modelling assumptions |

A `status: fail` is a successful call whose answer is that the check fails — do not
retry for a different verdict, and do not soften it to a pass.

## The 4 tools

| Tool | Module | Use it for |
|---|---|---|
| `piping_info` | general | Version, modules, tool inventory — call first |
| `line_size` | hydraulics | Crane TP-410 ΔP for `liquid`, `gas`, `steam` or `two_phase`; velocity, Reynolds number, Crane fitting K-factors via `fittings_json`, API RP 14E erosional velocity margin, target-velocity `recommended_size` and `schedule_options` |
| `wall_thickness` | mechanical | ASME B31.3-2016 §304.1.2 Eq. (3a)/(3b) internal-pressure thickness, Eq. (2) `tm = t + c`, 12.5 % mill tolerance, `selected` schedule check, screening `mawp_bar_g`, §345.4.2 hydrotest pressure |
| `insulation_size` | thermal | ASTM C680-08 composite cylinder heat loss and surface temperature; modes `heat_loss`, `personnel_protection` (surface ≤ 60 °C default) and `condensation_control` (surface above dew point); returns `sizing` and optional `freeze_cooldown` |

All 4 names above are the server's `tools/list` as of writing; trust `tools/list` /
`piping_info` over this list when they disagree.

## Rules that bite

- **Mandatory code data has no default.** `wall_thickness` refuses to invent
  `allowable_stress_mpa` (S), `joint_quality_e` (E) or `corrosion_allowance_mm` (c) — ask
  the user or read them from the governing code edition and data sheet. `insulation_size`
  needs an explicit `k_w_mk` at the mean temperature.
- **Pressure datum is in the field name.** `*_bar_a` is absolute, `*_bar_g` is gauge.
  `line_size` gas/steam requires `upstream_pressure_bar_a`; never pass a gauge value.
- **Flow units differ by phase.** `line_size` takes `flow_rate` + `flow_unit` (`m3_h`,
  `gpm`, `l_min`, `kg_h`, `kg_s`); two-phase requires a mass flow unit plus
  `vapor_quality`, `gas_density_kg_m3` and `gas_viscosity_cp`.
- **Fittings are a JSON string.** Pass `fittings_json` as a JSON array of objects:
  `[{"type":"bend_90","r_over_d":1.5,"quantity":2},{"type":"gate_valve"},{"type":"custom_K","k":0.5}]`.
  Allowed types: `gate_valve`, `globe_valve`, `ball_valve`, `butterfly_valve`,
  `swing_check_valve`, `lift_check_valve`, `bend_90`, `bend_45`, `bend_180`,
  `entrance_sharp`, `exit`, `custom_K`. Fittings need not be present — omit `fittings_json`
  for straight pipe only.
- **Exact IDs and target checks.** Pass `inside_diameter_mm` to `line_size` to override the
  schedule ID (e.g. a worked example with an exact 50 mm ID); pass `max_velocity_m_s` to
  make the result `fail` when a project velocity limit is exceeded.
- **Equation choice on `wall_thickness`.** Default `equation: "3a"` uses OD; set
  `equation: "3b"` and supply `inside_diameter_mm`. `material_class` (default
  `ferritic_steel`) and `design_temperature_c` select Table 304.1.1 `Y`; override with
  `coefficient_y` if the project uses a different value. A selected `nominal_thickness_mm`
  or `nps_in` + `schedule` is checked against `tm`; `allowable_stress_test_mpa` switches the
  hydrotest to Eq. (24) `PT = 1.5·P·ST/S`.
- **Defaults are screening values, not project data.** Commercial steel roughness
  0.045 mm, API RP 14E C = 100, target velocity 2.0 m/s, carbon steel k = 45 W/(m·K),
  emissivity 0.9, personnel limit 60 °C. For a design number pass the real value and say
  which default you left in place.
- **Multi-layer insulation is a JSON string.** `layers_json` is a JSON array of
  `{"name","thickness_mm","k_w_mk"}` (heat_loss mode); omit `insulation_thickness_mm` in
  sizing modes (`personnel_protection`, `condensation_control`) — the tool bisects for the
  minimum thickness and rounds the recommendation up to 5 mm. Give `dew_point_c` or
  `ambient_relative_humidity_percent` for condensation control; `personnel_limit_c`
  defaults to 60 °C.
- **Supply `h_o_w_m2k` when you need a specific film coefficient** (e.g. a worked example
  with h_o = 9). Omit it and the tool computes free/forced convection with `ht`
  correlations plus radiation; raise `wind_speed_m_s` for forced convection.
- **Temperatures must straddle ambient.** `personnel_protection` expects a hot fluid;
  `condensation_control` expects a cold fluid. `design_temperature_c` selects the
  ASME B31.3 Table 304.1.1 coefficient Y for the chosen `material_class`.
- **A missing mandatory input returns a tool error naming the field.** Fix that field;
  do not retry unchanged.

## Limits — state these honestly

- Calculators, not design certification: final sizing, code compliance, vendor selection
  and safety sign-off stay with the responsible engineer.
- `line_size` is steady-state 1D: liquid Darcy–Weisbach, isothermal gas/steam (no IAPWS
  steam tables, no elevation term for gas), horizontal Lockhart–Martinelli two-phase. It
  does not model flow-regime maps, slugging, flashing, transient surge, heat transfer or
  pipe stress.
- `wall_thickness` covers internal pressure of straight pipe only; no external
  pressure/vacuum, sustained longitudinal loads, branch reinforcement, flanges or
  fittings. The tool warns when `t ≥ D/6` or `P/(SE) > 0.385` (special consideration
  required by B31.3 §304.1.2(b)).
- `insulation_size` is steady-state 1D radial conduction; thermal bridges (supports,
  hangers, valves, flanges) and weather jacketing are not modelled. The cool-down
  estimate is lumped capacitance with no latent heat.
- No process simulation, fluid-property flash or pipe-network solver here — get ρ, μ,
  phase, P and T from HILIR Process / DWSIM, and feed verified sizes to JELAS CAD line
  lists and 5M Resources for weights and insulation MTO.
- Nothing is stored. There is no project, history or undo on this server: if the user
  needs the calculation kept, hand back the inputs + result in a document.

## How the figures are worked out

<https://www.hilir.app/methods/piping> explains, for people, the standards or sources, formulas,
benchmarks, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server (Streamable HTTP, credential in the
  connector's auth header) or use the compact profile `/mcp/copilot`, and paste this
  skill's body into the agent's **Instructions** (or a Topic) as operating guidance.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
