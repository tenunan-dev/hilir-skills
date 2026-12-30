---
name: hilir-techlib
description: Search and read the HILIR Technology Library through its MCP server (techlib-api.hilir.app) — 32 tools over a curated catalogue of public sources on oil, gas, petrochemical and energy technology: technology cards, cost and performance figures with basis, vendors and equipment, product catalogues with printed specs, process drawings, engineering materials, plants/projects, source documents, standards and a glossary. Use it when the user asks what technology options exist for X and how mature they are, what X costs or how efficient it is, who supplies X, what a model line prints for X, whether a PFD/P&ID exists for X, what material properties suit X, what an equipment class can do, which plants use X, what a standard or acronym means, or for citable sources on an energy topic. Do NOT use it for drawing generation (JELAS CAD / hilir-cad), process simulation (DWSIM / dwsim-mcp), electrical studies (HILIR Electrical / ele.hilir.app), Malaysian site facts (mygis-mcp) or man-hour and cost norms (resources-mcp).
---

# HILIR Technology Library — over MCP

`techlib-api.hilir.app` serves the Technology Library over MCP: 32 tools at `/mcp` (Streamable
HTTP, stateless; `tools/list` is the live count), a 2-tool Copilot Studio gateway profile at
`/mcp/copilot` (`techlib_tools` + `techlib_call`, reaching all 32 tools with complete results),
and the same functions as a REST API under `/api`. The library is a curated catalogue of public sources on oil, gas,
petrochemical and energy technologies, built for AI agents to find, cite and read —
catalog sources, collected corpus documents, technology cards, vendors, equipment
classes, vendor product catalogues (every parameter printed on the OEM page),
citable process drawings, engineering materials and named plants/projects. Layer counts
change with every publish; `library_stats()` is the live number for every layer —
sources, documents, technologies, vendors, equipment, projects, products, drawings,
materials — never one quoted from memory.

## Connect

| Door | How |
|---|---|
| Hosted MCP | `POST https://techlib-api.hilir.app/mcp` (Streamable HTTP, stateless). Auth: a hilir Access access token (`Authorization: Bearer …`, `aud` = a registered origin) or a person's estate key (`Authorization: Bearer` / `x-api-key`). All collected document text is served; `licence` and `reuse_level` are recorded labels. |
| Hosted MCP — Copilot Studio profile | `POST https://techlib-api.hilir.app/mcp/copilot` (same auth). Minimal **2 tools** for Copilot Studio: `techlib_tools` (catalogue of all 32 tools, descriptions, parameter summaries; `tool:<name>` for the full input schema; `compact:true` for names/titles) and `techlib_call({tool, arguments_json})` (runs any of the 32 tools, validates its schema, returns its complete result as one JSON content block). Nothing is omitted. |
| Local stdio | any MCP client: `claude mcp add -s user hilir-tech-library -- "<repo>/.venv/bin/python" "<repo>/agent/server.py"`. The server builds `build/library.db` on first start and warms the local `fastembed` query model; rebuild the index after pulling (`python agent/library.py build`). |
| REST | same functions under `/api/*`; OpenAPI at `GET /api/openapi.json` |

Repo (public): `github.com/tenunan-dev/hilir-tech-library`. Authoritative deep reference:
`docs/MCP.md` there — full tool reference, REST mirror table, three worked answers,
troubleshooting. Also: `docs/USER_GUIDE.md` (client setup), `docs/AUTH.md` (auth),
`docs/POSTGRES.md` (the Postgres layer behind `sql_query`).

## Route the question

| The question | Start with | Then |
|---|---|---|
| Options and maturity for X | `compare_technologies(sector=…, application=…)` | `get_technology` on 2–4 ids |
| Two or three named cards, side by side | `compare_technologies(technology_ids=[…])` | `get_technology` on the one that matters |
| What X costs / how efficient X is | `find_figures(query=…, sector=…)` | `get_technology` for the whole card |
| Who supplies X / what does vendor Y make | `list_vendors(sector=…, query=…)` | `get_vendor` |
| Limits of an equipment class | `list_equipment(equipment_type=…)` | `get_equipment` |
| What model lines supply X, and what their datasheets print | `list_products(product_type=…, manufacturer=…, query=…)` | `get_product` for every parameter, its printed basis and `source_url` |
| Is there a PFD / P&ID / schematic for X | `list_drawings(diagram_type=…, sector=…, query=…)` | `get_drawing` for what it shows and its recorded reuse terms |
| What material suits X, and what properties are printed | `list_materials(material_category=…, query=…)` | `get_material` for the value, its basis and source |
| Which sources do we hold on X (inventory, not text) | `list_by_tag(code=…, region=…)` | `search(q, kind=…)` for the passages |
| Which plants use X / what is built in Z | `list_projects(sector=…, country=…, query=…)` | `get_project` |
| What does this acronym mean | `get_glossary_term("CCGT")` | `list_glossary(q)` to browse |
| Which code/standard applies | `list_standards(org="API")` | `get_standard("API 610")` |
| Sources or text about X | `search(q, kind=…)` | `list_documents(source_id=…)`, then `get_source` / `get_document` |
| What the library does not know | `list_gaps(sector=…, field=…)` | `list_technology_register`, then `get_register_entry("CCS/slug")` for one row |
| How are these connected | `graph_neighbors(node=…)` | `sql_query` for custom joins (read `db_catalog()` first) |
| Counts, freshness, provenance | `library_stats()` | `sql_query` against the Postgres layer |

**Before any filter, call `taxonomy()`.** Sector codes are UPS, MID, GAS, REF, PCH, PWR,
H2, CCS, IDC, WWT; discipline codes are PRC, ROT, ELE, CIV, INS, MAT, HSE, DIG; regions
include `sea`, `apac`, `global`. Every filter is exact-match: a mistyped code returns an
empty page that reads like "no data" and is not.

## The four rules that override everything else

1. **Cite the url.** Every source, card, vendor, project and figure carries `url` /
   `source_url` / `source.url`. An answer without a url is not using this library — it is
   guessing near it.
2. **`licence` and `reuse_level` are recorded labels, not a serving gate.** Every stored text may be
   read and used to answer; the agent decides whether it is useful, and a human decides what is
   published or redistributed outside the library. Carry the labels and cite the url;
   `summary-only` and `catalog-only` sources have no stored text, so cite and describe their coverage.
3. **A figure without its basis is not usable.** `find_figures` returns `basis` for a
   reason (installed vs overnight vs LCOE, per kW vs per kWh, feed conditions) — carry the
   basis and the dollar year into the answer.
4. **Recorded gaps are admissions, not homework.** Do not fill a gap with an estimate and
   present it as the library's answer; name the gap (field, reason, where the next look
   goes) instead.

## Working habits that keep answers honest

- `search` *finds*; the `get_*`/`list_*` tools *read*. Search rows carry licence and
  `reuse_level` — check them before quoting.
- `search` ranks by **concept coverage, not literal wording**: the query is expanded through
  the library's concept groups (carbon = carbon + co2) and a record covering more of your
  query's concepts outranks one that repeats a word. Ask with the concepts you want answered —
  `carbon capture amine` ranks the amine post-combustion card first although that card is
  written in CO2 — and keep the query short: every extra word is a concept the record must
  also cover. A genuinely rare word is a **qualifier**, not another option: a product or process
  code (`KS-1`, `MDEA`, `Sulfinol`, `Benfield`) puts the records carrying it first even beside a
  common word, so typing a code you saw on a vendor page is enough — no need to know our phrasing.
- `search` is **hybrid keyword + semantic** and a plain-language description works without the
  catalogue's technical term: `machine that uses electricity to split water into hydrogen and
  oxygen` returns `h2-alkaline-electrolysis` first. The query is embedded locally by one persistent
  model in the server (no external embedding API key; query vectors are cached), so a warm hosted
  search returns in roughly half a second — Copilot Studio's own planning and answer generation add
  the rest of its response time. If a row carries `"search_mode": "keyword-only"`, the semantic half
  was unavailable for that call and the ranking is literal keywords; `library_stats()` reports
  `semantic_search` and `query_embedder` so you can tell why.
- An empty `find_figures` result means the cards hold no figure for that question. Answer
  with `list_gaps(field="costs"|"performance")`, not an estimate. An unknown `kind` raises
  on purpose: a silent fallback would hide the typo.
- Unknown ids return empty or null, not an error. An empty page can be a typo or real
  absence — confirm absence through `list_technology_register` (topics with no card yet)
  and `list_gaps` before saying "not in the library".
- `get_document` pages in characters (`offset`/`limit`, default 20,000, hard cap 100,000):
  check `total_chars` first; the corpus holds documents over 2M characters. Every collected
  document's stored text is served; `licence` and `reuse_level` are labels in its metadata.
- Never call a `list_*`/`compare_*` tool with no filter or query: unfiltered `list_by_tag()`,
  `list_equipment()`, `list_products()`, `list_projects()`, `list_drawings()`, `list_vendors()`
  and `compare_technologies()` return 100–700 KB and can blow an agent's context. Start with
  `search(..., limit=5)`, narrow with `query`/`sector`/`region`/`technology_ids`, then read one
  record with `get_*`; page `get_document` in small slices (`limit=4000`).
- The corpus holds **one document per source url** (scheme/`www.`/trailing-slash/arXiv-version
  variants are the same document, and a metadata-only record is not kept beside the full text).
  `list_documents` and `search` never return the same document twice, so a `path` is a stable
  handle — an absent document is absent, not stored under a second copy.
- Vendor ownership lives in `notes` and `aliases`: a brand named on a card may resolve to
  a parent record (acquisitions are common). `get_vendor` on the parent before concluding
  a brand is missing.
- A product parameter is only usable with its printed `basis` **and** its `source_url` — the
  OEM catalogue/datasheet page it was read from. Open that URL before reusing the figure.
  Values printed in two variants (50 Hz and 60 Hz, or two sources that disagree) are stored
  as separate specs, never reconciled; a parameter with no `source_url` is an unsourced gap,
  not a fact. `list_products`/`list_materials` with no arguments show the types and
  categories; a broad `query` returns every matching line, so narrow with `product_type` or
  `manufacturer` (a vendor id from `list_vendors`).
- A drawing record (`list_drawings`/`get_drawing`) is a **citation, not a copy**: the diagram
  itself is not in the repository — open its `url` and respect the recorded licence before
  showing or reproducing anything.
- `list_by_tag` is the source inventory — sector/discipline code, region, `reuse_level`,
  source type, Asia Pacific first. Cheaper than `search` when the question is "what do we
  hold on X" rather than "what does X say".
- `list_projects(country=…)` canonicalises mixed spellings ("US", "USA", "United States"
  all match). `compare_technologies(technology_ids=[…])` bypasses the filters and compares
  named cards side by side in the order given.
- `library_stats()` answers "how fresh is this" and whether semantic search is active: `backend`
  (`postgres` or `sqlite-fallback`), `semantic_search`, `query_embedder` and `vectors`. If results
  disagree with the website, both read the same database — check `GET /api/version` for drift.
- `sql_query` runs ONE read-only `SELECT`/`WITH` statement (no semicolon, 15 s timeout,
  500-row cap) against Postgres schema `og`. Read `db_catalog()` first for the tables,
  views and the `hybrid_search`/`graph_neighbors` functions.

Worked chain — "what would it cost to capture CO₂ from a cement plant?":
`compare_technologies(sector="CCS", application="cement")` → `get_technology` on the
relevant cards → `find_figures(technology_id="ccs-amine-post-combustion", kind="cost")` →
answer with the figure **and** its basis and dollar year → `list_gaps(sector="CCS",
field="costs")` to state what the card admits it lacks.

Worked chain — "what does a vendor's package boiler actually print?":
`list_vendors(sector="PWR", query="boiler")` → `list_products(manufacturer="cleaver-brooks",
product_type="boiler")` → `get_product` on the model → quote each parameter with its printed
basis and its OEM `source_url` → `list_drawings(diagram_type="PFD", query=…)` for a citable
diagram of the same duty, and `list_materials(material_category=…, query=…)` where the
question is a material property rather than a machine.

## All 32 tools (exact names)

`compare_technologies`, `db_catalog`, `find_figures`, `get_document`, `get_drawing`,
`get_equipment`, `get_glossary_term`, `get_material`, `get_product`, `get_project`,
`get_register_entry`, `get_source`, `get_standard`, `get_technology`, `get_vendor`,
`graph_neighbors`, `library_stats`, `list_by_tag`, `list_documents`, `list_drawings`,
`list_equipment`, `list_gaps`, `list_glossary`, `list_materials`, `list_products`,
`list_projects`, `list_standards`, `list_technology_register`, `list_vendors`, `search`,
`sql_query`, `taxonomy`.

When in doubt call `library_stats` or `taxonomy` first and trust `tools/list` over this
list. The `/mcp/copilot` profile exposes only the gateway pair `techlib_tools` +
`techlib_call` (2 tools) that reaches these same 32 tools with complete results.

## How the figures are worked out

<https://www.hilir.app/methods/techlib> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- Figures are quoted from their sources and never calculated. Search order shows how well a record matches, not its quality.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server as a custom connector or MCP wizard entry.
  For the smallest tool surface use `https://techlib-api.hilir.app/mcp/copilot` (Streamable HTTP;
  authentication API key → Header → `X-API-Key` with the estate key, or Bearer). It exposes only
  two tools — `techlib_tools` (catalogue of all 32) and `techlib_call({tool, arguments_json})`
  (any tool, complete result as one JSON content block) — and reaches all the same data. Paste this skill's body into the
  agent's **Instructions** (or a Topic) as operating guidance. Hosted `search` returns in ~0.5 s
  warm; the agent's own orchestration and final-generation turns dominate end-to-end answer time.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows below still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
