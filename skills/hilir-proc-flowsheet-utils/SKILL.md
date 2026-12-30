---
name: hilir-proc-flowsheet-utils
description: Edit DWSIM reactions (conversion, equilibrium, Arrhenius kinetic, in-place edit), flowsheet graphics and XML export, and resume saved flowsheets through HILIR Process: reactionset_create, reactor_set_compounds, reaction_add/edit/list/remove, graphic_add/edit/list/remove/screenshot/screenshot_to_file, flowsheet_get_xml, flowsheet load/save/summary/close. Use for reaction chemistry, topology PNG screenshots, flowsheet XML and resume helpers. dwsim_unitop_add_external is disabled.
---

# HILIR Process Flowsheet Utils — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/flowsheet-utils` · scope `proc-flowsheet-utils:run` · 19 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`. Compact Copilot Studio profile at `https://proc.hilir.app/mcp/copilot` (3 gateway tools reaching all 193 tools across the nine functions, filtered by the credential's `proc-<function>:run` scopes).

`https://proc.hilir.app/mcp/flowsheet-utils` is the DWSIM reactions, graphics and XML utility function (19 tools) on the shared DWSIM engine (handles are shared with `/mcp/flowsheet` and `/mcp/dynamics`).

## Connect

```
URL:      https://proc.hilir.app/mcp/flowsheet-utils   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-flowsheet-utils:run
```

## Tools

- **Reactions (8):** `dwsim_reactionset_create`, `dwsim_reactor_set_compounds`, `dwsim_reaction_add_conversion`, `_add_equilibrium`, `_add_kinetic` (Arrhenius; unlisted compound orders default to 0), `dwsim_reaction_edit` (in place; pass only fields to change: stoichiometry, base_compound with stoichiometry, conversion_expression, lnkeq_expression, phase, description, new_name), `dwsim_reaction_list`, `dwsim_reaction_remove`. A Gibbs reactor needs BOTH outlets connected and `dwsim_reactor_set_compounds` once its feed is specified.
- **Graphics & XML (7):** `dwsim_graphic_add/edit/list/remove`; `dwsim_graphic_screenshot` returns the topology PNG as an MCP image content block (not a PFD/P&ID; JELAS CAD owns drawings); `dwsim_graphic_screenshot_to_file` saves to a path; `dwsim_flowsheet_get_xml` truncates at `max_chars` (default 50000 — use `dwsim_flowsheet_save` for full file).
- **Resume (4):** `dwsim_flowsheet_load/save/summary/close`.

## Rules

- `dwsim_unitop_add_external` is gateway-disabled and returns `-32601` (no external DLL templates are registered).
- Files: `/tmp` scratch (flat paths, no mkdir); `/opt/dwsim-mcp/data` persistent shared store — never write test files there; no tool deletes files.
- Other functions' tools return `-32601` naming their endpoint.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name = `name`; the description decides when it loads). Connect direct MCP clients to this function endpoint with `Authorization: Bearer <Access token or estate key>`; the full connection sheet is at `https://www.hilir.app/proc?setup`.
- **Microsoft Copilot Studio**: use the compact profile — **Tools → Add a tool → New tool → Model Context Protocol**. Server URL `https://proc.hilir.app/mcp/copilot`, Streamable HTTP, Authentication **API key → Header → `X-API-Key` → raw estate key** (or Header `Authorization` → value `Bearer <estate key>`). It exposes exactly three plain tools — `proc_tools` (with no arguments: the functions permitted by the key's `proc-<function>:run` scopes; `{function:"<name>"}` lists that function's tools; `{tool:"<name>"}` or `{tool:"<function>:<name>"}` returns its full description and input schema), `proc_call({tool, arguments_json})` (runs any permitted tool; shared names are qualified as `function:tool`; large results return page 1 with `next_cursor`), and `proc_result({cursor})` (continues until `done:true`; concatenate the `content` fields to rebuild the complete JSON). Images come back as short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour). Every tool permitted by the key's scopes remains reachable; use `proc_tools` and this skill's body as the agent's operating instructions. Direct function endpoints remain available if an agent needs only one function; connecting raw `/mcp/<function>` paths together puts up to 193 tools in one agent, above Copilot Studio's 25–30 recommended budget. Allow 12–24 hours for Copilot Studio's tool list to refresh after server changes, and confirm Power Platform data policies allow the MCP server. Verified live 2026-12-31 with an estate key: `proc_tools` listed all 9 functions and 20 safety tools, `proc_call` ran `safety:gas_dispersion` and `cfd:get_benchmarks`, and `proc_result` continued a 286k-character result; both `Authorization: Bearer` and `X-Api-Key` worked.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: use the client's MCP/connector settings with this function endpoint URL and a Bearer header, and paste this skill's body into the agent instructions where no skill file is supported. Where no MCP support exists, call the MCP JSON-RPC `tools/list` and `tools/call` shapes by hand.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives only in the client's MCP header/connector configuration. If a tool answers 401/403, the credential or its scope is wrong — ask the human; do not retry with a guessed key.
