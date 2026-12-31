---
name: hilir-instrument
description: Run instrumentation and control calculations through the HILIR Instrument MCP server (instrument.hilir.app) — control-valve sizing (IEC 60534), PSV sizing (API 520/526), orifice/dP flow (ISO 5167), thermowell wake-frequency checks (ASME PTC 19.3 TW), 24 VDC loop-power budgets, FOPDT PID tuning, SIL/PFDavg verification (IEC 61508/61511), cause-and-effect audits, ISA-18.2 alarm KPIs, and 4–20 mA scaling (NAMUR NE43). Use whenever the user asks to size a valve, orifice or relief valve, check a thermowell or instrument loop, tune a PID, verify a SIL, audit alarms or a cause-and-effect matrix, or scale a 4–20 mA signal. Analytical gas dispersion moved to HILIR Process (hilir-proc-safety, https://proc.hilir.app/mcp/safety).
---

# HILIR Instrument — instrumentation & control calculators over MCP

`instrument.hilir.app` is a calculation service (11 tools): numbers in, numbers out,
**nothing is stored** — every result is reproducible from its inputs alone. One registry
feeds three faces over the same tools: the web UI (`/`), REST (`/api/*`), and MCP
(`/mcp`, Streamable HTTP, stateless — one-shot `initialize` / `tools/list` / `tools/call`
work with no session). Every tool is self-describing: trust the tool description and
`instrument_info` over memory, and trust `tools/list` over this file.

`initialize` returns a full operating guide — workflow, unit and pressure-datum
conventions, screening defaults, cross-service chains and honest limits — so read it
once instead of reconstructing usage from this file. Every `tools/list` entry carries
`annotations` (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`,
`openWorldHint: false`): a host may cache, repeat or auto-approve calls.

## Connect

```
URL:      https://instrument.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

Copilot Studio compact profile: `https://instrument.hilir.app/mcp/copilot`
(`instrument_tools` / `instrument_call` / `instrument_result`, 12,000-char paged
results) is planned and **not live as of 2026-12-31** — check
`https://instrument.hilir.app/healthz/copilot` (200 = live) before using it; until
then connect Copilot Studio to `/mcp` or wait for the deployment.

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://instrument.hilir.app`) carrying scope **`instrument:run`** — the single
scope every route and tool checks. A `401` = no/invalid credential; a `403` = verified
caller lacking the scope (fix the grant, do not retry); a `503` = the service is
misconfigured or Access is unreachable (fail-closed, never a fabricated identity).

Discovery (anonymous): `/.well-known/oauth-protected-resource` (RFC 9728). Health:
`GET /healthz` → `{"status":"ok","tools":11,...}`.

## The loop

1. **`instrument_info` first** — version, modules, and the exact tool inventory.
2. **Pick the calculator** from the table below; read its tool description and
   `inputSchema` before calling (units, required fields and code bases are printed
   there, not guessable).
3. **Call with explicit units.** Inputs are numbers in the units the schema names —
   never mix imperial/SI silently. Bad input returns a tool error naming the field,
   never a 500.
4. **Report the basis with every number**: the standard and edition the tool used
   (e.g. IEC 60534-2-1, API 520 Part I / API 526 orifice letters, ISO 5167), the
   inputs you supplied, and any check the tool flagged (choked/cavitating flow,
   inlet-pressure-drop, wake-frequency resonance, loop voltage margin, SIL route).
   A flagged check is part of the answer, not a footnote to drop.

## Reading a result

Every calculator returns the same envelope plus its own numbers, so quote `standard`,
`headline`, `status` and every `warnings[]` entry with the answer — never a headline
alone, and never a status you inferred yourself.

| Field | Meaning |
|---|---|
| `standard` | Code and edition applied (e.g. `IEC 60534-2-1`, `API 520 Part I / API 526`, `ISO 5167`) |
| `headline` | One-line answer, safe to quote |
| `status` | `normal` \| `warning` \| `fail` — `warning` is a marginal check, `fail` is a failed one |
| `warnings[]` | The checks behind that status, in words; advisory notes live here too |
| `formula` | The equation the number came from |

Tool-specific answers worth naming: `control_valve_size` returns `cases[]` (one per
case) plus `governing_case`; `psv_size` returns `api526_orifice` and both mm²/in²
areas; `orifice_size` returns `beta`, `discharge_coefficient_c` and permanent loss;
`thermowell_check` returns `overall_pass` and `checks`; `loop_power_check` returns
`overall_pass`, `voltage_margin_v` and `max_one_way_cable_m`; `sil_verify` returns
`pfd_avg`, `rrf`, `achieved_sil`, `arch_max_sil` and `target_met`;
`cem_audit` returns Markdown/CSV matrices, FAT rows and IEC 61131-3 structured text.

A `status: fail` is a successful call whose answer is that the check fails — do not
retry for a different verdict, and do not soften it to a pass.

## The 11 tools

| Tool | Module | Use it for |
|---|---|---|
| `instrument_info` | general | Version, modules, tool inventory — call first |
| `control_valve_size` | valve | IEC 60534-2-1 liquid/gas Cv & Kv sizing, choked/flashing/cavitation checks, multi-case sizing |
| `psv_size` | relief | API 520 gas/liquid/steam relief area, API 526 orifice (`D`–`T`), 3% inlet-drop & backpressure checks |
| `orifice_size` | flow | ISO 5167 orifice / Venturi / ISA 1932 nozzle by `bore`, `dp` or `flow`; permanent loss, turndown |
| `thermowell_check` | thermowell | ASME PTC 19.3 TW-2016 wake-frequency resonance (Scruton and Reynolds conditions), steady/fatigue stress & pressure; `fatigue_limit_mpa` is required |
| `loop_power_check` | loop | 24 VDC 4–20 mA 2-wire loop: resistance, terminal-voltage margin, max one-way cable length |
| `pid_tune` | loop | FOPDT PI/PID tuning (`simc`, `lambda`, `ziegler_nichols`, `cohen_coon`) in ISA & parallel forms |
| `sil_verify` | safety | IEC 61508-6 / 61511 PFDavg, RRF, KooN voting, imperfect proof testing, Route 1H SFF/HFT, LOPA target SIL |
| `cem_audit` | safety | ESD cause & effect audit: built-in templates, 2D Markdown/CSV grids, FAT, IEC 61131-3 ST and DWSIM export |
| `alarm_audit` | alarm | ISA-18.2 / EEMUA 191 KPIs: flood rate, priority distribution, bad-actor share, conditioning |
| `signal_scale` | signal | 4–20 mA ↔ engineering units both ways, % of span, NAMUR NE43 status |

All 11 names above are the server's `tools/list` as of writing; trust `tools/list` /
`instrument_info` over this list when they disagree.

## Rules that bite

- **4–20 mA health bands are NAMUR NE43**: below 3.6 mA or above 21 mA is a fault
  signal, not a scaled reading — `signal_scale` reports the NE43 status; quote it.
- **Nothing is stored.** There is no project, history or undo on this server: if the
  user needs the calculation kept, hand back the inputs + result in a document (e.g.
  via Ruang or a CAD/Conteng deliverable) — do not imply the service saved it.
- **A check failing is the answer.** Choked valve flow, PSV inlet drop over 3%,
  thermowell resonance near the wake frequency, negative loop margin, PFDavg above
  the SIL band — report it as the finding; never round it away.
- **Tuning rules are alternatives, not truth.** Name which rule (`simc`, `lambda`,
  `ziegler_nichols`, `cohen_coon`) and form (ISA vs parallel) a PID answer used.
- **`cases[]` inherit the top level and override it per entry.** `control_valve_size`
  does not require `p1_bar_a`/`p2_bar_a` at the top level — each case may carry its own
  pressures and flow, and anything left out falls back to the top-level value. Send
  min/normal/max as one call and quote `governing_case`. `sil_verify`'s `subsystems[]`
  works the same way (sensor / logic / final element).
- **Defaults are screening values, not project data.** Water 998 kg/m³ and 1 cP, air
  MW 28.97 / k 1.4 / Z 1.0, PSV 10 % overpressure with Kd 0.975 (gas/steam) or 0.65
  (liquid), 24 V / 12 V minimum / 250 Ω / 21.5 mA loop, 18.1 Ω/km cable (1.0 mm² Cu),
  FL 0.9 and xT 0.7 for a valve. For a design number, pass the real property or vendor
  value and say which default you left in place.
- **Pressure datum is in the field name.** `*_bar_a` is absolute and `*_bar_g` is gauge;
  never pass one into the other. Flow units also differ by tool: valve m³/h or kg/h,
  PSV kg/h, orifice kg/h.

## Limits — state these honestly

- Calculators, not design: results are screening/verification numbers from the stated
  standard; final sizing, vendor selection and code stamping stay with the responsible
  engineer and the vendor datasheet.
- Results are deterministic single points: no uncertainty band, Monte Carlo or
  sensitivity analysis. If the answer needs a range, vary the inputs yourself and say
  which were varied.
- `pid_tune` is analytical from a supplied FOPDT model (`process_gain_kp`,
  `time_constant_tau_s`, `dead_time_theta_s`) — it does not fit step-test data,
  simulate the loop or tune a live controller.
- No live control-system connection, no loop database, no instrument index — pair with
  CAD for drawings (`hilir-cad`) and HILIR Process for the process side (`proc.hilir.app`).
- `sil_verify` is the estate's authoritative SIL/LOPA tool (`runSIL` and `runLOPA` are disabled in HILIR Process). See `docs/CALCULATION-MANUAL.md` for every equation, default, and standard reference.
- Analytical gas dispersion moved to HILIR Process Safety (`hilir-proc-safety`, `https://proc.hilir.app/mcp/safety`); 3D flammable dispersion is `hilir-proc-cfd` (`https://proc.hilir.app/mcp/cfd`).

## How the figures are worked out

<https://www.hilir.app/methods/instrument> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- `thermowell_check` was corrected in v0.5.0 and matches ASME's published example for a welded well. Results from earlier versions could pass a well that the standard rejects: run them again.
- It needs `fatigue_limit_mpa`. Ask the user for the value from ASME PTC 19.3 TW Table 6-12.3-1 (material and construction, reduced for temperature); never invent it. Give the real viscosity for a gas, and `tip_thickness_mm` to have the tip checked.
- Flanged and threaded results are not confirmed against the standard (`mounting_confirmed: false`). Say so, and recommend a full ASME calculation before the well is accepted.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server as a custom connector (Streamable
  HTTP, credential in the connector's auth header), and paste this skill's body into the
  agent's **Instructions** (or a Topic) as operating guidance. When
  `https://instrument.hilir.app/healthz/copilot` returns 200, prefer the compact profile
  `https://instrument.hilir.app/mcp/copilot` (API key header `X-API-Key`, 3 tools,
  paged results); otherwise use `https://instrument.hilir.app/mcp`.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows above still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
