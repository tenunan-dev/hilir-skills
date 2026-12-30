---
name: hilir-proc-field
description: Run NeqSim reservoir material balance and field-development economics through HILIR Process: runReservoir (tank-model with producers/injectors and multi-year depletion, pressure/volumes/cumulative production), runFieldEconomics (NPV, IRR, payback, cash flow, fiscal regimes NCS/UK/Brazil/US-GOM, decline profiles) plus NeqSim Meta-7. Use for reservoir forecasting and field economics screening.
---

# HILIR Process Field — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/field` · scope `proc-field:run` · 9 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/field` is the reservoir material balance and field economics function (9 tools, Equinor NeqSim 3.30.0).

## Connect

```
URL:      https://proc.hilir.app/mcp/field   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-field:run
```

## Tools & golden path

`getCapabilities` → `searchComponents` → `getSchema`/`getExample` (`run_reservoir`, `run_field_economics`) → `validateInput` → `runReservoir` / `runFieldEconomics` → `validateResults` → `getBenchmarkTrust`. Also `getSchema`, `getExample`, `searchComponents`, `getCapabilities`, and NeqSim Meta tools.

- `runReservoir`: JSON *string* with components (mol fractions), model (SRK/PR), `reservoirTemperature_C`, `reservoirPressure_bara`, gas/oil/water volumes, producers (e.g. `{"flowRate":{"value":1.0,"unit":"MSm3/day"}}` — check `getExample`), optional `simulationYears`, `timeStepDays`.
- `runFieldEconomics`: JSON *string* with `mode` (`cashflow` or `productionProfile`), country (NO/UK/BR/US-GOM), capex/opex, oil/gas prices, production schedules or decline profile, discount rate.

## Limits

Tank-model/fiscal screening only — not a geological or simulation-model study; state engine 3.30.0, EOS, price/cost/fiscal assumptions and validation verdict. Web UI tab: `https://proc.hilir.app/#field`. Other groups' tools return `-32601` naming the owning endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
