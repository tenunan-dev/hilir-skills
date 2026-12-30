---
name: hilir-proc-hydraulics
description: Run pipeline hydraulics and surge through HILIR Process: NeqSim runPipeline (Beggs & Brill or two-fluid multiphase pressure/temperature/holdup/regime/erosion) and runWaterHammer (wave speed, Joukowsky, envelope, time series), plus local TSNet/WNTR MOC surge_validate, surge_run, surge_results, surge_examples for EPANET INP or network JSON to pressure envelopes, and NeqSim Meta-7. Use for pipeline profiles, water-hammer screening and network surge studies.
---

# HILIR Process Hydraulics — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/hydraulics` · scope `proc-hydraulics:run` · 13 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/hydraulics` is the pipeline hydraulics and surge function (13 tools: 9 NeqSim + 4 local TSNet/WNTR `surge_*`).

## Connect

```
URL:      https://proc.hilir.app/mcp/hydraulics   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-hydraulics:run
```

## NeqSim tools (9)

NeqSim Meta-7 + `runPipeline`, `runWaterHammer`. Golden path: `getCapabilities` → `searchComponents` → `getSchema`/`getExample` (`run_pipeline`, `run_water_hammer`) → `validateInput` → run → `validateResults` → `getBenchmarkTrust`. Most study tools take a JSON *string* argument; state engine 3.30.0, EOS, correlation/profile, closure time, design pressure and validation verdict. Water-hammer output is screening.

## TSNet surge tools (4, local Python)

- `surge_validate`: validate an EPANET `.inp` or compact network JSON (reservoirs, junctions, pipes, valves, options, events) — nodes/links, wavespeed, Courant time step, event targets.
- `surge_examples`: ready examples (`two_pipe_valve_closure`, `single_pipe_leak`).
- `surge_run`: MOC transient simulation; returns `result_id`, `overall`, per-node pressure/head envelope, metadata. Solves run in a dedicated queued subprocess worker — one at a time, max 2 queued, timeout and memory capped; long calls stream keepalives, so retry only on explicit busy.
- `surge_results`: stored result by `result_id` (envelope + decimated series; optional node filter / omit series). State the node and initial velocity with any Joukowsky comparison.

## Limits

`runPipeline` is steady-state only: multiphase transient flow assurance (slugging, ramp-up and shutdown) is not modelled by HILIR Process — use a dedicated transient multiphase simulator for those studies. `runWaterHammer` and the local `surge_*` tools cover single-phase liquid transients. Pipeline, water-hammer and surge results are screening calculations, not certified design.

Web UI tab: `https://proc.hilir.app/#hydraulics`. Other groups' tools return `-32601` naming the owning endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
