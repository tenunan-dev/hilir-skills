---
name: hilir-ele-model
description: Author and validate electrical network documents on the HILIR Electrical model MCP app (ele.hilir.app/mcp/model) — schema v2 buses, sources, transformers, cables, loads, motors, breakers, harmonic sources, capacitor banks and filters; stateless add/update/remove/apply_changes, validation, example networks, diagram JSON and SVG export. Use when building, editing or checking an electrical network model before running grid or equipment studies; pair with hilir-ele-grid and hilir-ele-equipment.
---

# HILIR Electrical — Model (`ele.hilir.app/mcp/model`)

Endpoint `https://ele.hilir.app/mcp/model` · scope `ele-model:run` · **22 tools**; compact Copilot Studio profile at `https://ele.hilir.app/mcp/copilot` (3 gateway tools reaching all 38). Part of HILIR Electrical: one hostname `ele.hilir.app`, a unified workbench at `https://ele.hilir.app/` (`#model` contains the single-line-diagram canvas) and three function apps (`/mcp/model`, `/mcp/grid`, `/mcp/equipment`), each with its own scope and strict allowlist. Documents are stateless on the server. The workbench keeps the network in your browser and imports/exports JSON; sign in there for the Model, Grid and Equipment tabs.

## Connect

```
URL:      https://ele.hilir.app/mcp/model   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    ele-model:run
```

Calls to a tool owned by another app return JSON-RPC `-32601` naming `https://ele.hilir.app/mcp/grid` or `/mcp/equipment`.

## Core loop

1. Start from `get_example_network` (radial default; `mv_ring`, `gen_utility`; list with `list_example_networks`) or `create_network`. `get_network_schema` gives the field-level schema; `get_capabilities` lists what is implemented and refused.
2. Author statelessly: each `add_*` or edit takes the whole `network` document and returns the revised one. Thread the returned `network` into the next call. Use `apply_changes` to batch up to 500 edits in one round-trip.
3. Validate with `validate_network` before a study: `notes` are not errors but change the answer (missing ampacity, nameplate vs bus voltage mismatch); `ok:false` is an unsolvable document.
4. Export with `export_diagram` (JSON geometry) or `export_svg` (SVG text; width 200–10000, height 150–10000). Positions `x`/`y` are advisory; unplaced elements are reported in `at_origin`.

## Schema v2 additions

- `add_capacitor_bank(network, id, bus, kvar, vn_kv?, connection="star"|"delta")`
- `add_harmonic_source(network, id, bus, fundamental_a, spectrum=[{order>=2, pct, angle_deg?}], cos_phi=0.9)` — spectrum is percent of fundamental current; fundamental is modelled as a constant-power load.
- `add_filter(network, id, bus, tuned_order>1, kvar, kind="single_tuned"|"high_pass", q_factor=30)`.

Motor dynamic fields (optional, required only for `hilir-ele-equipment.run_motor_start(mode="dynamic")`): `inertia_kg_m2`, `locked_rotor_torque_pu`, `pullout_torque_pu`, `load_torque` (`constant`/`fan`/`pump`) or `torque_speed[]`, `starter`.

## All 22 tools (exact names)

- Context: `get_capabilities`, `get_network_schema`, `get_example_network`, `list_example_networks`
- Authoring: `create_network`, `add_bus`, `add_source`, `add_transformer`, `add_cable`, `add_load`, `add_motor`, `add_breaker`, `update_element`, `remove_element`, `set_assumptions`, `apply_changes`, `add_capacitor_bank`, `add_harmonic_source`, `add_filter`
- Check/export: `validate_network`, `export_diagram`, `export_svg`

## Rules and limits

- Missing or inconsistent data is reported by `validate_network` or returned as `{kind:"study_refused"}` by studies — never guessed.
- This app stores nothing server-side. Use the workbench at `https://ele.hilir.app/#model` or save/import the network JSON yourself; project_* storage is not part of HILIR Electrical.
- Network model is balanced three-phase AC; the schema does not model DC networks or electromagnetic transients.
- Keep the document revision (`revision`) with results so a reviewer can tell two numbers came from the same model.
- `validate_network` rejects unknown buses, duplicate ids and buses not connected to a source; a utility source needs `ssc_mva`, a generator needs `sn_mva` and `xd_pu`, and a single-phase short circuit later needs zero-sequence data on every element.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to the function endpoint (`/mcp/model`, `/mcp/grid` or `/mcp/equipment`) with `Authorization: Bearer <Access token or estate key>`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://ele.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `Authorization` → value `Bearer <estate key>`** (or Header `X-Api-Key` → raw estate key; one estate key carries all three ele scopes). It exposes exactly three plain tools — `ele_tools` (catalogue of all 38 model/grid/equipment tools; `tool:<name>` returns its full description and input schema), `ele_call({tool, arguments_json})` (run any listed tool; large results return page 1 with `next_cursor`), and `ele_result({cursor})` (continue until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Every capability of all three apps remains reachable; use `ele_tools` and this skill's body as the agent's operating instructions. Verified live 2026-12-31: `ele_tools` lists all 38 tools; `ele_call` reached `get_example_network` and `validate_network` on the model app. Both `Authorization: Bearer <estate key>` and `X-Api-Key: <estate key>` were verified live. Direct function endpoints remain available if an agent needs only one app; connecting raw `/mcp/model`, `/mcp/grid` and `/mcp/equipment` together puts 38 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with the function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
