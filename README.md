# hilir-skills

Canonical aggregator for the Hilir estate's agent skills. One subfolder per app, each
containing a `SKILL.md` in the portable [Agent Skills](https://agentskills.io) format
(frontmatter carries exactly `name` + `description`; `name` matches the subfolder).
Every skill is named **`hilir-<app>`**, with no `-mcp` ending:

```
skills/hilir-<app>/SKILL.md
```

Every skill teaches an agent to use one live `*.hilir.app` MCP server: how to connect,
the core loop, **every tool by its exact live name**, the working rules that bite, the
honest limits, and how the same file is used in any client (see
"Using these skills in any client" below). The copy here is canonical and
byte-identical to the mirror in each app repo at `skills/<skill-name>/SKILL.md`
(plus `.claude/skills/` / `.github/skills/` copies where those already existed).
Fix a skill here first, then re-copy it to the app repo — never fork the content there.

## Scope

In scope (26 skills across the estate): TechLib, TLEA, 5M Resources, myGIS, HILIR Electrical (model, grid, equipment), Atur, Instrument, Piping, Building Services (MEP), DWSIM/Process, CAD, Conteng, Memori, Ruang, NeqSim, CFD, Struktur, IFC.

Out of scope (no skill here, by design): the landing page (`hilir-landing`), SSO/API-key
service (`hilir-access`), and Market Intel / WoodMac (`woodmac-mcp`) — those are run
from their own repos and are not agent-skill targets. `archive/` and `local-archive/`
hold superseded material and are not skills.

## Methods pages

Twelve skills link to a public page that explains how the app works out its figures:
`https://www.hilir.app/methods/<slug>`. The text is `docs/METHODOLOGY.md` in the app repo.
CAD, Conteng, Memori and Ruang have none, because they do not produce calculated results of
this kind. When a method or limit changes, update the book first, then the skill.

## Current skills (26)

| Folder | Serves | MCP server | App repo |
|---|---|---|---|
| `skills/hilir-techlib` | Technology evidence: cards, costs with basis, vendors, equipment, products, drawings, materials, projects, standards, glossary, SQL/graph (32 tools) | `techlib-api.hilir.app/mcp` | `hilir-tech-library` |
| `skills/hilir-tlea` | East Asian energy-technology evidence: hybrid search, zh/ja/ko termbase, per-kind filters, licence labels, patents, diagrams, specs/chunks/aliases/gaps — 4 high-coverage tools on one MCP URL (paste in Copilot Studio, no JSON) | `tlea-api.hilir.app/mcp/` | `technology-library-east-asia` |
| `skills/hilir-5mresources` | 5M Resources: man-hour/cost norms, escalation with a named index, price/labour/equipment series, estimates with seals, BoE, comparing two BOQ versions, actuals calibration (52 tools) | `resources.hilir.app/mcp` | `5m-resources` |
| `skills/hilir-mygis` | Malaysia GIS: geocoding/admin chain, land cover/use, forest/Sarawak, terrain, road routing, worldwide sea routes/ports/shipping days, snapshot layers, metocean and seabed, construction-site lens (40 tools, read-only); minimal 3-tool Copilot Studio profile at `mygis.hilir.app/mcp/copilot` (`mygis_tools` + `mygis_call` + `mygis_result`; paging large results, image URLs) reaches all 40 tools | `mygis.hilir.app/mcp` | `mygis-mcp` |
| `skills/hilir-ele-model` | HILIR Electrical model: schema v2 authoring, validation, harmonic elements, motor dynamic fields, diagram/SVG export (22 tools); workbench `#model` tab includes the SLD canvas; compact Copilot profile `ele.hilir.app/mcp/copilot` | `ele.hilir.app/mcp/model` | `hilir-ele-model` |
| `skills/hilir-ele-grid` | HILIR Electrical grid: load flow, IEC 60909 short circuit, N-1, OpenDSS harmonics/frequency scan, ANDES transient stability/CCT (7 tools); workbench `#grid` tab; compact Copilot profile `ele.hilir.app/mcp/copilot` | `ele.hilir.app/mcp/grid` | `hilir-ele-grid` |
| `skills/hilir-ele-equipment` | HILIR Electrical equipment: cable check/selection, IEC 60255 coordination, motor start (static/dynamic), IEEE 1584 + Lee arc flash, phase balance (9 tools); workbench `#equipment` tab; compact Copilot profile `ele.hilir.app/mcp/copilot` | `ele.hilir.app/mcp/equipment` | `hilir-ele-equipment` |
| `skills/hilir-atur` | Scheduling: CPM/float, DCMA health, Monte Carlo P50/P80, EVM, delay/EOT, look-ahead, BOQ reconciliation, baselines, Gantt/report PDFs (27 tools) | `atur.hilir.app/mcp` | `hilir-atur` |
| `skills/hilir-instrument` | I&C calculators: valves/noise/actuator, PSV/rupture disc, orifice/RO, DP level, thermowell/temperature, loop power/IS, PID, SIL/LOPA, C&E audit, alarms, 4–20 mA/NAMUR, sample lag, units (21 tools) | `instrument.hilir.app/mcp` (+ `/mcp/copilot` 3-tool profile) | `hilir-instrument` |
| `skills/hilir-piping` | Piping calculators (15 tools): line sizing, pump hydraulics, pandapipes water networks, pipe class lookup, ASME B31.3 wall thickness and branch reinforcement, flange rating/bolting, support spans, expansion loops, vibration screening, ASTM C680 insulation and 3D pipe stress; compact Copilot profile `piping.hilir.app/mcp/copilot` | `piping.hilir.app/mcp` | `hilir-piping` |
| `skills/hilir-mep` | Malaysian building services: MS 1525 OTTV/RTTV, MS 1910 sprinkler hydraulics (EN 12845 default, NFPA 13 option), EnergyPlus single-room cooling load and ASHRAE psychrometrics (5 tools) | `mep.hilir.app/mcp` | `hilir-mep` |
| `skills/hilir-proc-flowsheet` | HILIR Process Flowsheet: steady-state DWSIM flowsheets, streams, unit ops, DOF, solve/diagnostics, scenarios (35 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/flowsheet` | `hilir-proc-flowsheet` |
| `skills/hilir-proc-dynamics` | HILIR Process Dynamics: DWSIM dynamics/PID/CEM + NeqSim runDynamic and Meta-7 (33 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/dynamics` | `hilir-proc-dynamics` |
| `skills/hilir-proc-flowsheet-utils` | HILIR Process Flowsheet Utils: DWSIM reactions, graphics/XML, resume helpers (19 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/flowsheet-utils` | `hilir-proc-flowsheet-utils` |
| `skills/hilir-proc-thermo` | HILIR Process Thermo: NeqSim flash, phase envelope, property table, PVT, flow assurance, chemistry, standards (17 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/thermo` | `hilir-proc-thermo` |
| `skills/hilir-proc-sim` | HILIR Process Sim: NeqSim steady process, equipment/utilities, model/session/state, sweeps, reports (32 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/sim` | `hilir-proc-sim` |
| `skills/hilir-proc-safety` | HILIR Process Safety: relief, flare, HAZOP, risk matrix, integrity screening + analytical gas dispersion (20 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/safety` | `hilir-proc-safety` |
| `skills/hilir-proc-field` | HILIR Process Field: reservoir material balance and field economics (9 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/field` | `hilir-proc-field` |
| `skills/hilir-proc-hydraulics` | HILIR Process Hydraulics: pipeline, water hammer + TSNet/WNTR surge tools (13 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/hydraulics` | `hilir-proc-hydraulics` |
| `skills/hilir-proc-cfd` | HILIR Process CFD: OpenFOAM gas dispersion/ventilation screening, EXPERIMENTAL (15 tools); compact Copilot profile `proc.hilir.app/mcp/copilot` | `proc.hilir.app/mcp/cfd` | `hilir-proc-cfd` |
| `skills/hilir-cad` | Drawings & solids: PFD/P&ID/plan/GA/plot/iso/SLD, issued A3/A1 sheets, sheet sets, stream table, MTO, DXF/DEXPI/STEP/STL (41 tools) | `cad.hilir.app/mcp` | `hilir-cad` |
| `skills/hilir-conteng` | Document/drawing markup & creation: mm-precision annotation, redaction, registration, OCR/tables/vector extraction, create/edit PDF-image-DOCX-XLSX-PPTX, Office and PDF conversion, PDF signatures (45 tools) | `conteng.hilir.app/mcp` | `hilir-conteng` |
| `skills/hilir-memori` | Private agent memory: pinned blocks, typed tables, run-state records, hybrid recall, knowledge graph; TTL expiry, project purge, graph edge cleanup; 14-day idle retention, run-state exempt (28 tools) | `memori.hilir.app/mcp` | `hilir-memori` |
| `skills/hilir-ruang` | Temporary agent worktable: space codes, file write/patch/read/revert/chunked transfer; 72 h retention (12 tools) | `ruang.hilir.app/mcp` | `hilir-ruang` |
| `skills/hilir-struktur` | Structural analysis and Eurocode checks: frames, slabs, foundations, composite, fire, class-4, raft, earthquake detailing, pushover, wind fatigue, wave impact, marine, bridges, railway, time history, offshore, rebar schedules, drainage and earthworks (85 tools); function endpoints `/mcp/{model,design,ground,bridges,marine,offshore,civil}`; compact Copilot profile `struktur.hilir.app/mcp/copilot` | `struktur.hilir.app/mcp` | `hilir-struktur` |
| `skills/hilir-ifc` | IFC models: upload and summarise, element and property-set reads, IDS 1.0 checks, volumetric clash detection with selectors and tolerance, IFC4 writing from a JSON plan (11 tools) | `ifc.hilir.app/mcp` | `hilir-ifc` |

Tool counts are the live `tools/list` counts at the last audit (2026-12-28) — see
`mcp-audit.md`. Every skill names its tools exactly; when count and list disagree,
`tools/list` wins (each skill says so).

## Using these skills in any client

The same `SKILL.md` file works everywhere — clients differ only in where the folder
goes and where the MCP credential lives. **Credentials never go in the skill file or
in chat**; the estate key (or Access JWT) lives only in the client's MCP
header/connector configuration, and the service name + scope per app are in each
skill's Connect section.

| Client | Skill loading | MCP connection |
|---|---|---|
| Claude Code / Claude | Native Agent Skills — copy the folder to `~/.claude/skills/<name>/` (personal), or commit `<app-repo>/.claude/skills/<name>/` | `claude mcp add --transport http <name> https://<app>.hilir.app/mcp --header "Authorization: Bearer <key>"` |
| GitHub Copilot (repo) | Commit `<app-repo>/.github/skills/<name>/SKILL.md` | Repo `.github/mcp.json` / Copilot MCP settings, same URL + header |
| Microsoft Copilot Studio | Paste the skill body into the agent **Instructions** (or a Topic) as operating guidance | Import the app's Power Automate/Power Platform connector where one ships (`https://access.hilir.app/connectors/<app>.swagger.json`, API Key auth; TLEA has 22 REST actions) or add the server via the **MCP wizard** (Streamable HTTP + OAuth 2.0, e.g. TLEA's 9 tools). For HILIR Process use the compact 3-tool profile `https://proc.hilir.app/mcp/copilot` (`proc_tools` + `proc_call` + `proc_result`; API key → Header → `X-API-Key` with an estate key) reaching all nine functions/193 tools filtered by the key's `proc-<function>:run` scopes; HILIR Electrical, myGIS and TechLib also serve `/mcp/copilot` profiles. For Memori pass `System.User.Id` as `user_id`, for Ruang let the agent call `storage_open` first |
| ChatGPT | Paste the body into custom-GPT / developer instructions | MCP connector (developer mode) where available; otherwise hand-call the same `tools/call` JSON-RPC shapes |
| Gemini | Paste the body into the Gem's instructions | MCP where the client supports it; otherwise hand-call as above |
| Mistral (Le Chat / Vibe) | Paste the body into the agent instructions | MCP connector where supported (Memori and Ruang were built for Copilot Studio / Mistral Vibe-class clients) |
| DeepSeek | Paste the body into the system prompt / agent config | MCP if the deployment supports it; otherwise hand-call as above. Start from the skill's loop — do not improvise tool names |
| Z.ai (GLM) | Paste the body into the agent instructions | MCP if supported; otherwise hand-call as above |

A client with **no** MCP support can still follow any skill: every Connect section
gives the URL, headers and the exact JSON-RPC `tools/call` names, and most servers
are stateless (one-shot calls, no session).

## Syncing (canonical → app repo)

```
cp skills/<name>/SKILL.md  /home/tenunan/repos/<app-repo>/skills/<name>/SKILL.md
# and, where they exist in the app repo:
cp skills/<name>/SKILL.md  /home/tenunan/repos/<app-repo>/.claude/skills/<name>/SKILL.md
cp skills/<name>/SKILL.md  /home/tenunan/repos/<app-repo>/.github/skills/<name>/SKILL.md
```

Verify byte-identity after copying (`sha256sum` both sides), then commit the skill
paths in each affected repo. Each app repo's `skills/README.md` points back here.

## Rules for contributors

- Frontmatter is exactly `name` + `description`. `description` is third-person,
  states what the skill serves and ends with "use when …" triggers; keep it
  ≤ 1024 characters (the Agent Skills limit) — it is the only text an agent sees
  when deciding to load the skill.
- Verify against the server, not memory: name every live tool exactly, state the
  live count, and re-check with `tools/list` / the server's `get_capabilities` /
  `*_info`-style discovery tool at each audit. `mcp-audit.md` is the record.
- One skill = one folder = one app. Do not add landing, access, or
  Market Intel/WoodMac skills here.
- No GitHub CI or deployments from this repo (standing policy): GitHub is code and
  docs storage only; run all builds/tests/deploys from the Mini PC.
