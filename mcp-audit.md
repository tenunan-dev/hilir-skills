# MCP audit — hilir-skills

Document of record for MCP-server audits of the skills in this repo. Future audits
update this file in place; do not add dated copies.

**Audited: 2026-12-10** (previous audit 2026-11-26, nine skills). **Updated: 2026-12-20**, **2026-12-23** (twice), **2026-12-28**, **2026-12-30** and **2026-12-31**, below.

## Update 2026-12-31: HILIR Instrument v0.6.0 — 21 tools + compact Copilot profile live

- `https://instrument.hilir.app` upgraded to `v0.6.0`: **21 tools** (previous 11 plus `valve_noise`, `valve_actuator_thrust`, `rupture_disc_size`, `restriction_orifice_size`, `dp_level_range`, `temperature_sensor_check`, `is_loop_check`, `lopa_worksheet`, `analyzer_sample_lag`, `unit_convert`) and `sil_verify` inverse `solve_for="proof_test_interval"` mode.
- Added live compact Copilot Studio profile `POST https://instrument.hilir.app/mcp/copilot` — 3 flat tools (`instrument_tools`, `instrument_call`, `instrument_result`), 12,000-char paging (15-minute cursor TTL), protocol clamp to `2025-06-18`, single uvicorn worker, auth by Access JWT or estate key via `Authorization: Bearer` or `X-API-Key`.
- Full `/mcp` schemas flattened: `cases_json`, `subsystems_json`, `causes_json`, `effects_json`, `intersections_json`, `top_bad_actors_json`, `priority_counts_json`, `ipls_json`; legacy arrays still accepted server-side. Public `/llms.txt` and `/healthz/copilot` live.
- Verified live 2026-12-31 through `https://instrument.hilir.app`: healthz/copilot/llms/prm 200; unauth `/mcp` and `/mcp/copilot/` 401 (no 307); protocol clamp 2026-07-28 → 2025-06-18; `/mcp/copilot` `tools/list` = 3; `instrument_tools` = 21; `/mcp` `tools/list` = 21 with flat schemas; representative calls for all 11 new tools + `cases_json` via `instrument_call`; both `Authorization: Bearer` and `X-API-Key` work. Update v0.6.1: the internal team supplied EN 60534-8-3:2011 (IEC 60534-8-3:2010); `valve_noise` now implements Clause 5 + Clause 7 and reproduces all six Annex A examples. Update v0.6.2: added Clause 6.2/6.3/6.4 trims, Clause 8 measured efficiency/spectrum inputs and Clause 9 fixed downstream stages; Annex A.3 Example 7 reproduces 89 dB(A), tests 162 passed; licence handling stays internal. Retrieved standards/open-source/vendor/academic sources recorded in `hilir-instrument/docs/REFERENCES.md`.

## Update 2026-12-31: HILIR Process compact Copilot Studio profile

- Added `POST https://proc.hilir.app/mcp/copilot` (in `hilir-proc-ui`, Caddy default route) — 3 plain Copilot Studio tools (`proc_tools`, `proc_call`, `proc_result`) reaching all nine HILIR Process functions / 193 tools filtered by the caller's `proc-<function>:run` scopes. `proc_tools` lists permitted functions/tools and returns a tool's full description + input schema (`{function:"<name>"}` or `{tool:"<function>:<name>"}`); `proc_call({tool, arguments_json})` forwards the caller's own credential to the owning `/mcp/<function>` endpoint (shared names qualified as `function:tool`); `proc_result({cursor})` continues paged results (12,000-char pages, 15-minute cursor TTL). Image blocks become short-lived HTTPS `image_urls` under `/mcp-image/<token>` (1 hour, no auth, treat as short-lived secrets).
- Auth: Access JWT (verified locally) or estate key (validated by probing the nine function `/api/whoami` doors, cached 60 s) via `Authorization: Bearer` or `X-API-Key`; Copilot Studio uses **API key → Header → `X-API-Key`** (raw estate key). Full function surfaces remain at `/mcp/<function>`. Verified live 2026-12-31: `initialize`, `tools/list` (3 tools), `proc_tools` (9 functions), `proc_tools(function="safety")` (20 tools), `proc_call` (`safety:gas_dispersion`), CFD `tools/list` (15) + `cfd:get_benchmarks`, and paged `proc_result`.
- All nine `hilir-proc-*` skills now include the compact-profile connection steps; app-repo mirrors in each `hilir-proc-*` repo are byte-identical. Docs updated in `hilir-proc-ui`, `hilir-access` (`MCP-CLIENTS.md`, `MICROSOFT-CONNECTORS.md`) and `hilir-landing` (`src/apps.ts`).

## Update 2026-12-30: HILIR Electrical compact Copilot Studio profile

- Added `POST https://ele.hilir.app/mcp/copilot` — 3 plain Copilot Studio tools
  (`ele_tools`, `ele_call`, `ele_result`) reaching all 38 model/grid/equipment
  tools with the caller's exact `ele-<app>:run` scope checked per call and paged
  results (12,000-char pages, `ele_result` until `done:true`). Auth: Access JWT
  or estate key via `Authorization: Bearer` or `X-Api-Key`. API key Header mode
  is the documented Copilot Studio path; full function endpoints stay at
  `/mcp/model`, `/mcp/grid`, `/mcp/equipment`.
- Live verified 2026-12-31 on deployed `ele.hilir.app`: `/mcp/copilot` returns
  exactly `ele_tools`, `ele_call`, `ele_result` with plain schemas; `ele_tools`
  lists all 38 tools; `ele_call` reached `get_example_network` + `validate_network`
  (model), `run_loadflow` (grid, converged, 3 buses) and `run_arc_flash_lee`
  (equipment, Lee 2.7304 cal/cm²). Both `Authorization: Bearer` and `X-Api-Key`
  auth worked live; unauth is 401 and `/mcp/model/` now returns 401 instead of
  307. The three ele skills include the compact-profile connection steps; app
  and UI mirrors are byte-identical. Tool counts corrected in app AGENTS/README
  (model 22, grid 7, equipment 9).

## Update 2026-12-30 (D57): TLEA four-tool agent surface

- TLEA replaced its nine MCP tools with four high-coverage tools — `overview`, `search`,
  `list`, `get` — covering every compiled kind: 9 primary kinds (including diagram),
  plus `spec`, `chunk`, `term`, `alias`, `gap`; `get` returns full nested records and
  supports batches up to 20 ids (technology comparison). Diagram embeddings were added
  and search includes diagrams; evaluation stayed at paraphrase 0.95 / P@5 0.65 / MRR
  0.93, exact 1.00 / 0.64 / 0.96.
- Copilot Studio uses the **MCP URL directly**: `https://tlea-api.hilir.app/mcp/`
  (Streamable HTTP; Tools → Add a tool → New tool → Model Context Protocol) with
  **API key → Header → `X-API-Key`** (hilir Access estate key, `catalog:read`) or
  **OAuth 2.0 → Manual** via Access (resource `https://tlea-api.hilir.app`). No
  JSON/OpenAPI download or upload is needed. The legacy Power Automate connector
  v2.0.0 still mirrors the four operations (`GetOverview`, `SearchCatalog`,
  `ListRecords`, `GetRecord`) for existing flows; it is not the recommended path.
  TLEA stays read-only; no `CallMcpTool` wrapper. Mirror
  `technology-library-east-asia/skills/hilir-tlea/SKILL.md` is byte-identical.

## Update 2026-12-30: TLEA embeddings and Copilot Studio connector

- TLEA query embeddings moved from local `multilingual-e5-large` ONNX to OpenCode Go
  `gemini-embedding-2` (1024-d, cosine floor re-tuned to 0.50); the skill's `search`
  description now names the current model.
- TLEA's Power Automate / Copilot Studio connector
  (`https://access.hilir.app/connectors/tlea.swagger.json`, v1.1.0) was expanded from
  5 to **22 REST actions** (search, resolve, stats, facets, terms, gaps, and list + get
  for all 8 record kinds; `ResolveName` fixed to send `q`, dead `source` filter removed)
  with response schemas and `x-ms-summary` metadata (superseded by the D57 four-tool
  update above). The mirror in `technology-library-east-asia/skills/hilir-tlea/SKILL.md`
  is byte-identical.

## Update 2026-12-30: HILIR Electrical (three new skills, 38 tools)

- Live endpoints verified from the deployed apps on OVH `100.114.74.31`:
  `https://ele.hilir.app/mcp/model` — **22** tools, scope `ele-model:run`;
  `https://ele.hilir.app/mcp/grid` — **7** tools, scope `ele-grid:run`;
  `https://ele.hilir.app/mcp/equipment` — **9** tools, scope `ele-equipment:run`.
  Scopes are exact (`ele-model:run`, `ele-grid:run`, `ele-equipment:run`); the legacy
  `thunderbolt:run` alias and `hilir-thunderbolt` skill were retired. Each endpoint
  exposes only its own allowlist and returns `-32601` naming the owning `/mcp/<app>`
  for another app's tool.
- New skills `hilir-ele-model`, `hilir-ele-grid`, `hilir-ele-equipment` added; every
  live tool name is listed exactly. All three point to the unified workbench at
  `https://ele.hilir.app/` with tabs `#model`, `#grid` and `#equipment`.
- Engine stack: pandapower/IEC 60909/arcflash-calc (`hilir-ele-engine-pp`), OpenDSS
  (`hilir-ele-engine-dss`), ANDES (`hilir-ele-engine-andes`); IEEE 519-2014 voltage
  limits, ANDES GENCLS/GENROU transient stability, Lee screening for DC/AC >15 kV.
- README scope/table updated: **24 skills** (three HILIR Electrical + nine HILIR Process
  + other apps); `hilir-thunderbolt` removed. Mirrors in each `hilir-ele-*` app repo
  are byte-identical.

## Update 2026-12-28 (second): hilir-ifc 0.1.0 — 11 tools

- New skill for `ifc.hilir.app` (scope `ifc:run`), checked against the repo registry and test suite
  and the live `/mcp` after release: **11** tools — `get_capabilities`, `get_tool_schema`,
  `model_upload`, `model_list`, `model_summarise`, `model_elements`, `model_export`, `model_delete`,
  `ids_check`, `clash_check`, `ifc_create`.
- Engines pinned: ifcopenshell 0.9.0.post1, ifctester 0.9.0, numpy 2.5.5; clash detection is the
  service's exact mesh-overlap test (IfcClash 0.9.0 trialled and rejected for missing flush coplanar
  overlaps). Duplex known answers in the skill: IDS 57/57 pass and 56 fail; clash 72 raw at 1 mm
  (59 with `IfcWall` × `IfcFlowTerminal`; 75 at 0.1 mm); geometry 215 shapes, 26,348 triangles, 3
  missing geometry. The electrical Duplex model declares FOOT; geometry arrives in metres.
- `README.md` table and `skills/hilir-ifc/SKILL.md` added; app-repo mirror is byte-identical.

## Update 2026-12-28: hilir-memori 28 tools (R12–R19)

- Checked against the repo tool registry and live suite: **28** tools on `/mcp`,
  **23** on `/mcp/general`, **12** on `/mcp/readonly` (was 25 / 20 / 12).
- Added `project_purge`, `record_schema_delete` and `table_drop`. The skill now covers
  visible TTL expiry on facts, notes, blocks and graph nodes/edges, direct edge
  deletion and edge-ID reporting, drawing-scoped `graph_audit` with
  `unverified_drafts`, unknown-argument rejection, and the updated retention rules.
- `README.md` table and `skills/hilir-memori/SKILL.md` updated; app-repo mirror is
  byte-identical.
- Audited all 28 tool descriptions (each ≤1024 chars) and the served `initialize`
  instructions against the implementation. They now cover TTL expiry listings, graph
  edge IDs and cleanup, `project_purge` specific-key confirmation, owner-global
  schema/table deletion, `record_schema_list` default `'*'` scope, and malformed graph
  payload 422 shapes; app-repo tests assert these phrases reach clients.

## Update 2026-12-23 (second): hilir-struktur 0.8.1

- Checked against the server's registry (0.8.1, 69 tools): every tool is named and no name is stale.
- Added release 7: `pushover_analysis`, `bar_schedule`, `sewer_design`, `pump_station_design`,
  `storm_drain_check`, `osd_design`, `culvert_check`, `earthworks_volume`; the `ms-na` code pack;
  preloaded bolts in `connection_check`, now released; and the drainage and pushover limits.
- 0.8.1 replaces 0.8.0, which was never installed: sewer flows of MSIG Volume I (2025) and the
  `town` input of `osd_design`.

## Update 2026-12-23: hilir-struktur

- Checked against the live server (0.7.1, 61 tools): every tool is named and no name is stale.
- Added what release 6 taught: long checks run as jobs and are collected with
  `analysis_status`, panel limits of `floater_motions`, the fatigue basis (DNVGL-RP-C203 2016
  Appendix B, ABS T curves, results before 0.7.1 to be rerun), and the offshore limits.
- Preloaded bolts in `connection_check` are being built in `hilir-struktur` and are not live. They
  stay out of this skill until they are.

## Update 2026-12-20: names and two new apps

- **Every skill is now named `hilir-<app>`.** Renamed: `techlib-mcp` → `hilir-techlib`,
  `tlea-mcp` → `hilir-tlea`, `resources-mcp` → `hilir-5mresources`, `mygis-mcp` →
  `hilir-mygis`, `dwsim-mcp` → `hilir-proc-flowsheet`, `atur` → `hilir-atur`, `conteng` →
  `hilir-conteng`. The sections below keep the names used on 2026-12-10.
- **Added** `hilir-proc-cfd` (15 tools, server 0.2.0) and `hilir-struktur` (61 tools, server
  0.7.1). Both repos had no skill. Scope is now 15 apps.
- **Counts changed since 2026-12-10:** conteng 40 → 45, mygis 32 → 38, neqsim 71 → 59
  active. All 15 skills name every tool their connected server offers.
- **CAD had drifted the wrong way:** the skill was edited in `hilir-cad` from 2026-12-16 and
  not here. The app copy was taken as canonical. The mygis app copy was behind this repo.
- **5M Resources brought up to date:** search by meaning in `search_catalog`, BSEE offshore
  hire rates, relevance in `select_norm`, raw-fact counts (3,155 → 15,549), and the failure
  table (the old Worker memory error is gone; `502 origin_unavailable` is the live one).
- **Do not confuse names:** `hilir-resources` is still the Docker image of 5M Resources in
  `5m-resources` and `leaseweb-vps`. Only the skill is called `hilir-5mresources`.

## How this was checked

- **Live tool inventories** for the ten mounted servers (atur, cad, conteng, dwsim,
  memori, mygis, ruang, techlib, thunderbolt, tlea) via this session's MCP catalog:
  atur 27, cad 41, conteng 40, dwsim 70, memori 25, mygis 32, ruang 12, techlib 32,
  thunderbolt 32, tlea 9.
- **Code registries** for the three not mounted here: 5M Resources
  `server/src/contracts.ts` (51 contracts: 37 read + 9 compute + 3 actuals +
  2 contributions); Instrument `app/tools/` registry (12: 11 calculators +
  `instrument_info`); NeqSim (Worker proxy to Equinor `neqsim-mcp-server` 3.30.0 —
  71 native tools, enumerated live at call time via `getCapabilities`/`getSchema`).
- **Skill text vs live names**: every live tool name must appear verbatim in its
  `SKILL.md` (plain-text grep). Frontmatter: `name` == folder, exactly
  `name`+`description`, description ≤ 1024 chars.
- **Mirror sync**: canonical here vs each app repo's `skills/<name>/SKILL.md` (and
  `.claude`/`.github` copies where they exist) — byte-identical (sha256) required.
- No credentials were printed or stored.

## Result table (2026-12-10)

| Skill | Server | Live tools | Skill before audit | Verdict after audit |
|---|---|---|---|---|
| `atur` | `atur.hilir.app/mcp` | 27 | 27, all named; description 1225 chars | ✅ trimmed description to 564 chars; all named |
| `conteng` | `conteng.hilir.app/mcp` | 40 | claimed 25; "DOCX/XLSX/PPTX unsupported" | ❌→✅ rewritten: 40, producers (create/edit PDF, image, DOCX, XLSX, PPTX) and all families named |
| `dwsim-mcp` | `dwsim.hilir.app/mcp` | 70 | 70, strongest skill; several names only implied by family shorthand | ✅ added exact 70-name index; body unchanged |
| `hilir-cad` | `cad.hilir.app/mcp` | 41 | no count; "overlaps not detected" limit | ✅ 41 stated, exact index added, overlap-rejection limit corrected |
| `hilir-thunderbolt` | `thunderbolt.hilir.app/mcp` | 32 | 32; `coordination_curves` unnamed | ✅ exact index added |
| `mygis-mcp` | `mygis.hilir.app/mcp` | 32 | 32, all named; description 1343 chars | ✅ trimmed description to 602 chars |
| `resources-mcp` | `resources.hilir.app/mcp` | 51 | claimed 39 (26+8+5); app copies at 32-ish older text | ❌→✅ rewritten to 51 (37 read + 9 compute + 5 store-bound); new series/crosswalk/source tools named; worker-1102 row merged from the app copy |
| `techlib-mcp` | `techlib-api.hilir.app/mcp` | 32 | 32 | ✅ exact index added |
| `tlea-mcp` | `tlea-api.hilir.app/mcp` | 9 | 9 | ✅ exact index added |
| `hilir-instrument` | `instrument.hilir.app/mcp` | 12 | **no skill existed** | ✅ new skill from repo registry + README tool table; refreshed 2026-12-11: 12 tools still exact, added the result envelope, the `initialize` guide, tool annotations and the `cases[]`/`subsystems[]` inheritance rule |
| `hilir-memori` | `memori.hilir.app/mcp` | 25 | **no skill existed** | ✅ new skill (profiles /mcp 25, /mcp/general 20, /mcp/readonly 12) |
| `hilir-ruang` | `ruang.hilir.app/mcp` | 12 | **no skill existed** | ✅ new skill (space-code flow, 72 h retention) |
| `hilir-proc-thermo` | `neqsim.hilir.app/mcp` | 71 (native) | **no skill existed** | ✅ new skill: discovery-first (`getCapabilities`/`getSchema`/`getExample`/`searchComponents`), key native names exact, remainder enumerated live |

**Totals:** 454 tools across the 13 in-scope servers
(27+40+70+41+32+32+51+32+9+12+25+12+71). The ten live-mounted servers sum to 320;
the other three (51 + 12 + 71 = 134) are code/native-verified. The per-skill rows
above are the record.
Excluded by design (no skill, no audit row): `hilir-landing`, `hilir-access`,
`woodmac-mcp` (Market Intel).

## Findings (2026-12-10)

1. **Conteng had grown 25 → 40 and its skill actively misled**: it told agents
   DOCX/XLSX/PPTX were unsupported while `conteng_create_docx/xlsx/pptx`,
   `conteng_create_pdf/image`, `conteng_edit_pdf/image`, `conteng_ocr`,
   `conteng_vector_code`, `conteng_extract_tables/images`, `conteng_merge_files`,
   `conteng_diff`, `conteng_transfer_url`, `conteng_put_file_chunk` and
   `conteng_remove_annotation` are all live. Rewritten.
2. **Resources had grown 39 → 51** (37 read + 9 compute + 5 store-bound in
   `contracts.ts`, group/scope per tool). The app-repo copies in `5m-resources`
   (`.claude`/`.github`) were older still (32-always-present text) yet carried one
   row the canonical lacked (Worker error 1102). Rewritten and merged; all three
   surfaces now byte-identical.
3. **Four apps had no skill anywhere**: Instrument, Memori, Ruang, NeqSim. New
   skills written from each repo's registry/README (Instrument, NeqSim) and the
   live catalog (Memori 25, Ruang 12).
4. **Description-length spec**: atur (1225) and mygis-mcp (1343) exceeded the
   Agent Skills 1024-char `description` limit — trimmed (564 / 602) keeping the
   trigger phrases. All 13 now pass `name`==folder + ≤1024.
5. **CAD overlap behaviour changed**: the old skill said overlaps are "not
   detected"; the live server rejects overlapping equipment/valve/instrument
   outlines at write time (boundary kinds exempt). Limit corrected.
6. **Mirrors were the recurring failure mode** (see 2026-11-26 findings): only
   techlib, atur, resources and dwsim had any app-local copy, and resources' had
   drifted. Every in-scope app repo now carries `skills/<name>/SKILL.md`
   (byte-identical) plus a `skills/README.md` pointing back here; dwsim/resources/
   techlib `.claude`/`.github` copies re-synced too.
7. **hilir-memori had no git repository locally.** Resolved 2026-12-10 (same day):
   `tenunan-dev/hilir-memori` was created PRIVATE on GitHub, the local folder was
   initialised (`main`, 43 files, root commit `3ca1fc3`), `.dockerignore` added
   (the repo's own open hygiene item) and agent-workspace dirs gitignored, tests
   24 passed / 6 skipped, pushed and verified PRIVATE with default branch `main`.
   Its `skills/hilir-memori/SKILL.md` mirror went up in that first commit.
8. **NeqSim cannot be name-audited like the others**: it is a transparent proxy to
   Equinor's server. The skill therefore hardcodes only the discovery/validation
   and key study names taken from the Worker's own `llms.txt` in
   `hilir-proc-thermo/src/index.ts`, and instructs agents to enumerate the rest live.
9. **Cross-client use**: every skill now ends with the same "Using this skill in
   any client" section (native Agent Skills hosts, Copilot Studio custom
   connector + Instructions, ChatGPT/Gemini/Mistral/DeepSeek/Z.ai via connector
   settings or pasted instructions, credentials only in client config). The
   previous README's install table covered only Claude/Copilot/ZCode.

## Standing rules confirmed

- `tools/list` (or the server's discovery tool) beats any number in a skill.
- Long tool names may arrive aliased in some clients (2026-11-26 finding 11
  stands: resolve by description where a client truncates); canonical names here
  stay exact for clients that show them verbatim.
- Counts drift; re-audit on the triggers in the README contributor rules.
