---
name: hilir-tlea
description: Use the Technology Library East Asia (TLEA) MCP server — 9 read-only tools (search, resolve, get_entity, get_entities, list_records, facets, stats, list_gaps, list_terms) over a curated East Asian energy-technology evidence base with zh/ja/ko/vi termbase resolution, plus the 22-action Copilot Studio/Power Automate REST connector. Covers the stateless connection (plain POST, no session id), authentication (Access JWT or estate key with catalog:read), the per-kind filter contract, CJK query strategy, and the edge gotchas (Cloudflare 1010 on python-urllib, 421 host allow-list, trailing slash). Use when asked to query TLEA, tlea.hilir.app, tlea-api.hilir.app or the hilir-tlea plugin, or to find East Asian energy technology records, standards, vendors, projects or documents.
---

# TLEA MCP (Technology Library East Asia)

TLEA is a **read-only** evidence base of East Asian energy technology records — sources,
documents, technologies, patents, vendors, equipment, projects and standards. The MCP door
exposes the same repository the REST API serves (`/api/v1/*` is the primary surface); there
are **no write tools** and the contract test fails if one ever appears. Never attempt a
mutation through it.

## Connection

| | |
|---|---|
| Production MCP | `https://tlea-api.hilir.app/mcp` (the edge normalizes to `/mcp/`; **use the trailing slash everywhere**) |
| Production REST | `https://tlea-api.hilir.app/api/v1/*` |
| Local MCP | `http://127.0.0.1:8000/mcp/` (also :8002; **other ports answer `421 Invalid Host header`** — FastMCP `allowed_hosts`) |
| Auth header | `Authorization: Bearer <credential>` — a hilir Access JWT with `aud` = a registered resource origin (`https://tlea.hilir.app` / `https://tlea-api.hilir.app`), **or** a person's estate key with the `catalog:read` scope |
| Accept header | `application/json, text/event-stream` (mandatory — responses arrive as SSE `data: ` lines) |
| Copilot Studio / Power Automate connector | `https://access.hilir.app/connectors/tlea.swagger.json` — OpenAPI 2.0, API key in `x-api-key` (paste the estate key when creating the connection), 22 REST actions covering search, resolve, stats, facets, terms, gaps and list + get for all 8 record kinds. Re-import after connector updates. |
| Copilot Studio MCP wizard | `https://tlea-api.hilir.app/mcp/` — Streamable HTTP with OAuth 2.0 (manual client in Access, scope `catalog:read`); responses are SSE |

Every tool requires `catalog:read`. A valid credential without it → `403 {"error":"forbidden","required":"catalog:read"}`; missing/expired/wrong-audience → `401 {"error":"unauthorized"}`.

Credential rules that were deliberately settled and must not be "simplified":

- **There are no `sk-` keys.** They were deleted (D36); never reintroduce them.
- **Any valid, unexpired estate key with `catalog:read` passes the MCP door.** There is no
  per-door key registration — a 401 from an old key means the key is expired/revoked, not
  "unregistered".
- The public door also accepts `x-api-key: <JWT or estate key>` for connector clients
  (`Authorization` wins when both are present). It never forwards a caller's credential: on the
  edge→container hop that header carries the internal key.
- The `hilir-tlea` ZCode plugin channel authenticates itself with its own credential
  (`hilirToken` in `~/.zcode/cli/plugin-secrets.json`); if the plugin 401s, its key has
  lapsed — the fix is minting a new estate key in the Access account page, not extracting
  the shown-once secret.

## Raw client recipe (stateless)

Streamable HTTP with `stateless_http=True`: every call is one self-contained POST. There is no
`mcp-session-id`, and `initialize` is optional for a raw client (an MCP client still sends it; the
response carries the server `instructions`, the at-connection agent loop). Replies arrive as SSE
`data: ` lines.

```bash
BASE="https://tlea-api.hilir.app/mcp/"
TOKEN="…"   # Access JWT or estate key with catalog:read
H=(-H "Authorization: Bearer $TOKEN" -H "accept: application/json, text/event-stream" \
   -H "content-type: application/json")

curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' "$BASE"
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"facets","arguments":{}}}' "$BASE"
```

If an MCP client (not raw curl) shows an old tool list, that is a **per-session tool
cache** — reconnect and it refreshes. A short description is a stale cache, not an old server.

## The 9 tools

| Tool | Purpose |
|---|---|
| `search(q, kind?, sector?, discipline?, region?, reuse_level?, lang?, limit?, offset?)` | Hybrid keyword+vector search. CJK queries are resolved through the termbase first; an unresolved CJK phrase is still searched by meaning via embeddings (Gemini Embedding 2 via OpenCode Go, 1024-d; cosine floor 0.50), and plain-language English descriptions work too. Returns `rows`, `total`, and the `resolution` that was applied |
| `resolve(q, lang?)` | The diagnostic door: how a query would resolve (`resolved_by`: termbase / alias / cache / mt / none) and the English query `search` would actually run. Call it when a CJK query underperforms — the fix is termbase vocabulary, not rephrasing |
| `get_entity(kind, id)` | One record by kind + id; ids are stable slugs from `search`/`list_records` |
| `get_entities(kind, ids)` | Batch fetch, ≤20 slugs; found/missing split, duplicates collapsed, unknown kind raises |
| `list_records(kind, sector?, country?, status?, q?, filters?, limit?, offset?)` | Browse a kind without ids. Returns `count` (page), `total` (all matches), `offset`, and is **filter-honest**: `applied` vs `ignored` say which filters reached the query |
| `facets()` | Valid filter codes for every kind. **Call first** — a wrong code returns zero rows silently, never an error |
| `stats()` | Counts by kind, translation coverage, last load — the cheapest check a layer exists at all |
| `list_gaps(kind?, field?, q?, limit?)` | The content-QA gap queue: which record is missing what, why, and where to look next. The acquisition pass reads this before planning a batch |
| `list_terms(lang?, q?, limit?)` | The zh-Hans/zh-Hant/ja/ko/vi termbase the resolver uses. Check exact vocabulary here **before composing a CJK query** |

Eight kinds: `source`, `document`, `technology`, `patent`, `vendor`, `equipment`, `project`,
`standard`. An unknown kind raises with the valid list — never return "nothing found" for a
misspelled kind.

## The agent loop

```
facets()                      → learn the valid sector/discipline/region codes
list_records(kind, sector=…)  → browse what exists (offset/total for paging)
get_entity(kind, id)          → or get_entities for a batch of up to 20
— or, when the id is unknown —
list_terms(lang=…, q=…) → search(q) → get_entity(kind, id from the rows)
```

`search` is not a free-text-only tool: name a `kind` or `sector` when you know one, or the
vector pool (capped at 50 per kind) will rank across everything. Read `rank` for order —
rows are fused keyword+vector, and `score` is a per-engine diagnostic that is **not**
comparable across engines. Use `matched_by` for provenance (`name`/`alias`/`body`/`vector`/`hybrid`).

## Reading the labels

Every row carries licence and quality metadata; quote it with any figure you take:

- `licence` / `reuse_level` / `permitted_use` — what may be reused. Pass `reuse_level`
  explicitly when a consumer must only see reusable text (`full-text-open` vs
  `full-text-restricted` vs `summary-only` vs `catalog-only`).
- `restricted: true` is a **label, not a filter** — filtered content still appears with the
  label. Never strip or downplay it in a summary.
- `verification`, `quality_tier`, `last_verified` — provenance strength.
- `claim: true` marks a vendor-published figure; say so when citing it.
- Restricted text is served to an authenticated caller when a body exists. A document that returns
  metadata only says so in `body_available` — that is a licence or collection boundary, not a fetch
  failure. Don't retry it.

Per-kind `list_records` filters (common four named; the rest inside `filters`):

| Kind | Filters |
|---|---|
| `source` | `code`, `region`, `reuse_level`, `source_class`, `verification`, `sector` |
| `document` | `source_id`, `language`, `reuse_level`, `translation_status` |
| `technology` | `category`, `sector` |
| `patent` | `jurisdiction`, `applicant`, `status`, `family_id`, `sector` |
| `vendor` | `role`, `sector`, `country` |
| `equipment` | `category`, `sector` |
| `project` | `country`, `status`, `sector` |
| `standard` | `issuer`, `status`, `sector` |

`licence_class` (`open`/`restricted`/`unknown`) is the normalised axis on sources and
documents. A filter a kind cannot use comes back in `ignored`, not silently dropped —
`{"kind":"document","sector":"WWT"}` → `applied: [], ignored: ["sector"]`. Don't
re-issue it; browse with a different kind or filter.

## Edge gotchas (each has cost a debugging session)

- **Cloudflare error 1010 blocks python-urllib fingerprints** on `tlea-api.hilir.app` (curl
  passes). Any scripted HTTP probe uses curl or a normal browser User-Agent, never bare
  urllib.
- **`/mcp` without the trailing slash** is 307-normalized at the edge (works), but locally
  FastMCP requires `/mcp/` outright.
- **`421 Invalid Host header`** means the Host is not in FastMCP's allow-list (locally: a
  port other than :8000/:8002; in the runtime-test harness on :8014, rewrite the Host to
  `127.0.0.1:8000`).
- Don't propose a second introspection cache on the client side — verdicts are already
  cached 60 s server-side, and instant revocation is a deliberate guarantee, not latency.
- 400 = unknown kind / bad parameter; 503 = database or internal-key problem (an outage,
  never "revoked").

## When the MCP layer is unavailable

The REST surface answers the same questions with the same credential and needs no session:

```bash
curl -fsS -H "Authorization: Bearer $TOKEN" "https://tlea-api.hilir.app/api/v1/search?q=%E5%8A%A0%E6%B0%A2%E8%A3%82%E5%8C%96&limit=5"
curl -fsS -H "Authorization: Bearer $TOKEN" "https://tlea-api.hilir.app/api/v1/technologies/<id>"
```

Endpoints mirror the tools: `/stats`, `/facets`, `/gaps`, `/terms`, `/resolve`,
`/search`, `/sources|documents|technologies|patents|vendors|equipment|projects|standards`
(list + `/{id}`). `q` ≤ 500 chars, `limit` 1–100, lists carry `X-Total-Count`. Errors use
`{"error":"..."}` with no stack trace, no SQL, no query text — the same is true of MCP
responses; don't echo query text anywhere it could be logged as an error message.

## All 9 tools (exact names)

`facets` (exact filter codes — call before filtering), `stats` (layer inventory and load
state), `search` (hybrid keyword+vector; read `matched_by`, never order by `score`),
`resolve` (termbase translation of a zh/ja/ko/vi query), `list_terms` (the termbase
vocabulary — check it before composing a CJK query), `list_records` (browse one kind with
filters; it reports which filters applied vs were ignored), `get_entity` (one record by
id), `get_entities` (batch, ≤20 ids), `list_gaps` (what is not yet sourced).

## How the figures are worked out

<https://www.hilir.app/methods/tlea> explains, for people, the standards or sources, formulas,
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
- **Microsoft Copilot Studio**: two paths. For plain REST tools, import
  `https://access.hilir.app/connectors/tlea.swagger.json` as a custom connector, choose
  API Key and paste the estate key (`x-api-key`); it exposes 22 catalog actions
  (`SearchCatalog`, `ResolveName`, `GetStats`, `GetFacets`, `ListTerms`, `ListGaps`,
  `ListSources`/`GetSource`, `ListDocuments`/`GetDocument`, `ListTechnologies`/`GetTechnology`,
  `ListPatents`/`GetPatent`, `ListVendors`/`GetVendor`, `ListEquipment`/`GetEquipment`,
  `ListProjects`/`GetProject`, `ListStandards`/`GetStandard`). For the 9 MCP tools, add the
  MCP server in Copilot Studio's MCP wizard at `https://tlea-api.hilir.app/mcp/`
  (Streamable HTTP, OAuth 2.0 manual client in Access, scope `catalog:read`). Either way,
  paste this skill's body into the agent's **Instructions** (or a Topic) as operating guidance.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows below still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
