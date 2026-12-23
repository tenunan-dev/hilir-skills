---
name: hilir-neqsim
description: Run upstream/midstream oil & gas thermodynamics and process simulation through the HILIR NeqSim MCP server (neqsim.hilir.app, Equinor NeqSim 3.30.0, 59 active tools; 12 upstream tools disabled at gateway) — TP/PH/PS flashes and phase envelopes, property tables, PVT and hydrate/flow-assurance studies, batch and steady-state/dynamic process simulation, pipelines, API 521 relief and blowdown, flare networks, equipment sizing, HAZOP screening and water hammer. Use whenever the user asks to flash a mixture, get a phase envelope or PVT curve, check hydrate risk, simulate a process or pipeline, size relief/blowdown or flare systems, or run a NeqSim study — route SIL/LOPA to HILIR Instrument (sil_verify) and plant-wide unit-op flowsheets to DWSIM instead.
---

# HILIR NeqSim — upstream thermodynamics & process simulation over MCP

`neqsim.hilir.app` is a gated proxy to Equinor's **NeqSim MCP server 3.30.0** (`59` active tools exposed; `12` of `71` upstream tools disabled at the gateway — this Worker adds auth, an agent-guidance layer, and gateway filtering without altering Equinor's upstream container, tool names, schemas or results). See `docs/CALCULATION-MANUAL.md` for all equations, benchmark trust tiers, and standards sources. NeqSim is a thermodynamics/process engine for upstream
and midstream oil & gas: flashes, phase envelopes, PVT, hydrate and flow assurance,
dynamic blowdown to API 521, relief and flare networks. The engine's own discovery tools
are authoritative: **call `getCapabilities`, `getSchema` and `getExample` before any
study tool, and trust `tools/list` + their schemas over this file** — do not guess a
parameter name.

The gateway writes the operating manual into the MCP `initialize` response
(`instructions`), and **prefixes** every `tools/list` description with a `[HILIR]`
note — purpose, when to use it, and the rule that prevents the common mistake —
ahead of the engine's own text, so a client that clamps or summarises long
descriptions still keeps it. High-traffic tools also carry a worked `Example:`
with the exact argument shape. Read those before choosing a tool; this file is
the shorter overview. A client keeps the catalogue it fetched at connect, so
reconnect after a server update.

## Connect

```
URL:      https://neqsim.hilir.app/mcp     (Streamable HTTP, POST JSON-RPC 2.0)
Headers:  Authorization: Bearer <credential>   (or x-api-key: <credential>)
```

The credential is an **estate key** from access.hilir.app with scope **`neqsim:run`**, or
an Access JWT with `aud = https://neqsim.hilir.app`. Discovery (anonymous):
`/.well-known/oauth-protected-resource`. There is no web UI for studies — the web
address is a sign-in wall; do all work through an agent. A 401 = no/invalid credential;
a 403 = valid credential without `neqsim:run` — ask the human to fix the grant.

## The loop

1. **Discover.** `getCapabilities` (what the engine version exposes), then
   `searchComponents` for the exact component names the engine knows (never invent a
   component spelling), then `getSchema` for the tool you are about to call and
   `getExample` for a worked input shape.
2. **Validate before you run.** `validateInput` the study JSON; fix what it names.
3. **Run.** Call the study tool (`runFlash`, `runPVT`, `runProcess`, …). Case/field
   names come from the schema — NeqSim's native names are camelCase and exact.
4. **Validate results.** `validateResults` the returned study; report non-convergence,
   missing phases or out-of-range outputs as findings, never as numbers.
5. **Report with basis**: engine version (3.30.0), thermodynamic model/package the
   schema defaulted to or you chose, component slate with mole fractions, and every
   input assumption. A flash without its mixture and model is not reproducible.

## Argument shapes that fail (measured, not guessed)

Two shapes cause most failed calls. Both were reproduced against the live server:

- **A composition is always a JSON *string*, never an object.** Even the "typed field"
  tools (`runFlash`, `runBatch`, `getPropertyTable`, `getPhaseEnvelope`) require
  `components` as text: passing `{"methane":0.9}` fails with `components: Expected string`.
  Send `JSON.stringify(...)`, i.e. the string `'{"methane":0.9,"ethane":0.1}'`.
- **Every `*Json` argument is a string of JSON, one level deep.** `reliefJson`,
  `pvtJson`, `processJson`, `standardJson`, `flowAssuranceJson` take a serialized
  object — but the composition *inside* it stays a nested JSON object. Do not
  stringify twice, and do not pass a nested object where the schema says string.

Also fixed by the schema, not by prose: temperatures need `temperatureUnit`, pressures
need `pressureUnit`, and `bara` is absolute while `barg` is gauge. Mole fractions must
sum to 1.0.

## A worked call (verified against the live server)

```jsonc
// runFlash — components is a STRING, everything else is typed
{
  "components": "{\"methane\":0.9,\"ethane\":0.1}",
  "temperature": 25, "temperatureUnit": "C",
  "pressure": 50,    "pressureUnit": "bara",
  "eos": "SRK", "flashType": "TP"
}
```

That returns one gas phase with density ≈ 39.2 kg/m³ and Z ≈ 0.900 at 25 °C, 50 bara
(molar mass 17.45 g/mol); `validateResults` on the output then answers
`PASS — No issues found.` with `engineeringReviewRequired: true`. Quote those numbers
only with the composition, the EOS and the units beside them.

For a flowsheet, do not author JSON from memory: `getExample` with
`category="process"`, `name="simple-separation"`, then pass that JSON as the
`processJson` **string**.

## Golden-path conventions

- **Call names are camelCase; schema lookup is snake_case.** Call `runRelief`, but ask
  `getSchema`/`getExample` for `run_relief`. Mixing the two forms fails.
- **Always send a value with its unit field**: `temperatureUnit` (`C`/`K`/`F`),
  `pressureUnit` (`bara`/`barg`/`Pa`/`kPa`/`MPa`/`psi`/`atm`). `bara` is absolute —
  never feed a gauge value into it.
- **State the equation of state**: `SRK` (general), `PR`, `CPA` (water/glycol/methanol),
  `GERG2008` (custody-quality gas), `PCSAFT`, `UMRPRU`. The same flash gives different
  answers under different EOS — a number without its EOS is not reproducible.
- **`getBenchmarkTrust` before a number informs a decision** — quote its
  VALIDATED / TESTED / EXPERIMENTAL status and the engine version (3.30.0) with the answer.
- **Reuse flowsheets instead of rebuilding**: register once with `manageModel` and pass
  the returned `modelId` wherever a tool expects `processJson`; use `manageSession`
  (30-minute TTL) for iterative construction; for many setpoint trials use
  `runProcessLoop` (build once, re-converge each trial) after
  `getAdjustableParameters`. For long sweeps use `streamSimulation` and poll progress
  (`getProgress`) instead of one blocking call.
- **Process variables use dot notation** (`'HP Sep.gasOutStream.temperature'`): discover
  addresses with `listSimulationUnits` → `listUnitVariables`, read/set with
  `getSimulationVariable`/`setSimulationVariable`; if an address fails, call
  `diagnoseAutomation` before trying another spelling.
- **Imported/converted models** (UniSim, P&ID extracts): use `crossValidateModels`
  across equations of state and quote the spread, not one model's number.
- **Outputs**: `generateVisualization` makes charts and `generateReport` makes Markdown
  reports — this server produces no PDFs or CAD files (wrap results in Conteng/Ruang/CAD).

## Tool families (exact key names — 59 active, `tools/list` is live truth)

- **Discovery & validation:** `getCapabilities`, `getSchema`, `getExample`,
  `searchComponents`, `validateInput`, `validateResults`, `getBenchmarkTrust`,
  `queryDataCatalog`, `getProgress`
- **Thermodynamics & phase behaviour:** `runFlash`, `getPhaseEnvelope`,
  `getPropertyTable`, `runBatch`, `crossValidateModels`
- **PVT, hydrate & flow assurance:** `runPVT`, `runFlowAssurance`, `runChemistry`
- **Process & pipelines:** `runProcess`, `runDynamic`, `runPipeline`, `runProcessLoop`,
  `sizeEquipment`, `designUtilities`, `manageModel`, `manageSession`, `manageState`,
  `saveSimulationState`, `compareSimulationStates`, `listSimulationUnits`,
  `listUnitVariables`, `getSimulationVariable`, `setSimulationVariable`,
  `getAdjustableParameters`, `diagnoseAutomation`
- **Studies & sweeps:** `runParametricStudy`, `streamSimulation`, `compareProcesses`
- **Safety & integrity:** `runRelief`, `runFlareNetwork`, `runWaterHammer`, `runHAZOP`,
  `runHazopScenario`, `runRiskMatrix`, `runBarrierRegister`,
  `runSafetySystemPerformance`, `runRootCauseAnalysis`, `runMaterialsReview`,
  `runNorsokS001Clause10Review`, `runOpenDrainReview`, `runOperationalStudy`
- **Domain:** `runReservoir`, `runFieldEconomics`, `runBioprocess`, `calculateStandard`
- **Reporting & orchestration:** `generateReport`, `generateVisualization`,
  `composeWorkflow`, `runCapability`
- **Administration:** `manageValidationProfile`

### Disabled upstream tools (12 — disabled at gateway, not removed)
- **Safety duplicates (routed to `hilir-instrument`):** `runSIL` and `runLOPA` are disabled at the HILIR gateway (`tools/list` omits them; `tools/call` returns JSON-RPC `-32601`). Use **`instrument:sil_verify`** (`https://instrument.hilir.app/mcp`), which implements IEC 61508-6 Annex B + Route 1H (`beta`, imperfect `PTC`, `MTTR`, SFF/HFT).
- **Non-HILIR admin/meta tools:** `manageSecurity`, `manageIndustrialProfile`, `checkToolAccess`, `composeMultiServerWorkflow`, `solveTask`, `bridgeTaskWorkflow`, `runAgenticEngineering`, `getAutomationLearningReport`, `inspectApi`, `runPlugin`.

Call active tools by the exact names `tools/list` returns.

## Rules that bite

- **Component names are the engine's, not yours.** `searchComponents` first; a
  misspelled component silently changes the mixture.
- **State the phase model.** Flash/envelope/PVT answers depend on the thermo package
  and mixing rules in the schema — echo what was used (discover via `getSchema`).
- **Dynamic studies (blowdown, water hammer, `runDynamic`) need their transient
  inputs complete** — validate first; a steady-state answer is not a blowdown answer.
- **Input problems return diagnostics, not exceptions.** Read what `validateInput`
  or the tool reported, change the input, validate again — never re-send an unchanged
  failing request.
- **API 521 relief/flare results are screening numbers** from the stated inputs —
  present them with relieving cases, accumulation/backpressure assumptions, and the
  caveat that final relief design needs the site's code calculation and vendor data.
  The same label applies to risk-matrix, HAZOP, water-hammer, flare
  radiation and barrier outputs: screening, never an issued design. (SIL/LOPA belong to `instrument:sil_verify`.)
- **The gateway is stateful on your behalf.** It keeps one upstream session per
  credential and replays once if that session goes stale, so a stateless one-shot call
  still works. You do not need to manage `mcp-session-id` yourself.

## Discovery beyond tools

- `resources/list` exposes `neqsim://` catalogues: components, models, standards, data
  tables, example catalog, schema catalog.
- `prompts/list` exposes guided workflows (`design_gas_processing`,
  `dynamic_simulation`, `co2_ccs_chain`, `biorefinery_analysis`, …). Read the matching
  prompt before a long study.
- `getBenchmarkTrust` gives VALIDATED / TESTED / EXPERIMENTAL status and reference cases
  for a tool — quote that status next to any number that informs a decision.

## Limits — state these honestly

- No drawings (PFD/P&ID belong to CAD), no electrical studies (Thunderbolt), no
  mechanical/fab design of vessels or piping from these results alone.
- For a plant-wide flowsheet built from unit operations (heaters, columns, reactors
  wired port-to-port in a steady-state flowsheet GUI sense), DWSIM is the estate's
  flowsheet tool; NeqSim is strongest at upstream thermodynamics, PVT/hydrate and
  dynamic relief/blowdown. Route accordingly and say which engine produced a number.
- Web UI: none for studies (sign-in wall only) — documents/PDFs are produced by
  wrapping results in Conteng/Ruang, not by this server.

## How the figures are worked out

<https://www.hilir.app/methods/neqsim> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- The answer depends on the equation of state, so name the one you used. Safety results are screening only.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode, OpenCode**: reads
  `SKILL.md` natively (folder name = `name`; the `description` decides when it loads).
  In OpenCode, enable MCP servers in `opencode.jsonc` under `mcp.servers`; the neqsim
  entry is Streamable HTTP with the credential in the `Authorization` header.
- **Microsoft Copilot Studio**: add the MCP server as a custom connector (Streamable
  HTTP, credential in the connector's auth header). Copilot Studio does not state that it
  reads `initialize.instructions`, and makers cannot edit MCP tool descriptions, so paste
  the agent block from `docs/COPILOT-AGENT.md` (full or short) into the agent's
  **Instructions** and keep the enabled tool set small — that file also has the server
  name/description to enter and test prompts.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — start with `getCapabilities` so the tool names are exact.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
