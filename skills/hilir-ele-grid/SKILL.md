---
name: hilir-ele-grid
description: Run system-wide electrical network studies on the HILIR Electrical grid MCP app (ele.hilir.app/mcp/grid) — AC load flow, IEC 60909-0 short circuit (3ph/2ph/1ph, max/min), N-1 contingency, OpenDSS harmonic power flow and frequency scan, ANDES transient stability and critical clearing time. Use when a network document needs load-flow voltages, fault levels, harmonic distortion/resonance, transient-stability trajectories or CCT; pair with hilir-ele-model for authoring.
---

# HILIR Electrical — Grid (`ele.hilir.app/mcp/grid`)

Endpoint `https://ele.hilir.app/mcp/grid` · scope `ele-grid:run` · **7 tools**. Part of HILIR Electrical: one hostname `ele.hilir.app`, a unified workbench at `https://ele.hilir.app/` and three function apps (`/mcp/model`, `/mcp/grid`, `/mcp/equipment`). The `#grid` tab runs these studies on the shared network; MCP calls are stateless studies on a network document.

## Connect

```
URL:      https://ele.hilir.app/mcp/grid   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    ele-grid:run
```

Calls to tools owned by another app return JSON-RPC `-32601` naming `https://ele.hilir.app/mcp/model` or `/mcp/equipment`.

## Core loop

1. Author and `validate_network` the document in `hilir-ele-model` (schema v2 harmonics/motor fields are accepted here too).
2. Run one study per call with the whole network document. Every study echoes its assumptions and revision; quote them with the numbers.
3. A study that cannot answer returns `{ok:false, kind:"study_refused", error:"..."}` naming the missing fields. Relay the refusal; do not estimate around it. A load flow with `converged:false` gives no valid numbers.

## All 7 tools (exact names)

- `run_loadflow(network, vm_min_pu?, vm_max_pu?)` — AC Newton–Raphson load flow: bus `vm_pu`/`v_kv`, branch loading/current/losses, violations and assumptions. Cable loading uses derated ampacity; an unrated cable is not checked.
- `run_shortcircuit(network, fault="3ph"|"2ph"|"1ph", case="max"|"min")` — IEC 60909-0:2016: `ikss_ka`, `ip_ka`, `ith_ka`, `skss_mva`, `kappa` and breaker checks. State fault type and case with every figure. `1ph` needs zero-sequence data on every element on the path and returns only `ikss_ka`; `case='min'` needs `ssc_min_mva`; a generator needs `rdss_ohm`. Refused without them.
- `run_contingency(network, include_sources=False)` — N-1 over cables, transformers and optionally sources. N-2 is not implemented.
- `run_harmonics(network, orders?)` — OpenDSS harmonic power flow from `harmonic_sources` spectra, `capacitor_banks` and `filters`; returns per-bus harmonic voltages, THD_V, IEEE 519-2014 voltage limits/pass-fail, per-branch THD_I and assumptions. No harmonic source means `study_refused`.
- `run_frequency_scan(network, bus?, orders?, h_min=1, h_max=31)` — driving-point impedance magnitude/angle versus order for the passive network; returns local impedance maxima as resonance candidates.
- `run_transient(network, dynamics, events?, options?)` — ANDES positive-sequence time-domain simulation. `dynamics.generators` needs one entry per source: `source_id`, `model` (`GENCLS` or `GENROU`), `inertia_s` (H; ANDES `M=2H`), `damping_pu` (D) and model params (`xd1` for GENCLS; full set for GENROU). Optional `avr`/`governor` pass through to named ANDES models. Events: `fault` (`bus`, `time_s`, `clear_time_s`, optional `xf`/`rf`), `line_trip` (`element_id`, `time_s`), `load_step` (`bus`, `time_s`, `delta_p_mw`/`factor`, `delta_q_mvar?`), `clear`. `options` needs `duration_s` (≤120 s); `dt_s` defaults 0.01. Returns sampled time series (`angle_deg`, `speed_pu`, `frequency_hz`, bus `vm_pu`/`angle_deg`), min/max voltage, max angle separation and stable flag.
- `find_cct(network, dynamics, fault, options?, tolerance_s=0.02, max_iterations=12)` — bisection for critical clearing time of a fault; returns `critical_clearing_time_s`, stable/unstable bounds and iterations (or reports stable at the whole duration).

## Rules and limits

- **Standards:** IEC 60909-0:2016 short circuit; IEEE 519-2014 voltage limits (current distortion is THD_I reporting, TDD table not assessed); ANDES transient stability screening with a default 180° angle-separation criterion.
- **Missing data:** never guess zero-sequence data, minimum source fault level, generator R''d, harmonic spectra, dynamic inertia/model parameters or event clearing times; each is refused naming the field.
- **Transient limits:** transformer vector-group phase shift is omitted in the positive-sequence transient model; PSS/E RAW/DYR direct import is not implemented; dynamics are needed for every source.
- **Harmonics limits:** source spectra are percent of fundamental current; harmonic loads are constant-power at fundamental; use IEEE 519 checks as screening and state the standard edition.
- No server-side project storage on this endpoint — use the `#grid` workbench tab or save/import the network JSON locally.
- Not implemented here: N-2/common-cause, fuse curves, earthing design, lightning risk, cable thermal transient rating, flicker and EMT.
