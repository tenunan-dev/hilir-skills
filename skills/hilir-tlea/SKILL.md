---
name: hilir-tlea
description: Use the Technology Library East Asia (TLEA) MCP server — four read-only tools (overview, search, list, get) over every compiled TLEA data kind (sources, documents, technologies, patents, vendors, equipment, projects, standards, diagrams, specs, chunks, termbase, aliases, gaps) with zh-Hans/zh-Hant/ja/ko/vi termbase resolution and licence labels. Covers the MCP URL for Copilot Studio (paste the URL, no JSON upload), hilir Access estate key or OAuth 2.0 manual setup, filters, CJK query strategy, full-record fetches and edge gotchas. Use when asked to query TLEA, tlea.hilir.app, tlea-api.hilir.app or the hilir-tlea plugin, or to find East Asian energy technology records, patents, standards, vendors, projects or diagrams.
---

# TLEA (Technology Library East Asia)

TLEA is a **read-only** evidence base of East Asian energy technology records. Every agent uses
one MCP endpoint — `https://tlea-api.hilir.app/mcp/` — exposing **four high-coverage tools**
(`overview`, `search`, `list`, `get`). For Copilot Studio, paste that URL into the MCP wizard
(no OpenAPI/JSON file download or upload is needed). There are **no write tools** and never
should be.

## Connection

All authentication is **hilir Access** (`https://access.hilir.app`) — there is no separate
TLEA key or login.

| Surface | Endpoint |
|---|---|
| **MCP (all clients, incl. Copilot Studio)** | `https://tlea-api.hilir.app/mcp/` — stateless Streamable HTTP; use the trailing slash. Auth: an estate key from `https://access.hilir.app/#keys` with scope `catalog:read`, sent as `Authorization: Bearer <key>` or `X-API-Key: <key>`; or a hilir Access OAuth JWT with `aud` = `https://tlea-api.hilir.app` (or `https://tlea.hilir.app`) and scope `catalog:read`. Accept header: `application/json, text/event-stream` (replies are SSE `data:` lines). |
| **Copilot Studio — MCP wizard (recommended, no JSON)** | **Tools → Add a tool → New tool → Model Context Protocol** → Server URL `https://tlea-api.hilir.app/mcp/` (Streamable HTTP). Simplest auth: **API key → Header → `X-API-Key`** with your estate key from `https://access.hilir.app/#keys` (no `Bearer` prefix). Alternative: **OAuth 2.0 → Manual** — in Access (**Admin → OAuth clients**) create a client with the callback URL the wizard shows in its redirect URIs, attach resource `https://tlea-api.hilir.app`, and allow scope `catalog:read`; then enter the client id/secret, Authorization URL `https://access.hilir.app/api/auth/oauth2/authorize`, Token URL and Refresh URL `https://access.hilir.app/api/auth/oauth2/token`, scope `catalog:read`. |
| **Discovery metadata** | `https://tlea-api.hilir.app/.well-known/oauth-protected-resource` → resource `https://tlea-api.hilir.app`, authorization server `https://access.hilir.app/api/auth`, scope `catalog:read`. Access has no dynamic client registration, so Copilot uses Manual OAuth (or the API-key header). |
| **Raw REST (frozen fine-grained API)** | `https://tlea-api.hilir.app/api/v1/*` with `Authorization: Bearer` or `x-api-key`. Also `/api/v1/list`, `/api/v1/get`, `/api/v1/overview`. |
| **Legacy OpenAPI connector (optional)** | `https://access.hilir.app/connectors/tlea.swagger.json` — OpenAPI 2.0 v2.0.0, `x-api-key`, four actions (`GetOverview`, `SearchCatalog`, `ListRecords`, `GetRecord`). Only for existing Power Automate custom connectors; not needed for Copilot Studio — use the MCP URL above. |

Every tool requires `catalog:read`. Valid credentials without it return 403; missing/expired/
wrong-audience credentials return 401. Estate keys are verified by hilir Access introspection
(`catalog:read` is the boundary); OAuth tokens must be issued by Access for TLEA's audience.
Never paste a real key into this file or into chat — it lives only in the client's MCP
header/connector connection.

### MCP recipe (stateless)

```bash
BASE="https://tlea-api.hilir.app/mcp/"
TOKEN="…"   # estate key from access.hilir.app/#keys (catalog:read) or Access OAuth access token
H=(-H "Authorization: Bearer $TOKEN" -H "accept: application/json, text/event-stream" \
   -H "content-type: application/json")
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' "$BASE"
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"overview","arguments":{}}}' "$BASE"
```

## The four tools

| Tool | What it does | Key inputs |
|---|---|---|
| **`overview`** | Catalog orientation in one call: `stats` (counts by kind, translations, licences, restricted, last load), `facets` (exact valid codes), `coverage` (diagrams, chunks, aliases, terms, specs, gaps), `kinds` and `search_kinds` | none |
| **`search`** | Hybrid keyword + Gemini semantic search across all **9 primary kinds**: source, document, technology, patent, vendor, equipment, project, standard, diagram. Returns `rows` (with `rank`, `matched_by`, labels, snippet), `total`, and `resolution` | `q`, `kind?`, `sector?`, `discipline?`, `region?`, `reuse_level?`, `lang?`, `limit?` (1–100), `offset?` |
| **`list`** | Structured browse of **any kind**: the 9 primary kinds plus `spec` (equipment specs/figures), `chunk` (document passages), `term` (termbase), `alias` (searchable aliases), `gap` (content-QA gaps). Returns `rows`, `count`, `total`, `offset`, `applied` and `ignored` filters | `kind`, `q?`, `sector?`, `country?`, `status?`, and kind filters through `filters` (REST uses flat query params) |
| **`get`** | Fetch **one record or a batch of up to 20 ids** of a kind (primary 9 plus `chunk`). Returns the complete nested record: evidence/sources, equipment specs with basis/`source_url`/claim, patent links, project parties, translated body, aliases. Batch mode returns `{kind, records, missing}` and powers technology comparison | `kind`, `id?` or `ids?` |

### `list` kinds and filters

Pass `q`, `sector`, `country`, `status` as named arguments and the rest in `filters` (MCP) or as
flat query parameters (REST connector). Unsupported filters appear in `ignored` — never assume
they applied.

| Kind | Filters |
|---|---|
| `source` | `code`, `region`, `reuse_level`, `source_class`, `verification`, `sector`, `licence_class`, `q` |
| `document` | `source_id`, `language`, `reuse_level`, `translation_status`, `licence_class`, `q` |
| `technology` | `category`, `sector`, `q` |
| `patent` | `jurisdiction`, `applicant`, `status`, `family_id`, `sector`, `q` |
| `vendor` | `role`, `sector`, `country`, `q` |
| `equipment` | `category`, `sector`, `q` |
| `project` | `country`, `status`, `sector`, `q` |
| `standard` | `issuer`, `status`, `sector`, `q` |
| `diagram` | `diagram_type` (PFD/PID/BFD/UFD), `sector`, `discipline`, `q` |
| `spec` | `equipment_id`, `metric`, `q` |
| `chunk` | `document_id` (id or slug), `q` |
| `term` | `lang` (zh-Hans, zh-Hant, ja, ko, vi), `q` |
| `alias` | `entity_kind`, `entity_id`, `q`, `lang`, `origin` |
| `gap` | `entity_kind`, `entity_id`, `field`, `q` |

## Agent loop

```
overview()                                  → counts, valid codes, coverage
search(q="…", kind="technology")            → ranked ids + resolution + labels
get(kind="technology", ids=[id1, id2])      → full records side by side (compare)
list(kind="diagram", filters={...})         → browse/expose any data kind
list(kind="gap", filters={"entity_kind":…}) → what is not yet sourced
```

- `facets` codes are exact: call `overview` first, or wrong sector/discipline/region filters
  silently return zero rows.
- Rows are ordered by `rank` (fused keyword+vector); `score` is a per-engine diagnostic and is
  **not** comparable across engines/kinds. Use `matched_by` for provenance.
- `search` carries `resolution` for CJK queries: `query_en` is the English text actually searched,
  `resolved_by` says termbase/alias/cache/mt/none. An unresolved CJK query is still searched by
  meaning — inspect resolution before concluding a miss. Use `list(kind="term")` to inspect the
  vocabulary; a missing term is a termbase gap, not a reason to switch to English.
- Omit `kind` only when you want a mixed-kind ranking (top hits may be a project, technology or
  equipment record); pass `kind` to focus on technologies, equipment, specs, diagrams, etc.
- **Latency and output size (measured live):** fresh `search` ~1.6 s (cached/repeated ~0.5 s),
  `list`/`get` ~0.15–0.5 s — far inside Copilot Studio's 120 s tool timeout. `overview` is ~82 KB
  and a 20-id `get` can reach ~109 KB, so when context is tight call `overview` once per
  conversation, pass `kind` to `search`, and batch `get` 2–5 ids at a time (use `limit` on lists).

## Reading the labels

Every row/record carries licence and quality metadata; quote it with any figure:

- `licence`, `reuse_level` (`full-text-open`, `full-text-restricted`, `summary-only`,
  `catalog-only`), `permitted_use`: what may be reused. Pass `reuse_level` explicitly when a
  consumer may only see reusable text.
- `restricted: true` is a **label, not a filter** — never strip or downplay it.
- `verification`, `quality_tier`, `last_verified`: provenance strength.
- `claim: true` marks a vendor-published figure; say so when citing it.
- Restricted text is served to authenticated callers when a body exists; a metadata-only
  document says so in `body_available` — never retry it as a fetch failure.
- Equipment specs carry `basis` and `source_url` (and the equipment `description` ends with
  `Primary source: <url>`); open and cite that URL when reusing a parameter. A spec without
  `source_url` is a gap, not a fact.

## Edge gotchas

- **Cloudflare 1010 blocks python-urllib fingerprints** on `tlea-api.hilir.app`; use curl or a
  normal browser User-Agent, never bare urllib.
- **`/mcp` vs `/mcp/`**: the edge normalizes `/mcp` → `/mcp/`, but use the trailing slash directly;
  locally FastMCP requires `/mcp/` and only accepts allowed Hosts (`421 Invalid Host header` otherwise).
- **SSE responses**: MCP responses are `text/event-stream` `data:` lines; use the MCP wizard or
  an MCP client (the legacy Power Automate connector uses four explicit REST actions because a
  JSON connector cannot parse SSE).
- 400 = unknown kind/bad parameter; 401/403 = credential/scope; 503 = database/internal outage.

## Methods page

<https://www.hilir.app/methods/tlea> explains for people the sources, ranking formulas,
defaults and limits behind TLEA's answers. Link it when explaining figures or trust.

## Using this skill in any client

- **Claude Code / Claude / GitHub Copilot / ZCode**: reads `SKILL.md` natively (folder name =
  `name`; the description decides when it loads).
- **Microsoft Copilot Studio — MCP wizard (recommended, no JSON)**: **Tools → Add a tool →
  New tool → Model Context Protocol**; Server URL `https://tlea-api.hilir.app/mcp/`; Streamable
  HTTP; Authentication **API key → Header → `X-API-Key`** with an estate key from
  `https://access.hilir.app/#keys` (or OAuth 2.0 → Manual as above). It discovers the four tools
  `overview`, `search`, `list`, `get` — far inside Copilot Studio's 25–30 recommended tool
  budget. Paste this skill body into the agent **Instructions** (or a Topic).
- **Microsoft Copilot Studio — Power Automate connector (legacy, optional)**: only if you
  already imported `https://access.hilir.app/connectors/tlea.swagger.json` — no new download or
  JSON upload is needed; use the MCP URL instead.
- **ChatGPT / Gemini / Mistral / DeepSeek / Z.ai**: put the MCP URL and credential in the client's
  MCP settings where supported; otherwise hand-call the same `tools/call` JSON-RPC shapes or use
  the REST endpoints `/api/v1/overview`, `/api/v1/search`, `/api/v1/list`, `/api/v1/get`.
- **Credentials never go in this file or in chat.** If a tool answers 401/403, ask the human for a
  valid credential/scope; never retry with a guessed key.
