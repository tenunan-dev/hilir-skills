---
name: hilir-proc-cfd
description: Run gas-dispersion and room-ventilation CFD through HILIR Process (proc.hilir.app/mcp/cfd, OpenFOAM, 15 tools): steady methane, propane or hydrogen releases outdoors in wind around obstacles, gas rising from a liquid pool, and leaks/air flow in ventilated rooms — half-LFL/LFL cloud extents and volumes, detector/intake concentrations, air changes, pictures and Markdown report. Results are EXPERIMENTAL screening; not for toxic gas, fire, explosion, unexpanded high-pressure jets or hilly terrain.
---

# HILIR Process CFD — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/cfd` · scope `proc-cfd:run` · 15 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/cfd` is the CFD-only function of HILIR Process (15 tools, OpenFOAM; runs on OVH VPS-2 behind the private Tailnet route). **Every result is EXPERIMENTAL** — pass that status on with every number.

## Connect

```
URL:      https://proc.hilir.app/mcp/cfd   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-cfd:run
```

The credential is an estate key from access.hilir.app or an Access JWT with `aud = https://proc.hilir.app`. `401` invalid/missing credential, `403` missing scope, `503` misconfigured. Cases and runs are private to the account.

## Loop

1. `get_capabilities`, then `get_case_schema` (format + worked examples: `dispersion` outdoors and `ventilation` in a room).
2. `case_create` with a case (`test: true` for throwaway work); it reports every problem at once and estimates cells per resolution. Stored cases never change — create another or use variants in `run_start`.
3. `mesh_generate` (optional) to check mesh quality before a long run.
4. `run_start` with `resolutions: ["coarse", "medium"]` for anything that matters; one run solves at a time for all users (minutes per run). Use `run_status` with `wait_seconds`; `run_cancel` to stop.
5. `results_get` (add `points` for detectors/intakes), `results_image` (`side`, `plan`), then `report` with every resolution in one call.

## Limits

Steady releases of methane/propane/hydrogen, neutral atmosphere (class D), flat ground, ≤100 m/s at ambient pressure. High-pressure leaks must be converted to an expanded source first. No toxic gases, fire or explosion; FDS fire/explosion consequence CFD is not implemented. Use the half-LFL cloud for safety distances. Every result is EXPERIMENTAL. Browser viewer tab: `https://proc.hilir.app/#cfd`. Other groups' tools return `-32601` naming the owning endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
