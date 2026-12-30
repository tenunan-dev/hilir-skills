---
name: hilir-ele-equipment
description: Run equipment, protection and safety studies on the HILIR Electrical equipment MCP app (ele.hilir.app/mcp/equipment) — cable derating/selection, IEC 60255 coordination and relay settings, static and dynamic motor starting, IEEE 1584-2018 arc flash, Lee DC/>15 kV arc-flash screening and panel phase balance. Use when checking cables, breakers/relays, motor starts, arc flash or phase balance; pair with hilir-ele-model for authoring.
---

# HILIR Electrical — Equipment (`ele.hilir.app/mcp/equipment`)

Endpoint `https://ele.hilir.app/mcp/equipment` · scope `ele-equipment:run` · **9 tools**. Part of HILIR Electrical: one hostname `ele.hilir.app`, a unified workbench at `https://ele.hilir.app/` and three function apps (`/mcp/model`, `/mcp/grid`, `/mcp/equipment`). The `#equipment` tab runs these checks; MCP calls are stateless studies on a network document.

## Connect

```
URL:      https://ele.hilir.app/mcp/equipment   (Streamable HTTP, POST JSON-RPC 2.0, stateless)
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
Scope:    ele-equipment:run
```

Calls to tools owned by another app return JSON-RPC `-32601` naming `https://ele.hilir.app/mcp/model` or `/mcp/grid`.

## Core loop

1. Build the network in `hilir-ele-model`, validate it, then call the equipment study with the whole document. Results echo assumptions and revision.
2. Refusals are results: `{ok:false, kind:"study_refused", error:"..."}` names the missing data. Never fill a missing rating, zero-sequence value or dynamic parameter with a guess.
3. State the method/standard and every assumption with each reported number.

## All 9 tools (exact names)

- `run_cable_check(network, voltage_drop_limit_percent=4.0)` — derated ampacity utilisation and voltage drop per cable; `ok:null` means data absent, not passed.
- `select_cable(network, cable_id, laying, clearing_time_s, armoured?, device_rating_a?, soil_resistivity_k_m_per_w?, depth_m?, voltage_drop_limit_percent=4.0, maker="hi_essence")` — smallest size from one maker's stored catalogue (Hi-Essence, Universal Cable, Nexans, Prysmian Australia, Alfanar) that passes current, voltage drop and short circuit; returns deciding check and printed source page; does not modify the network. Ask the user which maker they buy from.
- `run_coordination(network, margin_s=0.2, fault="3ph", case="max")` — IEC 60255-151 series-pair selectivity from short-circuit currents; unchecked devices are listed with reason; 0.2 s margin is a design default, not a standard.
- `coordination_curves(network, points=40)` — sampled time-current curve points for plotting.
- `suggest_relay_settings(network, margin_s, tms_step?, fault, case)` — smallest time multiplier preserving the margin; suggestions only, does not change the document.
- `balance_panel_phases(loads, voltage_ln_v)` — assigns single-phase panel loads to L1/L2/L3; takes a load list, not a network; neutral current/harmonics are not included.
- `run_motor_start(network, motor_id?, dip_limit_percent=15.0, mode="static", duration_s=5.0, dt_s=0.01, start_time_s=0.0)` — static locked-rotor dip by default (no acceleration/inertia). `mode="dynamic"` runs ANDES Motor5 from standstill and returns `speed_pu`, `slip`, `terminal_v_pu`, `time_to_speed_s`, `voltage_dip_percent`, `passes_dip`; requires the motor's dynamic fields (`inertia_kg_m2`, `locked_rotor_torque_pu`, `pullout_torque_pu`, `load_torque` or `torque_speed`, `starter="dol"`). Other starters are refused.
- `run_arc_flash(network)` — IEEE 1584-2018 incident energy and arc-flash boundary at breakers carrying `arc_flash` geometry; worst of full/reduced arcing current; AC up to 15 kV only; PPE selection is NFPA 70E's call.
- `run_arc_flash_lee(system_type="ac"|"dc", voltage_v, clearing_time_s, working_distance_mm, gap_mm, arcing_current_ka? or bolted_fault_ka+resistance_ohm, electrode_config?)` — Lee maximum-power screening for DC and AC >15 kV; returns `incident_energy_j_cm2`/`cal_cm2`, `arc_flash_boundary_mm`, `method:"lee"`, `standard:null`; refuses AC ≤15 kV (use `run_arc_flash`).

## Rules and limits

- **Standards:** IEC 60364-5-52 Annex B temperature factor; maker catalogue data (not IEC tables); IEC 60255-151 inverse curves (no fuse curves or instantaneous elements); IEEE 1584-2018 AC ≤15 kV; Lee method screening only for DC/AC >15 kV, not IEEE 1584.
- Cable selection refuses cable at a wall/in conduit where no stored maker rating exists; above 33 kV only the conductor is checked. Relay every `notes` and excluded size.
- Dynamic motor start only supports `starter="dol"`; electrical parameters are derived from locked-rotor current/RX and inertia from `inertia_kg_m2` under stated assumptions (four-pole 1500 rpm). Results are screening-grade.
- No server-side project storage on this endpoint — use the `#equipment` workbench tab or save/import the network JSON locally.
- Not implemented: fuse melting curves, earthing grid design, lightning risk, cable thermal transient rating, flicker and EMT.
