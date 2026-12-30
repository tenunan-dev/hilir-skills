---
name: hilir-proc-safety
description: Run HILIR Process safety, risk and integrity screening plus analytical gas dispersion: runRelief (API 520/521 screening), runFlareNetwork (radiation vs distance), runHAZOP/runHazopScenario, runRiskMatrix, runBarrierRegister, runSafetySystemPerformance, runRootCauseAnalysis, runMaterialsReview, runNorsokS001Clause10Review, runOpenDrainReview, runOperationalStudy, local gas_dispersion (Pasquill-Gifford Gaussian plume + GeoJSON), NeqSim Meta-7. Use for relief/flare/HAZOP/risk/integrity screening and plume footprints. SIL/LOPA stay in Instrument.
---

# HILIR Process Safety — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/safety` · scope `proc-safety:run` · 20 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/safety` is the safety, risk and integrity screening function (20 tools: 19 NeqSim + local `gas_dispersion` moved from hilir-instrument).

## Connect

```
URL:      https://proc.hilir.app/mcp/safety   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-safety:run
```

## Tools

- **NeqSim Meta-7 + screening (19):** `getCapabilities`, `getSchema`, `getExample`, `searchComponents`, `validateInput`, `validateResults`, `getBenchmarkTrust`; `runRelief`, `runFlareNetwork`, `runHAZOP`, `runHazopScenario`, `runRiskMatrix`, `runBarrierRegister`, `runSafetySystemPerformance`, `runRootCauseAnalysis`, `runMaterialsReview`, `runNorsokS001Clause10Review`, `runOpenDrainReview`, `runOperationalStudy`.
- **Local `gas_dispersion` (1):** pure-Python Pasquill-Gifford/Briggs Gaussian plume with ERPG/LFL thresholds, centreline profile, footprint area and optional WGS84 GeoJSON (when `origin_lat`/`origin_lon` supplied). Browser form: `https://proc.hilir.app/#safety`.

## Golden path & conventions

1. `getCapabilities` → `searchComponents` → `getSchema`/`getExample` → `validateInput` → study tool → `validateResults` → `getBenchmarkTrust`.
2. Give sensitivity analysis units; state engine 3.30.0, EOS, component slate, units and validation verdict.
3. Screening only: relief, flare, HAZOP, risk-matrix and dispersion outputs are aids, not certified design or code compliance — say so. `runSIL`/`runLOPA` are disabled (`-32601`); use `https://instrument.hilir.app/mcp` (`sil_verify`). Other groups' tools return `-32601` naming the owning endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
