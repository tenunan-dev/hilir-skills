---
name: hilir-proc-sim
description: Run steady NeqSim process simulation, equipment sizing, utilities, model/session/state management, variable access, sweeps, streaming operations and reporting through HILIR Process: runProcess, runProcessLoop, sizeEquipment, designUtilities, manageModel/Session/State, saveSimulationState, compareSimulationStates, listSimulationUnits/UnitVariables, get/setSimulationVariable, getAdjustableParameters, diagnoseAutomation, runParametricStudy, streamSimulation, compareProcesses, generateReport/Visualization, composeWorkflow, runCapability, manageValidationProfile, runBioprocess, getProgress, NeqSim Meta-7. Use for flowsheeting, equipment/utility sizing, sweeps and reports.
---

# HILIR Process Sim — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/sim` · scope `proc-sim:run` · 32 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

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
- Web UI viewer tab (Phase 3b): `https://proc.hilir.app/#sizing`.

