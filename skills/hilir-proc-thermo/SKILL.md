---
name: hilir-proc-thermo
description: Run Equinor NeqSim thermodynamics and custody standards through HILIR Process: searchComponents, runsFlash TP/PH/PS/TV/bubble/dew/hydrate, getPhaseEnvelope, getPropertyTable, runBatch, crossValidateModels, runPVT, runFlowAssurance, runChemistry, calculateStandard (ISO 6976/12213, AGA 3/7, GPA, ASTM), plus NeqSim Meta-7 and queryDataCatalog. Use for flashes, phase envelopes, fluid properties, hydrate/wax/corrosion screening, PVT experiments and gas/oil quality standards. Do not use for steady process flowsheets (proc-sim), DWSIM flowsheets (proc-flowsheet) or CFD (proc-cfd).
---

# HILIR Process Thermo — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/thermo` · scope `proc-thermo:run` · 17 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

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

