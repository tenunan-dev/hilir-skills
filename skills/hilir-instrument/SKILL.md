---
name: hilir-instrument
description: Run instrumentation and control calculations through the HILIR Instrument MCP server (instrument.hilir.app) — control-valve sizing (IEC 60534), PSV sizing (API 520/526), orifice/dP flow (ISO 5167), thermowell wake-frequency checks (ASME PTC 19.3 TW), 24 VDC loop-power budgets, FOPDT PID tuning, SIL/PFDavg verification (IEC 61508/61511), cause-and-effect audits, Gaussian gas-dispersion plumes, ISA-18.2 alarm KPIs, and 4–20 mA scaling (NAMUR NE43). Use whenever the user asks to size a valve, orifice or relief valve, check a thermowell or instrument loop, tune a PID, verify a SIL, audit alarms or a cause-and-effect matrix, scale a 4–20 mA signal, or estimate a gas plume footprint.
---

# HILIR Instrument — instrumentation & control calculators over MCP

`instrument.hilir.app` is a calculation service (12 tools): numbers in, numbers out,
**nothing is stored** — every result is reproducible from its inputs alone. One registry
feeds three faces over the same tools: the web UI (`/`), REST (`/api/*`), and MCP
(`/mcp`, Streamable HTTP, stateless — one-shot `initialize` / `tools/list` / `tools/call`
work with no session). Every tool is self-describing: trust the tool description and
`instrument_info` over memory, and trust `tools/list` over this file.

## Connect

```
URL:      https://instrument.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://instrument.hilir.app`) carrying scope **`instrument:run`** — the single
scope every route and tool checks. A `401` = no/invalid credential; a `403` = verified
caller lacking the scope (fix the grant, do not retry); a `503` = the service is
misconfigured or Access is unreachable (fail-closed, never a fabricated identity).

Discovery (anonymous): `/.well-known/oauth-protected-resource` (RFC 9728). Health:
`GET /healthz` → `{"status":"ok","tools":12,...}`.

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

## The 12 tools

| Tool | Module | Use it for |
|---|---|---|
| `instrument_info` | general | Version, modules, tool inventory — call first |
| `control_valve_size` | valve | IEC 60534-2-1 liquid/gas Cv & Kv sizing, choked/flashing/cavitation checks, multi-case sizing |
| `psv_size` | relief | API 520 gas/liquid/steam relief area, API 526 orifice (`D`–`T`), 3% inlet-drop & backpressure checks |
| `orifice_size` | flow | ISO 5167 orifice / Venturi / ISA 1932 nozzle by `bore`, `dp` or `flow`; permanent loss, turndown |
| `thermowell_check` | thermowell | ASME PTC 19.3 TW-2016 wake-frequency resonance (incl. Scruton number), steady/fatigue stress & pressure |
| `loop_power_check` | loop | 24 VDC 4–20 mA 2-wire loop: resistance, terminal-voltage margin, max one-way cable length |
| `pid_tune` | loop | FOPDT PI/PID tuning (`simc`, `lambda`, `ziegler_nichols`, `cohen_coon`) in ISA & parallel forms |
| `sil_verify` | safety | IEC 61508-6 / 61511 PFDavg, RRF, KooN voting, imperfect proof testing, Route 1H SFF/HFT, LOPA target SIL |
| `cem_audit` | safety | ESD cause & effect audit: built-in templates, 2D Markdown/CSV grids, FAT, IEC 61131-3 ST and DWSIM export |
| `gas_dispersion` | safety | Pasquill–Gifford / Briggs continuous gas plume: distances, footprint, WGS84 GeoJSON contours |
| `alarm_audit` | alarm | ISA-18.2 / EEMUA 191 KPIs: flood rate, priority distribution, bad-actor share, conditioning |
| `signal_scale` | signal | 4–20 mA ↔ engineering units both ways, % of span, NAMUR NE43 status |

All 12 names above are the server's `tools/list` as of writing; trust `tools/list` /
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

## Limits — state these honestly

- Calculators, not design: results are screening/verification numbers from the stated
  standard; final sizing, vendor selection and code stamping stay with the responsible
  engineer and the vendor datasheet.
- No live control-system connection, no loop database, no instrument index — pair with
  CAD for drawings (`hilir-cad`) and DWSIM for the process side (`dwsim-mcp`).
- Gas dispersion is a Gaussian screening model (continuous plume, GeoJSON contours),
  not CFD.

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
  shapes by hand — the workflows above still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
