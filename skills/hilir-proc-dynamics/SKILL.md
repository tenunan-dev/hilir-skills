---
name: hilir-proc-dynamics
description: Run DWSIM process dynamics and PID tuning plus NeqSim runDynamic and the NeqSim Meta-7 set through HILIR Process: dynamics inspect, check, setup, objects, properties, monitors, events, state save, run, status, series/export, abort, analyse, controller create/tune, CEM, indicators, flowsheet resume helpers. Use for transient responses, PID tuning, cause-and-effect dynamics and NeqSim runDynamic. Do not use for steady-only NeqSim studies (proc-sim) or drawings (JELAS CAD).
---

# HILIR Process Dynamics — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/dynamics` · scope `proc-dynamics:run` · 33 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/dynamics` combines 25 DWSIM dynamics tools (sharing the DWSIM engine with `/mcp/flowsheet` and `/mcp/flowsheet-utils`) with NeqSim `runDynamic` and the shared NeqSim Meta-7 set (33 tools).

## Connect

```
URL:      https://proc.hilir.app/mcp/dynamics   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-dynamics:run
```

## DWSIM dynamics order

`dwsim_flowsheet_load` or create on `/mcp/flowsheet` → `dwsim_dynamics_inspect` → `dwsim_dynamics_check` → `dwsim_dynamics_setup` → `dwsim_dynamics_object` → `dwsim_dynamics_properties` (property IDs are not guessable) → `dwsim_dynamics_monitor` → `dwsim_dynamics_event` (property IDs only) → `dwsim_dynamics_state` (save) → `dwsim_dynamics_run` → `dwsim_dynamics_status` / `dwsim_dynamics_series` (preview; `dwsim_dynamics_export` writes the full CSV). Also `dwsim_dynamics_abort`, `_analyze`, `_diagnose`, `dwsim_indicator_add`, `dwsim_dynamics_cem`. PID: add `PIDController` with `dwsim_unitop_add`, wire with `dwsim_dynamics_controller` action=create, tune with `dwsim_dynamics_tune_pid`. Only one integration runs at a time. Resume helpers: `dwsim_flowsheet_load/save/summary/close/check` and `dwsim_solve_run`.

## NeqSim runDynamic

Follow the NeqSim golden path: `getCapabilities` → `searchComponents` → `getSchema` (`run_dynamic`) + `getExample` → `validateInput` → `runDynamic` → `validateResults` → `getBenchmarkTrust`. Send units with values (`C/K/F`, `bara/barg/Pa/kPa/MPa/psi/atm`); study tools take a JSON *string* argument. State engine 3.30.0, EOS, composition and validation verdict. Measured 2026-12-28: NeqSim model/session state is shared across upstream sessions, but do not depend on cross-group IDs. Allowlist rejects other groups' tools with `-32601` naming the owning endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
