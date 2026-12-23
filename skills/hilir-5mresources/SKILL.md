---
name: hilir-5mresources
description: Use the 5M Resources MCP server (resources.hilir.app) to resource-load an EPC schedule with traceable numbers. 52 tools over man-hour norms, cost rates, escalation indices, raw facts, labour/material/equipment prices and benchmarks, searchable by words and by meaning in English or Malay. It answers "man-hours, crew, plant, duration, cost" with sourced figures plus a seal, builds P6/MSP schedule XML from norms, escalates rates with a named index, writes a Basis of Estimate, compares two versions of a BOQ, and records actuals for calibration. Covers Access auth and scopes, exact-match filters, citation rules, the restricted-licence publication gate, the product rules (never invent/convert/escalate silently), and routing to atur/mygis/techlib. Use for 5M Resources, resources.hilir.app, or to find norms, cost rates, escalation factors, raw tender facts, consumption quantities, compare a revised bill of quantities with its baseline, or build estimates/schedules/BoE for construction and process-industry projects.
---

# 5M Resources MCP (resource norms)

5M Resources is a **deterministic** norm catalog — Man, Machine, Material, Minutes, Money
records for oil & gas, petrochemical, energy and new-energy projects — exposed as remote MCP
at `POST https://resources.hilir.app/mcp`, REST `/api/v1/*`, and a web UI. The MCP server
teaches the agent: its `initialize` response carries an `instructions` string built from the
catalog actually loaded, so an agent that reads only that still works correctly.

**The cardinal rule: never invent a number.** If the catalog has no value for a question, the
answer is "the catalog holds no record for this" (some empty tools return an explicit
acquisition plan) — never an approximation, interpolation or converted rate. Unverifiable
values belong in the repo's `data/sources/GAPS.md`, not in an estimate.

## What this server gives you — and how you benefit

- **A defensible answer to "how many man-hours, what crew, what plant, how long?"** — `estimate_resources`
  returns low/base/high MH, crew by trade, equipment, duration and a seal; `verify_seal` re-proves it later.
- **A resource-loaded WBS and a schedule file** — `list_wbs_templates` / `suggest_wbs` → `get_logic_template`
  → `build_schedule_block` → `export_schedule` (`p6_xml` / `msp_xml`, with a stated working calendar).
- **Honest cost figures** — `get_cost_norms` keeps place, currency and price year; `list_escalation_indices`
  → `escalate_cost` moves a figure with a NAMED index, never by default; `get_cost_baseline` restates rates;
  `get_benchmarks` gives top-down sanity checks.
- **A reviewable Basis of Estimate** — `export_basis_of_estimate` puts quantities, norms, factors,
  assumptions, seals and the restricted-publication flag into one Markdown document.
- **A closed learning loop** — `log_actuals` records real outcomes; `get_calibration` / `list_actuals`
  show actual-vs-norm ratios so a norm can be flagged, not silently rewritten.
- **Traceability for every number** — provenance, status and confidence on every norm, plus about **15,500 raw
  source facts** (`class:'facts'`) for historical inference and comparison: 12,394 from the J.S. Page pipeline
  and offshore estimating book (`FACT-PAGE-*`, restricted), 3,128 verbatim RATOL tender observations and 27
  sourced consumption quantities (counts of 2026-12-20).
- **Search that understands the question** — `search_catalog` matches words and meaning, so a paraphrase or a
  Malay query finds English records.

You benefit because figures are sourced, sealed and replayable: an estimate or report can be audited
instead of guessed. Exact-key vocabularies stop an empty page being mistaken for missing data, and
when the catalog does not hold a value it says so and records the gap.

## Not this server's job — route it, do not improvise

- **CPM, float, Monte Carlo P50/P80, earned value, delay/EOT, look-ahead, state holidays and approval lead
  times → atur** (`atur.hilir.app`). The calendars here are only the hours/day and working-week basis used
  on export; atur owns the planning calendar.
- **Site facts** (zoning, flood, slope, access, haul distance) → **mygis**; **contract clauses**
  (PAM/FIDIC/JKR 203A) → **Hilir Kontrak**; **engineering standards, vendors, equipment** → **techlib**;
  **market outlook** → **Market Intel**.
- Auth/scopes never change here — `catalog:read`, `estimate:run`, `actuals:write`, `norms:contribute`
  and admin-only `norms:review` are owned by hilir Access.

## Connection

| | |
|---|---|
| Production MCP | `POST https://resources.hilir.app/mcp` — Streamable HTTP, **stateless** (no `mcp-session-id`; a one-shot `tools/call` works with no session) |
| Discovery | `GET https://resources.hilir.app/.well-known/oauth-protected-resource` (RFC 9728) |
| Local MCP | stdio via `npm run mcp` in the repo (same tools; actuals bound to a local JSONL store) |
| Auth header | `Authorization: Bearer <credential>` **or** `x-api-key: <key>` — a hilir Access JWT (`aud = https://resources.hilir.app`) **or** a person's estate key, introspected at Access (RFC 7662) |
| REST fallback | `https://resources.hilir.app/api/v1/*` — same credential, no session |

One credential family for both MCP and REST — never a separate key type. **There are no
`sk-` keys** (they were deliberately deleted; never reintroduce or invent one).

Scopes are the boundary, and they are enforced **inside each tool** (the `/mcp` route is one
endpoint):

| Scope | Grants |
|---|---|
| `catalog:read` | every read tool, `verify_seal`, `list_actuals` |
| `estimate:run` | all 9 compute/export/import tools |
| `actuals:write` | `log_actuals` only |
| `norms:contribute` | `contribute_norm` / `list_contributions` only — grants no read, no approval |

The web client deliberately holds only `catalog:read` — a person can calculate but never
save. Writes belong to machine clients. **Never widen a scope to make something work.**

## Session flow (raw client recipe)

Stateless — no session id, no `notifications/initialized` required. Call `initialize` once to
read the `instructions` string, then one-shot every `tools/call`.

```bash
BASE="https://resources.hilir.app/mcp"
TOKEN="…"   # Access JWT or estate key
H=(-H "Authorization: Bearer $TOKEN" -H "content-type: application/json")

# optional: read the built-in instructions (version + counts + the loop + the rules)
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"agent","version":"1.0"}}}' "$BASE"

# one-shot tool call — works with no session
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_catalog_info","arguments":{}}}' "$BASE"
```

## The 52 tools

**47 always present** — 38 read (`catalog:read`) + 9 compute (`estimate:run`) — plus 5
store-bound tools (`log_actuals`, `get_calibration`, `list_actuals`, `contribute_norm`,
`list_contributions`) that appear in `tools/list` **only where their store exists** (the
deployed service's store, JSONL for stdio). No store ⇒ the tool is absent, not silently broken.

### Read (`catalog:read`)

| Tool | Purpose |
|---|---|
| `get_catalog_info` | **Start here.** Version, current year, counts per class/array (**incl. every raw fact**), each class with the **tools that serve it**, the tool map, the rules. No records, small response |
| `list_classes` | The 13 declared classes (Man … Money, Escalation) with record counts and the **`tools` that serve each** — a 0-record class still names its live tool. Consumption facts count under Material |
| `list_vocabularies` | **Call before you filter.** Every exact filter value accepted, with counts (`{"class":"money"}`, `{"q":"pipe"}` narrow it); `{"class":"facts"}` gives facts.sources/items/kawasans/years/dates/projects/units/statuses |
| `search_catalog` | One search across every array, incl. raw source facts (`class:'facts'`), **by words and by meaning** (see "Search by meaning" below). Needs `q` and/or `class`; filters `class`, `source`, `year`, `place`, `status`; `limit` up to 100 |
| `get_record` | Full record by id from **any** array, incl. `FACT-PAGE-*` / `FACT-MYJRATOL-*` / `FACT-CONS-*`; a miss returns `suggestions`, never an inferred record |
| `search_activities` | Norms by keyword/discipline/phase/sector/source/status; pageable (`next_offset: null` = last page) |
| `get_norm` | Full norm record: crew, output, applicable factors, provenance |
| `get_cost_norms` | Money unit rates; filter by region/country/**year**/currency/status; paged, max 50 |
| `list_escalation_indices` | Index list by currency/location; paged; omits `applies_to` — `get_record` on the index for that |
| `escalate_cost` | Move a Money figure between years through a **named** index (`index_id` required, never auto-picked); returns `index_status` + a seal |
| `get_cost_baseline` | Stored rates re-expressed at one target year by walking indices — derived and labelled; no index ⇒ unchanged with a note. Same rows and order as `get_cost_norms` for the same `q` and filters; paged with `offset`/`limit` |
| `get_index_series` | Published index series with every printed value by month and the base the publisher prints |
| `compare_index_periods` | Ratio of two printed values of one named series on one printed base, optionally applied to a value |
| `get_price_series` | Published monthly material prices by state (CIDB N3C), one series per item and state |
| `compare_price_periods` | Ratio of two printed monthly prices of one named price series, optionally applied to a value |
| `get_work_crosswalk` | Work-item codes across JKR/JPS/TNB/JUBM ↔ NECA/Electrical Estimator/NAVFAC/USACE-style vocabularies |
| `get_location_factors` | Location factors vs Kuala Lumpur, one per source basis (N3C wages/materials/plant) |
| `list_procurement_methods` | Procurement methods (traditional, design-build, EPC, EPCM…) and the ICMS cost-group mapping |
| `get_labour_rates` | Published gross **monthly** wages by occupation, in the source currency — no hours basis stored; hourly is the caller's explicit conversion |
| `get_material_prices` | Prices per material unit (cement per bag, steel per tonne); **no quantity, no work item** — combine with consumption from your drawings |
| `get_equipment_rates` | Published machinery/plant hire rates (CIDB N3C by state, JPS BUKOP by region, and BSEE offshore barges, tugs, dive spreads and ROV in **2014 USD**), read from the sources — never invented, converted or escalated; `list_equipment` gives the machine vocabulary |
| `get_margins` | Margins class, **zero class records**, but returns `related_benchmarks` — the 7 published `BM-MARG-*` figures (contingency, supervision, maintenance, learning curve) with page citations. Use them via `get_benchmarks`; never invent a percentage |
| `get_consumption_coefficients` | **27 sourced consumption facts** (`FACT-CONS-*`: kg/m³ cement/sand/aggregate, L/m² bitumen, kg/m² BRC, spacing→count/m); filter by `material`, paged; derived-from-spec values are low confidence. Honest `no_source` when a filter matches nothing |
| `list_factors` | Productivity/place factor library; place tables carry state/district; `applicable_norms` warns when nobody accepts the factor (fails closed) |
| `list_sources` / `get_benchmarks` / `recommend_sources` / `compare_sources` | Source registry; top-down benchmarks; precedence chain for a project profile; triangulation view for one norm |
| `get_source_profile` / `get_source_matrix` | One source measured in full (arrays, counts, years, places, licence mix); the source × array × year × place coverage table |
| `find_source_for` | Rank sources by measured records for a class/discipline/place/year/unit |
| `select_norm` | Deterministically choose the best norm: relevance to `q` ranks first, then the policy (`latest` / `closest_place` / `highest_confidence` / `source_pinned`). Read `relevance` and the caveats: `words` or `synonym` means the norm may only mention your activity |
| `list_trades` / `list_equipment` / `list_wbs_templates` | Crew trade, machine and WBS vocabularies with example norm ids |
| `map_boq_to_wbs` | Line-level BOQ → WBS by exact/key synonym rules + unit agreement **after synonym normalisation** (`t`/`tonne`/`MT`, `m3`/`m³`/`cum`, `no`/`nos`/`each`, `lm`/`m`, `kgs`/`kg`); each mapped line reports `unit` and `unit_normalised`, every unmatched line a reason; `mapped + unmatched === lines.length` |
| `compare_boq` | Two versions of a bill → added, removed, changed and unchanged lines, with quantity, rate and amount changes that add up exactly to the difference. Uses only the rates given. Show the `uncertain` matches to a person; never decide them yourself. Each revised line keeps its item code, ready for atur `boq_reconcile` |
| `verify_seal` | Recompute an estimate from its inputs and compare the seal — prove before you hand over |

### Compute (`estimate:run`)

| Tool | Purpose |
|---|---|
| `estimate_resources` | The core call: norm × quantity × factors → MH ranges, crew, equipment, duration, seal, basis, warnings. Errors come back as JSON, not exceptions |
| `suggest_wbs` / `get_logic_template` | WBS template (paged norms per discipline); FS logic chains with lag days |
| `build_schedule_block` | Estimate activities, apply FS links, aggregate crew/equipment — use `peak_qty` (not flat `total_qty`) for site staffing |
| `export_schedule` | `msp_xml` / `p6_xml`; durations are absolute hours per each norm's own `hours_per_day` (or shift basis). In `msp_xml`, Duration/Work is a valid `xsd:duration` in whole hours+minutes (`PT11H42M0S`) and `LinkLag` is **tenths of a minute** with LagFormat=days (a 2-day lag = `12000`); every task carries `ActualDuration`/`RemainingDuration`. A supplied `calendar` becomes a real MSPDI `<Calendars>` entry (working weekdays + times) and drives task `Start`/`Finish` dates. Calendar presets: `petrochemical_2_shift`, `malaysia_civil_construction`, or a custom rota |
| `export_basis_of_estimate` | Markdown BoE — the reviewable, signable artifact; carries a `HUMAN REVIEW REQUIRED` marker when a restricted source is inside |
| `estimate_project_cost` | Total capital project cost by ICMS group and procurement method from the caller's amounts |
| `import_schedule` | Read a P6 XER / P6 XML / MSP XML file **back** and compare durations vs norms. The file's own calendar sets the hours→days basis unless you pass `hours_per_day` (XER `day_hr_cnt`, P6 `Calendar.HoursPerDay`, MSP `MinutesPerDay`), and the source is echoed. Quantities are never inferred — unmapped activities are returned in `unmatched` with a reason, never matched by name similarity |
| `parse_schedule` | Parse a P6 XML/XER or MSP XML file into an **`atur.schedule/1`** network (links, summaries, only printed constraints/cost/actuals); reads the file's stated hours/day and working week (`weekend`), MSP `LinkLag` as tenths-of-a-minute; no holidays or ranges invented — atur owns CPM, risk, EVM and the planning calendar |

### Store-bound (appear only where the store exists)

| Tool | Scope | Purpose |
|---|---|---|
| `log_actuals` | `actuals:write` | Log an actual; `unit`/`norm_version` derived from the norm, never taken from the caller |
| `list_actuals` | `catalog:read` | Raw logged actuals (audit a calibration ratio or confirm a write landed) |
| `get_calibration` | `catalog:read` | Per-norm actual-vs-norm ratios — informational, never an automatic edit |
| `contribute_norm` | `norms:contribute` | Submit a proposed norm — **upload and save only**, status always `submitted`; nothing enters the catalog; `reference` (page/section/URL) is mandatory — no evidence, no save |
| `list_contributions` | `norms:contribute` | Readback of the raw queue; same scope as the write, no approval path |

## The agent loop

```
get_catalog_info          → what exists, where, and the current version/counts
list_vocabularies         → the exact filter values, before you filter
search_catalog            → find the record by words or meaning, any array
search_activities / get_cost_norms   → find it in one array
get_record / get_norm     → the full record
recommend_sources         → precedence chain for the project profile
estimate_resources        → compute
verify_seal               → prove it before you hand it over
build_schedule_block → export_schedule(format) → export_basis_of_estimate
import_schedule           → read a real P6/MSP file back and compare
(after execution) log_actuals → list_actuals / get_calibration
(new evidence) contribute_norm → admin review, outside the API
```

An unknown id is never guessed: `get_record` returns `suggestions`.

## Search by meaning (`search_catalog`)

`q` is matched two ways at once. Records that contain **every** query word come first; then word and
synonym matches are combined with the 50 records closest in meaning. Describe the work in plain words, in
English or Malay: `joining steel pipe ends by welding` finds pipe butt-weld norms.

| Field | How to read it |
|---|---|
| `search_mode` | `hybrid` = words and meaning. `keyword_only` = words only; `search_note` says why |
| `matched_by` | On each result: `keyword`, `vector` (meaning) or `both` |
| `similarity` | On results found by meaning: 0.80 is the lowest accepted |
| `total_matches`, `keyword_matches`, `vector_matches` | Counts behind the page. `order` explains the ranking used |

- **On `keyword_only`, try the same call once more.** Meaning search gives up after 3 seconds, so the first
  query after a quiet spell can fall back to words; the repeat usually comes back `hybrid`. If it does not,
  use the results and say the search was by words only.
- **Similarity is not evidence.** A `vector` hit is a candidate. Open it with `get_record` and check the
  activity, unit, place and source before using its number.
- **`total_matches` is not the number of relevant records.** Synonyms widen it to thousands. Read the top of
  the page, then narrow with `class`, `source`, `place` or `year`.
- **Filters stay exact**, and apply to both kinds of match. Only `q` understands meaning.
- **Only `search_catalog` searches by meaning.** `search_activities`, `get_cost_norms` and the other tools
  match words and synonyms. Find the id here first, then use them.

## Filter honesty — the most common failure mode

Filters match **exact** ids/keys. A guessed spelling (`piping` for `piping_mechanical`,
`Malaysia` for `malaysia`) returns an **empty page that looks like missing data**. Always call
`list_vocabularies` first; when an empty result surprises you, re-check the vocabulary rather
than concluding the catalog lacks the topic. A list is absent when it has no values — absent
≠ empty array.

Paging: `offset`/`limit` (max 50 on `get_cost_norms`, `list_escalation_indices`); `next_offset`
is `null` on the last page — that is how a pager knows to stop. Counts are complete even when
the returned page is capped.

## The rules that are the product

- **Never invent a number.** Empty results are honest answers, not invitations to approximate.
- **Never convert currency.** `escalate_cost` refuses cross-currency; labour rates carry no
  hours basis — an hourly rate is your explicit, declared conversion.
- **Never escalate without a named index** from `list_escalation_indices`. Refusals are
  explicit (cross-currency, year outside the index window, wrong source year).
- **Draft indices are usable by default** — every escalation result carries `index_status`;
  pass `exclude_draft: true` only when the caller wants reviewed factors.
- **Always carry `seal` + `catalog_version` into anything you produce.** An estimate without
  them cannot be audited or replayed. If a record's `status` is `draft`, say so.
- **`license: restricted` records are internal use only**, and every one carries
  `provenance.publication_review: human_required`: a named human reviews before any **external**
  publication (BOE, report, export, web). Internal MCP/REST reads are unaffected. Restricted
  does not mean "never stored" — it means internal-use plus the external-publication gate.
  The exported schedule XML does not carry the flag — the human gate applies before release.
- Write only inside the scopes that grant them; a tool call needing a missing scope returns
  `isError: true` naming the scope.

## Failure signatures

| Symptom | Cause |
|---|---|
| `401` | no valid principal — expired/revoked key, or none sent |
| `403 {"error":"forbidden","required":"<scope>"}` | valid credential lacking that scope — expected behaviour, not a bug |
| `isError: true` naming a scope | same, from inside a tool (route cannot gate per tool) |
| Empty search/filter page | usually a guessed vocabulary key — check `list_vocabularies` |
| `503` on actuals write | no actuals store configured — fail closed, nothing was recorded |
| `search_mode: keyword_only` | meaning search timed out or is still loading — the answer is valid but by words only; retry once |
| `502 origin_unavailable` | the data server is restarting or down. Wait about 15 seconds and retry once; if it repeats, report it — do not invent the answer |

## When the MCP layer is unavailable

REST answers the same questions with the same credential, no session:

```bash
curl -fsS -H "Authorization: Bearer $TOKEN" https://resources.hilir.app/api/v1/version
curl -fsS -H "Authorization: Bearer $TOKEN" "https://resources.hilir.app/api/v1/norms?q=weld&limit=20"
curl -fsS -H "Authorization: Bearer $TOKEN" -X POST -d '{"norm_id":"CON-STR-STEEL-ERE","quantity":850}' \
  https://resources.hilir.app/api/v1/estimate
```

Endpoints mirror the tools: `/norms` (+`/{id}`), `/cost-norms`, `/escalation-indices`,
`POST /escalate`, `/cost-baseline`, `/material-prices`, `/labour-rates`, `/factors`,
`/sources`, `/benchmarks`, `/wbs`, `POST /estimate`, `POST /verify` (409 = seal mismatch),
`POST /export/schedule`, `GET`/`POST /contributions`, `GET`/`POST /actuals`, `/whoami`.
For offline work, `GET /download/catalog.sqlite` (and the `catalog*.json` files) serve the whole
catalog under `catalog:read` — the MCP server itself does not read that file.

**Credential hygiene.** The `Bearer`/`x-api-key` header above goes only to
`resources.hilir.app` (or the local stdio server) — that is the credential's one legitimate
destination. Never read, display, echo or paste the key itself into a response, a log, an
exported BoE or schedule XML, an issue or commit, or any other host; the exports this API
produces carry `seal` + `catalog_version`, never a credential. Use the key the user or
environment has configured — never a guessed or invented one. If a key leaks, report it and
let the owner mint a replacement in hilir Access; do not rotate credentials yourself.

## Numbers you must not quote from memory

Counts, versions and statuses change with every ingest. The figures in this skill's
description were true at writing (52 tools) — always read the
current truth from `get_catalog_info` / `get_catalog_info.status_mix`, never from memory,
and never assume an array is approved.

## How the figures are worked out

<https://www.hilir.app/methods/resources> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- Except for the Sarawak localities, the site factors are compiled judgement with no published table behind them.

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
  shapes by hand — the workflows below still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
