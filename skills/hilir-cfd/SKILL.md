---
name: hilir-cfd
description: Run gas-dispersion and room-ventilation CFD through the HILIR CFD MCP server (cfd.hilir.app) — 15 tools over OpenFOAM for steady methane, propane or hydrogen releases outdoors in wind around buildings and equipment, gas rising off a liquid pool, and leaks or air flow in ventilated rooms, giving LFL and half-LFL cloud extents and volumes, concentrations at detectors or air intakes, air changes, pictures and a Markdown report. Use when the user asks how far a flammable gas leak spreads, whether a gas cloud reaches a building, ignition source or air intake, where to put gas detectors, whether ventilation clears a leak, or for CFD of a release with obstacles. Results are EXPERIMENTAL screening; not for toxic gas, fire, explosion or high-pressure jets that have not been expanded first.
---

# HILIR CFD — gas dispersion and ventilation over MCP

`cfd.hilir.app` answers one question well: how far a **steady flammable gas leak** spreads,
outdoors in wind or inside a ventilated room. You send a case as JSON; the service builds
the mesh, runs OpenFOAM and reads the result. You never write solver files.

**Every result is EXPERIMENTAL.** Only one situation has been compared with a field
experiment, and CFD read too low there. Pass that status on with every number.

## Connect

```
URL:      https://cfd.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://cfd.hilir.app`) carrying the scope **`cfd:run`**, the single scope every
tool checks. `401` = missing or invalid credential; `403` = valid credential without the
scope (fix the grant, do not retry); `503` = the service has no working access settings.

Open without a credential: `GET /healthz`, `/llms.txt` (the operating guide) and
`/.well-known/oauth-protected-resource`. Cases, runs and shapes are private to the account.

## The loop

1. **`get_capabilities`**, then **`get_case_schema`** for the format and two worked
   examples: a leak beside a building, and a leak in a room.
2. **`case_create`** with `name` and `case` (`test: true` for throwaway work). It reports
   every problem at once, fills in defaults, and says how many cells each resolution needs.
   **A stored case never changes**: create another, or use `variants` in `run_start`.
3. **`mesh_generate`** (optional) checks the mesh in about a minute before a long run.
4. **`run_start`** with `resolutions: ["coarse", "medium"]` for anything that matters.
5. **`run_status`** with `wait_seconds` (up to 45) until the run is `completed`. One run
   solves at a time for all users: expect 5 to 15 minutes for coarse and 25 minutes or more
   for medium, plus any queue (`runs_ahead`). Tell the user this before starting.
6. **`results_get`** (add `points` for detectors or air intakes), **`results_image`**
   (`side` and `plan`), then **`report`** with every resolution in one call.

## The case

SI units, temperatures in °C. x is east, y is north, z is up, in metres.

| `type` | Required | Notes |
|---|---|---|
| `dispersion` | `release`, `wind` | Outdoors. `downwind_extent_m` 20–500 (default 100), up to 50 `obstacles` |
| `ventilation` | `room`, `openings` | Origin at the south-west floor corner. 2–20 openings of kind `supply`, `exhaust` or `open`; **at least one must be `open`**, and at least one a supply or exhaust with `flow_m3_s`. `release` is optional |

- **`release`**: `gas` (`methane`, `propane`, `hydrogen`), `mass_rate_kg_s` (up to 50),
  `position`; optional `direction`, `velocity_m_s` (0.1–100, default 10), `temperature_C`.
- **`wind`**: `speed_m_s` 1–20; `from_direction_deg` is where the wind comes **from**, so
  270 blows towards +x; `reference_height_m` 10 and `roughness_m` 0.03 by default.
- **`obstacles`**: `box`, `cylinder`, or an uploaded `geometry`. `centre` is the centre of the
  **base**, not of the body.

```json
{"type": "dispersion", "downwind_extent_m": 100,
 "release": {"gas": "methane", "mass_rate_kg_s": 1, "position": [0, 0, 1.5],
             "direction": [1, 0, 0], "velocity_m_s": 20},
 "wind": {"speed_m_s": 4},
 "obstacles": [{"shape": "box", "centre": [20, 0, 0], "size": [6, 10, 5], "heading_deg": 20}]}
```

## The 15 tools

| Tool | Use it for |
|---|---|
| `get_capabilities` | What can be modelled, limits, versions, validation status. Call first |
| `get_case_schema` | Case format as JSON Schema, with two worked examples |
| `get_benchmarks` | What has and has not been validated, per case type |
| `case_create` | Check and store a case; returns defaults and cells per resolution |
| `case_list` | Your cases, newest first |
| `case_open` | One case with its document, costs and runs |
| `case_delete` | Permanently delete a case and its results. Needs `confirm` = exact name unless it is a test case; cancel open runs first |
| `geometry_upload` | Store a closed STL as an obstacle (`stl_base64`, `unit` `m` or `mm`). Only if boxes and cylinders will not do |
| `mesh_generate` | Build and check the mesh without solving |
| `run_start` | Queue runs: every variant at every resolution, all or none |
| `run_status` | Queue place, stage, progress, mesh evidence |
| `run_cancel` | Stop a run; what it had computed is lost |
| `results_get` | Cloud extents and volumes, gas balance, convergence, warnings, other resolutions, values at `points` |
| `results_image` | PNG of gas concentration or air speed, `view` `side` or `plan` |
| `report` | Markdown report of up to 6 completed runs |

Trust `tools/list` over this table when they disagree.

## Rules that bite

- **`completed` is not `converged`.** Read `status` in `results_get`. Quote no number from a
  `not_converged` run: the answer was still changing.
- **Use the half-LFL cloud for safety distances, not the LFL cloud.** Against the Maplin
  Sands field trials CFD gave about two thirds of the measured gas, which is the unsafe side.
- **Compare resolutions.** In the service's own test the LFL distance was 19.5 m on the
  coarse mesh and 24.3 m on the medium one. Never give a coarse result alone as the answer.
- **A high-pressure leak must be expanded first.** It leaves as a sonic jet, and the service
  takes at most 100 m/s at ambient pressure and does not convert it. Work out the expanded
  source by a published method, and name the method.
- **Pools:** for gas rising off a liquid pool outdoors set `release.pool_diameter_m`, position
  height 0, the boil-off rate as `mass_rate_kg_s`, and normally the boiling point as
  `temperature_C`. The liquid itself is not modelled.
- **Variants** change only what the case already has, by dotted path:
  `{"label": "low wind", "set": {"wind.speed_m_s": 2}}`. Labels must be unique.
- **At most 6 open runs per account.** Variants multiply by resolutions: 3 variants at 2
  resolutions is already 6.
- **Read `points` within 7 days.** Inputs, results and pictures stay until the case is
  deleted, but the detailed field behind `points` is removed after 7 days.
- **Outdoor distances are measured from the release along the wind**, not along x.

## Limits — state these honestly

- Steady releases only: no release that stops or varies, and no liquid or two-phase release.
- Neutral atmosphere (class D) and flat ground only. Still nights, often the worst case for
  dispersion, are **not** covered: say so.
- No toxic gases, fire, explosion or ignition probability.
- 700,000 cells, 50 obstacles and 50,000 triangles per shape.
- Field comparison covers cold methane from a ground pool on open ground only, and was a
  narrow pass. Jets, propane, hydrogen, obstacles and rooms have none. `get_benchmarks`
  holds the figures.

## Working with the other Hilir apps

You carry the data between servers; none of them call each other.

- **Release rate**: from `hilir-dwsim` or `hilir-instrument`.
- **Quick first look**: `gas_dispersion` in `hilir-instrument` is an instant Gaussian plume
  with no obstacles. Use CFD when buildings, equipment or a room matter.
- **Site coordinates**: from `hilir-mygis`. **Drawings**: send to `hilir-cad`.

OPENFOAM® is a registered trade mark of OpenCFD Limited, producer and distributor of the
OpenFOAM software via www.openfoam.com. This offering is not approved or endorsed by
OpenCFD Limited.

## How the figures are worked out

<https://www.hilir.app/methods/cfd> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- Use the half-LFL distance: against field tests the model read too low.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server as a custom connector (Streamable
  HTTP, credential in the connector's auth header), and paste this skill's body into the
  agent's **Instructions** (or a Topic) as operating guidance.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows above still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
