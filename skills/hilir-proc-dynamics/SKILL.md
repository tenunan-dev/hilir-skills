---
name: hilir-proc-dynamics
description: Run DWSIM process dynamics and PID tuning plus NeqSim runDynamic and the NeqSim Meta-7 set through HILIR Process: dynamics inspect, check, setup, objects, properties, monitors, events, state save, run, status, series/export, abort, analyse, controller create/tune, CEM, indicators, flowsheet resume helpers. Use for transient responses, PID tuning, cause-and-effect dynamics and NeqSim runDynamic. Do not use for steady-only NeqSim studies (proc-sim) or drawings (JELAS CAD).
---

# HILIR Process Dynamics — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/dynamics` · scope `proc-dynamics:run` · 33 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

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

