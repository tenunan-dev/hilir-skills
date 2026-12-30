---
name: hilir-proc-sim
description: Run steady NeqSim process simulation, equipment sizing, utilities, model/session/state management, variable access, sweeps, streaming operations and reporting through HILIR Process: runProcess, runProcessLoop, sizeEquipment, designUtilities, manageModel/Session/State, saveSimulationState, compareSimulationStates, listSimulationUnits/UnitVariables, get/setSimulationVariable, getAdjustableParameters, diagnoseAutomation, runParametricStudy, streamSimulation, compareProcesses, generateReport/Visualization, composeWorkflow, runCapability, manageValidationProfile, runBioprocess, getProgress, NeqSim Meta-7. Use for flowsheeting, equipment/utility sizing, sweeps and reports.
---

# HILIR Process Sim — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/sim` · scope `proc-sim:run` · 32 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/sim` is the NeqSim steady process simulation, equipment, sweeps and reporting function (32 tools, Equinor NeqSim 3.30.0).

## Connect

```
URL:      https://proc.hilir.app/mcp/sim   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-sim:run
```

## Golden path

`getCapabilities` → `searchComponents` → `getSchema(run_process, input)` + `getExample` → `validateInput` → `runProcess`/`runProcessLoop` → `validateResults` → `getBenchmarkTrust`. Before unfamiliar process JSON read the schema and example, then repair diagnostics and check convergence plus mass/energy balance.

- Models & sessions: `manageModel` (register/revise/get/list/inspect/delete), `manageSession` (30-minute TTL incremental flowsheet), `manageState`, `saveSimulationState`, `compareSimulationStates`.
- Variables: `listSimulationUnits`, `listUnitVariables` (INPUT writable vs OUTPUT read-only), `getSimulationVariable`, `setSimulationVariable`, `getAdjustableParameters`, `diagnoseAutomation` after an addressing error.
- Sweeps & long operations: `runParametricStudy`, `compareProcesses`, `streamSimulation` + `getProgress` (operations principal-scoped, retained 30 minutes).
- Sizing/reporting: `sizeEquipment`, `designUtilities`, `generateReport` (Markdown), `generateVisualization` (SVG/Mermaid/HTML), `composeWorkflow`, `runCapability`, `manageValidationProfile`, `runBioprocess`.

## Conventions & limits

- Most study tools take ONE JSON *string* argument; always send units; composition sums to 1. Dot-addressed variables (`HP Sep.gasOutStream.temperature`).
- Results are engineering screening; state engine 3.30.0, EOS, composition, units and validation verdict. Measured 2026-12-28: NeqSim model/session state is shared across upstream sessions, but do not depend on cross-group IDs. Disabled tools (`runSIL`, `runLOPA`, etc.) and other groups' tools return `-32601`.
- Web UI tab: `https://proc.hilir.app/#sizing`.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
