---
name: hilir-proc-hydraulics
description: Run pipeline hydraulics and surge through HILIR Process: NeqSim runPipeline (Beggs & Brill or two-fluid multiphase pressure/temperature/holdup/regime/erosion) and runWaterHammer (wave speed, Joukowsky, envelope, time series), plus local TSNet/WNTR MOC surge_validate, surge_run, surge_results, surge_examples for EPANET INP or network JSON to pressure envelopes, and NeqSim Meta-7. Use for pipeline profiles, water-hammer screening and network surge studies.
---

# HILIR Process Hydraulics — HILIR Process over MCP

Endpoint `https://proc.hilir.app/mcp/hydraulics` · scope `proc-hydraulics:run` · 13 tools. Part of HILIR Process: one hostname `proc.hilir.app`, nine function paths (`/mcp/<function>`), one glass sign-in and unified workbench at `https://proc.hilir.app/`.

`https://proc.hilir.app/mcp/hydraulics` is the pipeline hydraulics and surge function (13 tools: 9 NeqSim + 4 local TSNet/WNTR `surge_*`).

## Connect

```
URL:      https://proc.hilir.app/mcp/hydraulics   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    proc-hydraulics:run
```

## NeqSim tools (9)

NeqSim Meta-7 + `runPipeline`, `runWaterHammer`. Golden path: `getCapabilities` → `searchComponents` → `getSchema`/`getExample` (`run_pipeline`, `run_water_hammer`) → `validateInput` → run → `validateResults` → `getBenchmarkTrust`. Most study tools take a JSON *string* argument; state engine 3.30.0, EOS, correlation/profile, closure time, design pressure and validation verdict. Water-hammer output is screening.

## TSNet surge tools (4, local Python)

- `surge_validate`: validate an EPANET `.inp` or compact network JSON (reservoirs, junctions, pipes, valves, options, events) — nodes/links, wavespeed, Courant time step, event targets.
- `surge_examples`: ready examples (`two_pipe_valve_closure`, `single_pipe_leak`).
- `surge_run`: MOC transient simulation; returns `result_id`, `overall`, per-node pressure/head envelope, metadata. Solves run in a dedicated queued subprocess worker — one at a time, max 2 queued, timeout and memory capped; long calls stream keepalives, so retry only on explicit busy.
- `surge_results`: stored result by `result_id` (envelope + decimated series; optional node filter / omit series). State the node and initial velocity with any Joukowsky comparison.

## Limits

`runPipeline` is steady-state only: multiphase transient flow assurance (slugging, ramp-up and shutdown) is not modelled by HILIR Process — use a dedicated transient multiphase simulator for those studies. `runWaterHammer` and the local `surge_*` tools cover single-phase liquid transients. Pipeline, water-hammer and surge results are screening calculations, not certified design.

Web UI tab: `https://proc.hilir.app/#hydraulics`. Other groups' tools return `-32601` naming the owning endpoint.

