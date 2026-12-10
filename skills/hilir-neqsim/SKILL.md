---
name: hilir-neqsim
description: Run upstream/midstream oil & gas thermodynamics and process simulation through the HILIR NeqSim MCP server (neqsim.hilir.app, Equinor NeqSim 3.30.0, 71 tools) — TP/UV flashes and phase envelopes, property tables, PVT and hydrate/flow-assurance studies, batch and steady-state/dynamic process simulation, pipelines, API 521 relief and blowdown, flare networks, equipment sizing, HAZOP scenarios and water hammer. Use whenever the user asks to flash a mixture, get a phase envelope or PVT curve, check hydrate risk, simulate a process or pipeline, size relief/blowdown or flare systems, or run a NeqSim study — and route plant-wide steady-state flowsheets needing a full unit-op flowsheet to DWSIM instead.
---

# HILIR NeqSim — upstream thermodynamics & process simulation over MCP

`neqsim.hilir.app` is a gated proxy to Equinor's **NeqSim MCP server 3.30.0** (71 tools,
exposed natively — this Worker adds auth, it does not rewrite the tool surface). NeqSim
is a thermodynamics/process engine for upstream and midstream oil & gas: flashes, phase
envelopes, PVT, hydrate and flow assurance, dynamic blowdown to API 521, relief and
flare networks. The engine's own discovery tools are authoritative: **call
`getCapabilities`, `getSchema` and `getExample` before any study tool, and trust
`tools/list` + their schemas over this file** — do not guess a parameter name.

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

## Tool families (exact key names — 71 total, `tools/list` is live truth)

- **Discovery & validation:** `getCapabilities`, `getSchema`, `getExample`,
  `validateInput`, `validateResults`, `calculateStandard`, `searchComponents`
- **Thermodynamics & phase behaviour:** `runFlash`, `getPhaseEnvelope`,
  `getPropertyTable`, `runBatch`
- **PVT, hydrate & flow assurance:** `runPVT`, `runFlowAssurance`
- **Process & safety simulation:** `runProcess`, `runDynamic`, `runPipeline`,
  `runRelief`, `runFlareNetwork`, `sizeEquipment`, `runHAZOP`, `runHazopScenario`,
  `runWaterHammer`

The remaining tools (compressor/anti-surge sizing, blowdown, utilities and further
study variants) are exposed natively — enumerate them with `tools/list` /
`getCapabilities` in-session and call them by the exact names returned. Never invent a
tool name from this list's families.

## Rules that bite

- **Component names are the engine's, not yours.** `searchComponents` first; a
  misspelled component silently changes the mixture.
- **State the phase model.** Flash/envelope/PVT answers depend on the thermo package
  and mixing rules in the schema — echo what was used (discover via `getSchema`).
- **Dynamic studies (blowdown, water hammer, `runDynamic`) need their transient
  inputs complete** — validate first; a steady-state answer is not a blowdown answer.
- **API 521 relief/flare results are screening numbers** from the stated inputs —
  present them with relieving cases, accumulation/backpressure assumptions, and the
  caveat that final relief design needs the site's code calculation and vendor data.

## Limits — state these honestly

- No drawings (PFD/P&ID belong to CAD), no electrical studies (Thunderbolt), no
  mechanical/fab design of vessels or piping from these results alone.
- For a plant-wide flowsheet built from unit operations (heaters, columns, reactors
  wired port-to-port in a steady-state flowsheet GUI sense), DWSIM is the estate's
  flowsheet tool; NeqSim is strongest at upstream thermodynamics, PVT/hydrate and
  dynamic relief/blowdown. Route accordingly and say which engine produced a number.
- Web UI: none for studies (sign-in wall only) — documents/PDFs are produced by
  wrapping results in Conteng/Ruang, not by this server.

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
  shapes by hand — start with `getCapabilities` so the tool names are exact.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
