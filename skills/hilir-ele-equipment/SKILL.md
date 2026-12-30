---
name: hilir-ele-equipment
description: Run equipment, protection and safety studies on the HILIR Electrical equipment MCP app (ele.hilir.app/mcp/equipment) — cable derating/selection, IEC 60255 coordination and relay settings, static and dynamic motor starting, IEEE 1584-2018 arc flash, Lee DC/>15 kV arc-flash screening and panel phase balance. Use when checking cables, breakers/relays, motor starts, arc flash or phase balance; pair with hilir-ele-model for authoring.
---

# HILIR Electrical — Equipment (`ele.hilir.app/mcp/equipment`)

Endpoint `https://ele.hilir.app/mcp/equipment` · scope `ele-equipment:run` · **9 tools**; compact Copilot Studio profile at `https://ele.hilir.app/mcp/copilot` (3 gateway tools reaching all 38). Part of HILIR Electrical: one hostname `ele.hilir.app`, a unified workbench at `https://ele.hilir.app/` and three function apps (`/mcp/model`, `/mcp/grid`, `/mcp/equipment`). The `#equipment` tab runs these checks; MCP calls are stateless studies on a network document.

## Connect

```
URL:      https://ele.hilir.app/mcp/equipment   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    ele-equipment:run
```

Calls to tools owned by another app return JSON-RPC `-32601` naming `https://ele.hilir.app/mcp/model` or `/mcp/grid`.

## Core loop

1. Build the network in `hilir-ele-model`, validate it, then call the equipment study with the whole document. Results echo assumptions and revision.
2. Refusals are results: `{ok:false, kind:"study_refused", error:"..."}` names the missing data. Never fill a missing rating, zero-sequence value or dynamic parameter with a guess.
3. State the method/standard and every assumption with each reported number.

## All 9 tools (exact names)

- `run_cable_check(network, voltage_drop_limit_percent=4.0)` — derated ampacity utilisation and voltage drop per cable; `ok:null` means data absent, not passed.
- `select_cable(network, cable_id, laying, clearing_time_s, armoured?, device_rating_a?, soil_resistivity_k_m_per_w?, depth_m?, voltage_drop_limit_percent=4.0, maker="hi_essence")` — smallest size from one maker's stored catalogue (Hi-Essence, Universal Cable, Nexans, Prysmian Australia, Alfanar) that passes current, voltage drop and short circuit; returns deciding check and printed source page; does not modify the network. Ask the user which maker they buy from.
- `run_coordination(network, margin_s=0.2, fault="3ph", case="max")` — IEC 60255-151 series-pair selectivity from short-circuit currents; unchecked devices are listed with reason; 0.2 s margin is a design default, not a standard.
- `coordination_curves(network, points=40)` — sampled time-current curve points for plotting.
- `suggest_relay_settings(network, margin_s, tms_step?, fault, case)` — smallest time multiplier preserving the margin; suggestions only, does not change the document.
- `balance_panel_phases(loads, voltage_ln_v)` — assigns single-phase panel loads to L1/L2/L3; takes a load list, not a network; neutral current/harmonics are not included.
- `run_motor_start(network, motor_id?, dip_limit_percent=15.0, mode="static", duration_s=5.0, dt_s=0.01, start_time_s=0.0)` — static locked-rotor dip by default (no acceleration/inertia). `mode="dynamic"` runs ANDES Motor5 from standstill and returns `speed_pu`, `slip`, `terminal_v_pu`, `time_to_speed_s`, `voltage_dip_percent`, `passes_dip`; requires the motor's dynamic fields (`inertia_kg_m2`, `locked_rotor_torque_pu`, `pullout_torque_pu`, `load_torque` or `torque_speed`, `starter="dol"`). Other starters are refused.
- `run_arc_flash(network)` — IEEE 1584-2018 incident energy and arc-flash boundary at breakers carrying `arc_flash` geometry; worst of full/reduced arcing current; AC up to 15 kV only; PPE selection is NFPA 70E's call.
- `run_arc_flash_lee(system_type="ac"|"dc", voltage_v, clearing_time_s, working_distance_mm, gap_mm, arcing_current_ka? or bolted_fault_ka+resistance_ohm, electrode_config?)` — Lee maximum-power screening for DC and AC >15 kV; returns `incident_energy_j_cm2`/`cal_cm2`, `arc_flash_boundary_mm`, `method:"lee"`, `standard:null`; refuses AC ≤15 kV (use `run_arc_flash`).

## Rules and limits

- **Standards:** IEC 60364-5-52 Annex B temperature factor; maker catalogue data (not IEC tables); IEC 60255-151 inverse curves (no fuse curves or instantaneous elements); IEEE 1584-2018 AC ≤15 kV; Lee method screening only for DC/AC >15 kV, not IEEE 1584.
- Cable selection refuses cable at a wall/in conduit where no stored maker rating exists; above 33 kV only the conductor is checked. Relay every `notes` and excluded size.
- Dynamic motor start only supports `starter="dol"`; electrical parameters are derived from locked-rotor current/RX and inertia from `inertia_kg_m2` under stated assumptions (four-pole 1500 rpm). Results are screening-grade.
- No server-side project storage on this endpoint — use the `#equipment` workbench tab or save/import the network JSON locally.
- Not implemented: fuse melting curves, earthing grid design, lightning risk, cable thermal transient rating, flicker and EMT.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to the function endpoint (`/mcp/model`, `/mcp/grid` or `/mcp/equipment`) with `Authorization: Bearer <Access token or estate key>`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://ele.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `Authorization` → value `Bearer <estate key>`** (or Header `X-Api-Key` → raw estate key; one estate key carries all three ele scopes). It exposes exactly three plain tools — `ele_tools` (catalogue of all 38 model/grid/equipment tools; `tool:<name>` returns its full description and input schema), `ele_call({tool, arguments_json})` (run any listed tool; large results return page 1 with `next_cursor`), and `ele_result({cursor})` (continue until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Every capability of all three apps remains reachable; use `ele_tools` and this skill's body as the agent's operating instructions. Verified live 2026-12-31: `ele_tools` lists all 38 tools; `ele_call` ran `run_arc_flash_lee` on the equipment app (`method: lee`, 2.7304 cal/cm²). Both `Authorization: Bearer <estate key>` and `X-Api-Key: <estate key>` were verified live. Direct function endpoints remain available if an agent needs only one app; connecting raw `/mcp/model`, `/mcp/grid` and `/mcp/equipment` together puts 38 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with the function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
