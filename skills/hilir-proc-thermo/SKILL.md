---
name: hilir-proc-thermo
description: Run Equinor NeqSim thermodynamics and custody standards through HILIR Process: searchComponents, runsFlash TP/PH/PS/TV/bubble/dew/hydrate, getPhaseEnvelope, getPropertyTable, runBatch, crossValidateModels, runPVT, runFlowAssurance, runChemistry, calculateStandard (ISO 6976/12213, AGA 3/7, GPA, ASTM), plus NeqSim Meta-7 and queryDataCatalog. Use for flashes, phase envelopes, fluid properties, hydrate/wax/corrosion screening, PVT experiments and gas/oil quality standards. Do not use for steady process flowsheets (proc-sim), DWSIM flowsheets (proc-flowsheet) or CFD (proc-cfd).
---

# HILIR Process Thermo — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/thermo` · scope `proc-thermo:run` · 17 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/thermo` is the NeqSim thermodynamics, PVT, flow-assurance and standards function (17 tools, Equinor NeqSim 3.30.0).

## Connect

```
URL:      https://proc.hilir.app/mcp/thermo   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-thermo:run
```

## Tools & golden path

Meta: `getCapabilities`, `getSchema`, `getExample`, `searchComponents`, `validateInput`, `validateResults`, `getBenchmarkTrust`, `queryDataCatalog`. Studies: `runFlash`, `getPhaseEnvelope`, `getPropertyTable`, `runBatch`, `crossValidateModels`, `runPVT`, `runFlowAssurance`, `runChemistry`, `calculateStandard`.

1. `getCapabilities` once per session.
2. `searchComponents` for every component name — a misspelt name silently changes the mixture.
3. `getSchema` (snake_case tool name, e.g. `run_flash`) and `getExample`; `getSchema(run_process, input)` is the flowsheet grammar.
4. `validateInput` and fix every issue it names before running.
5. Run the study tool (camelCase name).
6. `validateResults`; report non-convergence/missing phases/failed checks as findings, never quote them as results.
7. `getBenchmarkTrust` before a decision-grade use; quote VALIDATED/TESTED/EXPERIMENTAL and engine 3.30.0.

## Conventions & limits

- Always send values with units (`temperatureUnit` C/K/F; `pressureUnit` bara/barg/Pa/kPa/MPa/psi/atm). Composition is a JSON **string** for typed flash tools and a nested object inside `*Json` strings; mole fractions sum to 1.
- State engine, EOS, component slate, T/P with units and validation verdict.
- `runSIL`/`runLOPA` are disabled here (`-32601`); use `https://instrument.hilir.app/mcp` `sil_verify`.
- Other groups' tools return `-32601` naming the owning endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
