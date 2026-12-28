---
name: hilir-proc-flowsheet
description: Build, edit, solve and sweep steady-state DWSIM flowsheets on the HILIR Process server: compounds, property packages, streams, unit operations, connections, degrees of freedom, solver diagnostics, balances, scenarios and unit switching. Use for steady-state process simulation, stream tables, duties, pump/pipe/heat-exchanger calculations and why a flowsheet does not solve. Do not use for drawings (JELAS CAD), NeqSim thermodynamics (proc-thermo/sim) or CFD (proc-cfd).
---

# HILIR Process Flowsheet — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/flowsheet` · scope `proc-flowsheet:run` · 35 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

`https://proc.hilir.app/mcp/flowsheet` is the steady-state DWSIM function of HILIR Process (35 tools). It shares the DWSIM engine with `/mcp/dynamics` and `/mcp/flowsheet-utils`: a flowsheet created here is usable there by `flowsheet_id`.

## Connect

```
URL:      https://proc.hilir.app/mcp/flowsheet   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-flowsheet:run
```

The credential is an estate key from access.hilir.app or an Access JWT with `aud = https://proc.hilir.app`. Only this function's 35-tool allowlist is served; calls to other functions return JSON-RPC `-32601` naming their `/mcp/<function>` endpoint.

## Core loop

1. `dwsim_flowsheet_create` → keep `flowsheet_id`.
2. Add **all** compounds first (`dwsim_thermo_add_compounds`; `dwsim_thermo_list_compounds` with `query` to discover exact names). Compounds added later poison built objects (`COMPOUND_DRIFT`, unrepairable).
3. `dwsim_thermo_list_property_packages` → `dwsim_thermo_set_property_package` (shells: `PR`, `SRK`, `IAPWS-IF97`).
4. Streams and unit operations: `dwsim_stream_add_material/_add_energy/_set_conditions`, `dwsim_unitop_add`, `dwsim_unitop_connect` (atomic). Set `dwsim_pipe_profile_set` and `dwsim_pump_curve_set` where needed.
5. Drive `dwsim_flowsheet_degrees_of_freedom` to zero (fill `dwsim_unitop_set`; set `CalcMode` together with its value or the solve reports `UNIT_HAD_NO_EFFECT`). Never trust `set: true` alone.
6. `dwsim_flowsheet_check` before solving; fix findings, then `dwsim_solve_run`. Trust `findings[]`, not `ok` alone; controllers/gauges are listed in `not_applicable_steady_state`.
7. Read results: `dwsim_unitop_get_results` summary (`duty_kW`), `dwsim_stream_get_results` (material phases and `energy_flow_kW`), `dwsim_flowsheet_stream_table`, `dwsim_flowsheet_balance`. Use `dwsim_solve_diagnostics` / `dwsim_explain_finding` / `dwsim_explain_result` when unclear. `dwsim_scenario_snapshot` / `dwsim_scenario_compare` compare design cases. `dwsim_object_remove` / `dwsim_object_rename` / `dwsim_unitop_disconnect` repair the graph. `dwsim_flowsheet_close` when finished.

## Conventions & limits

- Files: `/tmp` is container-local scratch (flat paths, no mkdir); `/opt/dwsim-mcp/data` is the persistent shared store — never write test files there; no tool deletes files.
- Screenshot is a topology PNG only (`dwsim_graphic_screenshot` lives on `/mcp/flowsheet-utils`), not a PFD/P&ID.
- Results are engineering screening; verify convergence and balances, and state the property package and units.

