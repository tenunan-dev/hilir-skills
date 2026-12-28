---
name: hilir-proc-safety
description: Run HILIR Process safety, risk and integrity screening plus analytical gas dispersion: runRelief (API 520/521 screening), runFlareNetwork (radiation vs distance), runHAZOP/runHazopScenario, runRiskMatrix, runBarrierRegister, runSafetySystemPerformance, runRootCauseAnalysis, runMaterialsReview, runNorsokS001Clause10Review, runOpenDrainReview, runOperationalStudy, local gas_dispersion (Pasquill-Gifford Gaussian plume + GeoJSON), NeqSim Meta-7. Use for relief/flare/HAZOP/risk/integrity screening and plume footprints. SIL/LOPA stay in Instrument.
---

# HILIR Process Safety — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/safety` · scope `proc-safety:run` · 20 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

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

