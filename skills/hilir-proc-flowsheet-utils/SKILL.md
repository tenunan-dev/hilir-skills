---
name: hilir-proc-flowsheet-utils
description: Edit DWSIM reactions (conversion, equilibrium, Arrhenius kinetic, in-place edit), flowsheet graphics and XML export, and resume saved flowsheets through HILIR Process: reactionset_create, reactor_set_compounds, reaction_add/edit/list/remove, graphic_add/edit/list/remove/screenshot/screenshot_to_file, flowsheet_get_xml, flowsheet load/save/summary/close. Use for reaction chemistry, topology PNG screenshots, flowsheet XML and resume helpers. dwsim_unitop_add_external is disabled.
---

# HILIR Process Flowsheet Utils — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/flowsheet-utils` · scope `proc-flowsheet-utils:run` · 19 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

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

