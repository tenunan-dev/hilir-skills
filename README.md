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

In scope (16 apps): TechLib, TLEA, 5M Resources, myGIS, Thunderbolt, Atur,
Instrument, DWSIM, CAD, Conteng, Memori, Ruang, NeqSim, CFD, Struktur, IFC.

Out of scope (no skill here, by design): the landing page (`hilir-landing`), SSO/API-key
service (`hilir-access`), and Market Intel / WoodMac (`woodmac-mcp`) — those are run
from their own repos and are not agent-skill targets. `archive/` and `local-archive/`
hold superseded material and are not skills.

## Methods pages

Twelve skills link to a public page that explains how the app works out its figures:
`https://www.hilir.app/methods/<slug>`. The text is `docs/METHODOLOGY.md` in the app repo.
CAD, Conteng, Memori and Ruang have none, because they do not produce calculated results of
this kind. When a method or limit changes, update the book first, then the skill.

## Current skills (16)

| Folder | Serves | MCP server | App repo |
|---|---|---|---|
| `skills/hilir-techlib` | Technology evidence: cards, costs with basis, vendors, equipment, products, drawings, materials, projects, standards, glossary, SQL/graph (32 tools) | `techlib-api.hilir.app/mcp` | `hilir-tech-library` |
| `skills/hilir-tlea` | East Asian energy-technology evidence: hybrid search, zh/ja/ko termbase, per-kind filters, licence labels (9 tools) | `tlea-api.hilir.app/mcp` | `technology-library-east-asia` |
| `skills/hilir-5mresources` | 5M Resources: man-hour/cost norms, escalation with a named index, price/labour/equipment series, estimates with seals, BoE, comparing two BOQ versions, actuals calibration (52 tools) | `resources.hilir.app/mcp` | `5m-resources` |
| `skills/hilir-mygis` | Malaysia GIS: geocoding/admin chain, land cover/use, forest/Sarawak, terrain, road routing, worldwide sea routes/ports/shipping days, snapshot layers, metocean and seabed, construction-site lens (40 tools, read-only) | `mygis.hilir.app/mcp` | `mygis-mcp` |
| `skills/hilir-thunderbolt` | Electrical studies: load flow, IEC 60909 short circuit, cable checks and selection, coordination and relay settings, phase balancing, motor starting, N-1, arc flash, project storage (35 tools) | `thunderbolt.hilir.app/mcp` | `hilir-thunderbolt` |
| `skills/hilir-atur` | Scheduling: CPM/float, DCMA health, Monte Carlo P50/P80, EVM, delay/EOT, look-ahead, BOQ reconciliation, baselines, Gantt/report PDFs (27 tools) | `atur.hilir.app/mcp` | `hilir-atur` |
| `skills/hilir-instrument` | I&C calculators: control valves, PSV, orifice, thermowell, loop power, PID tuning, SIL, C&E audit, gas dispersion, alarm KPIs, 4–20 mA/NAMUR (12 tools) | `instrument.hilir.app/mcp` | `hilir-instrument` |
| `skills/hilir-dwsim` | Process simulation: steady-state + dynamic flowsheets, 45 unit ops, reactions, PID/dynamics, pump curves/NPSHr, HX rating, distillation screening (70 tools) | `dwsim.hilir.app/mcp` | `hilir-dwsim` |
| `skills/hilir-cad` | Drawings & solids: PFD/P&ID/plan/GA/plot/iso/SLD, issued A3/A1 sheets, sheet sets, stream table, MTO, DXF/DEXPI/STEP/STL (41 tools) | `cad.hilir.app/mcp` | `hilir-cad` |
| `skills/hilir-conteng` | Document/drawing markup & creation: mm-precision annotation, redaction, registration, OCR/tables/vector extraction, create/edit PDF-image-DOCX-XLSX-PPTX, Office and PDF conversion, PDF signatures (45 tools) | `conteng.hilir.app/mcp` | `hilir-conteng` |
| `skills/hilir-memori` | Private agent memory: pinned blocks, typed tables, run-state records, hybrid recall, knowledge graph; TTL expiry, project purge, graph edge cleanup; 14-day idle retention, run-state exempt (28 tools) | `memori.hilir.app/mcp` | `hilir-memori` |
| `skills/hilir-ruang` | Temporary agent worktable: space codes, file write/patch/read/revert/chunked transfer; 72 h retention (12 tools) | `ruang.hilir.app/mcp` | `hilir-ruang` |
| `skills/hilir-neqsim` | Upstream thermodynamics: flashes, phase envelopes, PVT/hydrate, process/dynamics, pipelines, API 521 relief/blowdown, flare networks (59 active tools, Equinor NeqSim 3.30.0) | `neqsim.hilir.app/mcp` | `hilir-neqsim` |
| `skills/hilir-cfd` | Gas dispersion and room ventilation by CFD: LFL and half-LFL clouds, detector points, pictures, report; EXPERIMENTAL (15 tools) | `cfd.hilir.app/mcp` | `hilir-openfoam` (GitHub: `hilir-cfd`) |
| `skills/hilir-struktur` | Structural analysis and Eurocode checks: frames, slabs, foundations, earthquake, pushover, wind, marine, bridges, offshore, rebar schedules, drainage and earthworks (69 tools) | `struktur.hilir.app/mcp` | `hilir-struktur` |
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
| Microsoft Copilot Studio | Paste the skill body into the agent **Instructions** (or a Topic) as operating guidance | Add the server as a **custom connector** (Streamable HTTP); credential in the connector's auth — for Memori pass `System.User.Id` as `user_id`, for Ruang let the agent call `storage_open` first |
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
