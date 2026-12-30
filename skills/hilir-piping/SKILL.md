---
name: hilir-piping
description: Run industrial piping engineering calculations through the HILIR Piping MCP server (piping.hilir.app) — Crane TP-410 line sizing and pressure drop (liquid, gas, steam, two-phase), pump hydraulics (TDH, NPSH, power), pandapipes water pipe networks (validate, solve, size), ASME B36.10M/19M pipe dimensions and classes, ASME B31.3 wall thickness and branch reinforcement, flange P-T rating and bolting screening, support spans, expansion loops, vibration screening (AIV/FIV/small-bore), ASTM C680 insulation, and 3D pipe stress screening with PyNiteFEA. Use whenever the user asks to size a pipe line, check pressure drop, velocity or erosion, run a pump or pipe network, look up a pipe schedule, check wall thickness, branch reinforcement, flange rating or bolting, find support spacing or expansion loops, screen vibration, size insulation, or check pipe stress to B31.3.
---

# HILIR Piping — piping engineering calculators over MCP

`piping.hilir.app` is a calculation service (15 tools): numbers in, numbers out,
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
`aud = https://piping.hilir.app`) carrying scope **`piping:run`** — the single scope every
route and tool checks. A `401` = no/invalid credential; a `403` = verified caller lacking
the scope (fix the grant, do not retry); a `503` = the service is misconfigured or Access
is unreachable (fail-closed, never a fabricated identity).

Copilot Studio uses the compact 3-tool profile at `https://piping.hilir.app/mcp/copilot`
(`piping_tools`, `piping_call`, `piping_result`; 12,000-char pages, all 15 tools reachable).
Discovery (anonymous): `/.well-known/oauth-protected-resource` (RFC 9728). Health:
`GET /healthz` → `{"status":"ok","service":"hilir-piping","tools":15,...}`.

## The loop

1. **`piping_info` first** — version, modules and the exact tool inventory.
2. **Pick the calculator** from the table below; read its tool description and
   `inputSchema` before calling (units, required fields and code data are printed there,
   not guessable).
3. **Call with explicit units.** Inputs are metric/SI numbers in the units the schema
   names: bar (gauge `*_bar_g` or absolute `*_bar_a` as named), °C, mm, m, m³/h, gpm,
   L/min, kg/h, kg/s, MPa, N, N·m. Pipe sizes use `nps_in` (inches) plus `schedule`.
4. **Report the basis with every number**: `standard`, `headline`, `status` and every
   `warnings[]` entry. A `status: fail` is the answer; never round it away or present it
   as a pass.

## Reading a result

Every calculator returns the same envelope plus its own numbers.

| Field | Meaning |
|---|---|
| `standard` | Code and edition applied (e.g. `Crane TP-410 (2009), API RP 14E`, `ASME B31.3-2016 §304.1.2`, `ASTM C680-08`, `pandapipes 0.19.0`, `PyNiteFEA 3.4.0`) |
| `headline` | One-line answer, safe to quote |
| `status` | `normal` \| `warning` \| `fail` — `warning` is a marginal check, `fail` is a failed one |
| `warnings[]` | The checks behind that status, in words; advisory notes live here too |
| `formula` | The equations the number came from |
| `inputs`, `units`, `assumptions` | Echoed inputs, units and modelling assumptions |

A `status: fail` is a successful call whose answer is that the check fails — do not
retry for a different verdict, and do not soften it to a pass.

## The 15 tools

| Tool | Module | Use it for |
|---|---|---|
| `piping_info` | general | Version, modules, tool inventory — call first |
| `pipe_class_lookup` | mechanical | ASME B36.10M/19M dimensions, masses, volume, I, Z (`dimensions` or `schedule_list`) |
| `line_size` | hydraulics | Crane TP-410 ΔP for `liquid`, `gas`, `steam`, `two_phase`; `fittings_json`; API RP 14E erosion; nearest NPS |
| `pump_hydraulics` | hydraulics | TDH, NPSHa vs mandatory `npsh_required_m`, hydraulic/shaft/motor power, control-valve ΔP allocation |
| `network_validate` | hydraulics | Validate a water network JSON (nodes, pipes, pumps, connectivity, limits) |
| `network_run` | hydraulics | Solve a branched/looped water network with pandapipes: pressures, flows, velocities, pump power |
| `network_size` | hydraulics | Deterministically upsize `nps_in`+`schedule` pipes to meet velocity and min pressure |
| `wall_thickness` | mechanical | ASME B31.3-2016 §304.1.2 Eq. (3a)/(3b), Eq. (2) `tm = t + c`, mill tolerance, MAWP, hydrotest |
| `branch_reinforcement` | mechanical | ASME B31.3-2016 §304.3.3 Eq. (6a): A1 vs A2+A3+A4, d1/d2/L4, weld area |
| `flange_check` | mechanical | `pressure_rating` (B16.5/B16.47 P-T lookup) or `bolting` (gasket loads, bolt stress, torque, gasket stress) |
| `support_span` | mechanical | Max support span by bending stress, deflection, natural frequency; support load |
| `expansion_loop` | mechanical | Thermal growth, guided-cantilever leg for L/Z/U loops, stress, B31.3 Eq. (16) |
| `vibration_screen` | mechanical | `aiv` PWL vs allowable, `fiv` ρv² by phase, `small_bore` heuristic score |
| `pipe_stress` | mechanical | 3D frame stress (PyNiteFEA): sustained, expansion and optional occasional vs B31.3 allowables; reactions |
| `insulation_size` | thermal | ASTM C680-08 heat loss & surface temperature; `heat_loss`, `personnel_protection`, `condensation_control` |

All 15 names above are the server's `tools/list` as of writing; trust `tools/list` /
`piping_info` over this list when they disagree.

## Rules that bite

- **Mandatory code data has no default.** `wall_thickness`, `branch_reinforcement`,
  `support_span`, `expansion_loop`, `flange_check`, `pump_hydraulics` and `pipe_stress`
  refuse to invent S, E, c, k, NPSHr, gasket/bolt data or SIFs — ask the user or read them
  from the governing code and data sheets.
- **Pressure datum is in the field name.** `*_bar_a` is absolute, `*_bar_g` is gauge.
  `line_size` gas/steam requires `upstream_pressure_bar_a`; never pass a gauge value.
- **Flow units differ by phase.** `line_size` takes `flow_rate` + `flow_unit` (`m3_h`,
  `gpm`, `l_min`, `kg_h`, `kg_s`); two-phase requires a mass flow unit plus
  `vapor_quality`, `gas_density_kg_m3` and `gas_viscosity_cp`. Network nodes use
  `demand_m3_h` positive for offtake.
- **Structured inputs are JSON strings.** `fittings_json` (Crane fittings array with
  `type`, `quantity`, `r_over_d`, `k`), `layers_json` (insulation layers), `network_json`
  (network document), `model_json` (pipe_stress model — see `inputSchema` for the shapes).
- **Exact IDs and overrides.** `inside_diameter_mm` overrides a schedule ID in `line_size`
  and `pump_hydraulics`; `outside_diameter_mm`+`wall_thickness_mm` replace NPS+schedule in
  branch/flange/support/vibration/stress tools where the schema names them.
- **Defaults are screening values, not project data.** Commercial steel roughness 0.045 mm,
  API RP 14E C = 100, target velocity 2.0 m/s, carbon steel E 200 GPa / α 12×10⁻⁶ / k 45
  W/(m·K), emissivity 0.9, personnel limit 60 °C, FIV thresholds by phase, nut factor
  K = 0.20, target bolt stress 50 %. Say which default you used.
- **ASME B16.5 ratings:** linear interpolation between listed temperatures is allowed (use
  the metal temperature); extrapolation is refused. Groups: 1.1, 1.2, 2.1, 2.2, 2.3, 1.9,
  1.10, 1.15; Classes 150–2500 (B16.47 only 150–900, NPS 26–60).
- **`branches`, `flange` bolting, `vibration_screen` and `pipe_stress` are screening only.**
  `vibration_screen` LOF bands/thresholds and small-bore score are configurable
  approximations; `pipe_stress` SIFs default to 1.0 and elbow flexibility factors are not
  modelled. Report the warnings; recommend specialist analysis where LOF/stress is high.
- **`network_run` and `network_size` are water-only, steady, isothermal.** Check
  `converged`; `network_size` is greedy (not cost-optimal) and does not resize pumps.
- **Missing mandatory input returns a tool error naming the field**; fix that field, do not
  retry unchanged.

## Limits — state these honestly

- Calculators, not design certification: final sizing, code compliance, vendor selection
  and safety sign-off stay with the responsible engineer.
- `line_size`/`pump_hydraulics`: steady 1D; no flow-regime maps, slugging, flashing,
  transient surge, pump curve intersection, viscosity correction or line heat transfer.
- `wall_thickness`/`branch_reinforcement`: internal pressure of straight pipe / welded
  branch only; no external pressure, sustained/occasional loads, flange design or fatigue.
- `flange_check`: P-T lookup plus bolting load screening; no flange moment/rotation or
  leakage analysis; P-T transcription must be verified against the licensed ASME edition.
- `support_span`/`expansion_loop`: simply-supported uniform-load beam and guided-cantilever
  screening; not a formal flexibility analysis.
- `vibration_screen`: screening only; not a detailed acoustic, pulsation or FEA fatigue
  assessment, and not a substitute for the licensed Energy Institute LOF charts.
- `network_*`: steady water only; no gas, thermal, transient, water hammer or optimisation.
- `pipe_stress`: linear-elastic straight-beam frame; no elbow flexibility factors,
  flange/nozzle flexibility, gaps, friction, dynamics, buckling or seismic spectra.
- Nothing is stored — no project, history or undo. Hand back inputs + result in a document
  if the user needs it kept; verified sizes go to JELAS CAD and 5M Resources, reactions to
  Struktur.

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
