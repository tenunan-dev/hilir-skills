---
name: hilir-proc-field
description: Run NeqSim reservoir material balance and field-development economics through HILIR Process: runReservoir (tank-model with producers/injectors and multi-year depletion, pressure/volumes/cumulative production), runFieldEconomics (NPV, IRR, payback, cash flow, fiscal regimes NCS/UK/Brazil/US-GOM, decline profiles) plus NeqSim Meta-7. Use for reservoir forecasting and field economics screening.
---

# HILIR Process Field — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/field` · scope `proc-field:run` · 9 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

`https://proc.hilir.app/mcp/field` is the reservoir material balance and field economics function (9 tools, Equinor NeqSim 3.30.0).

## Connect

```
URL:      https://proc.hilir.app/mcp/field   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-field:run
```

## Tools & golden path

`getCapabilities` → `searchComponents` → `getSchema`/`getExample` (`run_reservoir`, `run_field_economics`) → `validateInput` → `runReservoir` / `runFieldEconomics` → `validateResults` → `getBenchmarkTrust`. Also `getSchema`, `getExample`, `searchComponents`, `getCapabilities`, and NeqSim Meta tools.

- `runReservoir`: JSON *string* with components (mol fractions), model (SRK/PR), `reservoirTemperature_C`, `reservoirPressure_bara`, gas/oil/water volumes, producers (e.g. `{"flowRate":{"value":1.0,"unit":"MSm3/day"}}` — check `getExample`), optional `simulationYears`, `timeStepDays`.
- `runFieldEconomics`: JSON *string* with `mode` (`cashflow` or `productionProfile`), country (NO/UK/BR/US-GOM), capex/opex, oil/gas prices, production schedules or decline profile, discount rate.

## Limits

Tank-model/fiscal screening only — not a geological or simulation-model study; state engine 3.30.0, EOS, price/cost/fiscal assumptions and validation verdict. Web UI tab: `https://proc.hilir.app/#field`. Other groups' tools return `-32601` naming the owning endpoint.

