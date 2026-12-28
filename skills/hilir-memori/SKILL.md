---
name: hilir-memori
description: Use the Hilir Memori MCP server (memori.hilir.app) — a private, per-user agent memory with pinned working memory loaded at session start, typed JSONB tables and schema-validated versioned records (run-state), hybrid full-text+vector recall of facts and documents, and a versioned knowledge graph with trace/audit/diff. Use whenever an agent must remember a user or project across sessions — boot pinned context, save or recall a fact/decision/risk, keep structured run-state rows, chunk and search a document, or build/query a graph of entities — and whenever the task is to replace ad-hoc chat memory or Copilot Studio Dataverse memory with durable, isolated storage.
---

# Hilir Memori — private agent memory over MCP

Memori is a **zero-LLM** store (PostgreSQL 18, forced row-level security): the calling
agent does the thinking; Memori stores, validates, indexes, traverses, audits and diffs
deterministically. Three capability profiles exist — pick the narrowest that fits:

| Endpoint | Tools | For |
|---|---|---|
| `POST /mcp` (full) | 28 | Everything below |
| `POST /mcp/general` | 23 | Memory/tables/run-state/batch (no graph) |
| `POST /mcp/readonly` | 12 | Read/query/trace/audit/diff only |

## Connect

```
URL:      https://memori.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The credential is an estate/Access credential from access.hilir.app. Scopes:
**`memori:read`** (boot/recall/reads/graph trace) and **`memori:write`** (saves/upserts).
Ownership is **Option B**: every call carries an explicit `user_id` (`System.User.Id` in
Copilot Studio) and `project_key`; without `project_key` nothing crosses projects, and
run-state tools require `user_id`. Under a shared maker sign-in the identity is
caller-declared via `user_id`, so the shared key must be network-restricted to the
tenant/agent. Never invent another user's id, and never read across users/projects.

Error shape: tools return `{"error","code","status"}` rather than raising — read the
message and fix the argument; do not retry unchanged.

## Write rules

- **Use exact argument names.** Direct tools take JSON strings (`data_json`, `rows_json`,
  `columns_json`, `new_columns_json`, `nodes_json`, `edges_json`, `operations_json`,
  `prop_filter_json`, `data_filter_json`, `default_values_json`); sending `data` or
  `nodes` to a direct tool is an error.
- **Owner-global schemas and tables:** `record_schema_define` defaults `project_key='*'`.
  For `record_schema_list`, a concrete `project_key` lists that project's schemas plus
  owner-global `*` schemas, while `project_key='*'` (default) lists owner-global schemas
  only. `record_describe` checks the concrete project schema first, then falls back to
  owner-global.
- **Schema/table deletion:** `record_schema_delete(record_type, confirm=...)` and
  `table_drop(table_name, confirm=...)` require `confirm` (or `confirm_id`) to exactly
  match the name; passing both must agree. A concrete `project_key` deletes only that
  project's schema/table (returns `not_found` for a global-only one); `project_key='*'`
  deletes the owner-global schema/table and its records across all the owner's projects.
- **`batch_write` args use the direct tool's names**, and also accept plain `data`,
  `nodes`, `edges`, `tags` and `linked_tags`. Give one form, not both. An unknown name is
  an error that names the operation index, and the whole batch rolls back. Example:
  `[{"op":"record_upsert","args":{"record_type":"log","record_key":"L-1","data":{"log_id":"L-1"}}}]`
- **`memory_save_fact`** takes the text in `content`; `fact` also works (not both).
- **Empty values:** `null` or `''` means no value in an optional date, datetime, number,
  boolean or choice column, and clears a stored value on update. Required columns must be
  inside the data, including `session_id` when the schema has that column.
- **TTL argument:** explicit JSON `ttl_days: null` is treated as unset (never expires).
  Positive `ttl_days` is accepted on facts, notes, working-memory blocks and graph
  nodes/edges, but rejected on **all** structured records (run-state or not).
- **What is kept:** on an existing record without a schema, omitted data, `status` and
  `summary_text` stay as stored; an update without `status` keeps the status. To empty a
  record on purpose, use `mode='supersede'` with `{}` (the old version stays in history).
- **Recall hint:** `memory_recall` returns 0 when `project_key` is omitted (and
  `include_run_state=true` requires `project_key`). If it returns `run_state_excluded`
  and a `hint`, matching run-state records were left out — repeat with
  `include_run_state=true`.

## The four storage primitives — pick by what you are keeping

1. **Pinned working memory** — compact blocks (`preferences`, `study_scope`,
   `glossary`, `design_basis`, `active_plan`) loaded on every boot:
   `memory_set_block` to write, `memory_boot(project_key)` to load at session start.
   Keep blocks short and current; boot refreshes blocks only.
2. **Typed tables & run-state records** — ad-hoc user tables: `table_create` →
   `table_add_columns` → `table_upsert_rows` → `table_read` → `table_drop`.
   `table_upsert_rows` accepts up to 200 rows per call; `auto_add_columns=true` is
   allowed on ad-hoc tables (`is_run_state=false`) only. Strict run-state:
   `record_schema_define` → `record_schema_list` / `record_describe` →
   `record_upsert` with `mode='upsert'|'create'|'update'|'supersede'`, then
   `record_get` / `record_query` / `record_count` (and `record_schema_delete`).
   Column types: `text`, lossless `decimal` (precision 0–4), `integer`, `boolean`,
   ISO `date`/`datetime`, case-sensitive `choice`. Primary columns are immutable;
   deletes are soft (`deleted_at`) until purged.
3. **Facts & documents (searchable memory)** — `memory_save_fact` and `note_save`
   (chunked documents; `note_save` replaces the same `doc_key`) for atomic findings;
   retrieve with `memory_recall` (hybrid full-text + trigram + vector RRF over
   `BAAI/bge-small-en-v1.5` embeddings). Run-state records are **excluded** from
   recall by default — pass `include_run_state=true` **with** `project_key` to
   include them.
4. **Knowledge graph** — `graph_upsert_batch` (nodes/edges with
   `upsert|create|update|supersede`, prop history; malformed payloads return 422
   naming the invalid/missing field and the accepted node/edge shapes),
   `graph_trace` (cycle-safe, active edges only), `graph_query` (nodes plus edges
   and expired listings), `graph_audit` (deterministic completeness),
   `graph_diff_revisions`. Nodes with an empty `drawing_tag` are document-learned
   drafts, not drawing artifacts.

Atomic multi-type writes: `batch_write` (up to 200 operations, one project key,
whole batch rolls back on any error). Cleanup: `memory_forget` handles one item
(`block`, `fact`, `record`, `note`, `graph_node`, `graph_edge`; `graph_edge` by
edge UUID or all of `from_tag`/`rel_type`/`to_tag`; forgetting a block is permanent;
forgetting a node reports retired/surviving edge IDs and retires incident edges);
`memory_forget_bulk(dry_run=true)` previews then archives structured record rows
(`user_records`) by `session_id`/`record_type` only — it does not reach learned
layers; `memory_purge(confirm_id=item_id)` is the single-item hard delete (same
item types; graph edge by key uses `confirm_id='from_tag|REL_TYPE|to_tag'`);
`project_purge(project_key)` previews per-type counts and, with `dry_run=false` and
`confirm` equal to the project key, clears that project's notes, facts, blocks, graph
nodes/edges, records, schemas and audit rows (a specific project key only, never `*`);
`record_schema_delete(record_type, confirm=...)` and
`table_drop(table_name, confirm=...)` remove a schema/table and its rows (see the
owner-global rule under Write rules).

**TTL:** `ttl_days` is visible (`expires_at`) on facts, notes, working-memory blocks
and graph nodes/edges; unset, `null` or `0` means never expires (explicit JSON `null`
is accepted). Expired items leave active recall/graph/block results and appear as
expired (`expired`, `expired_edges`, `expired_blocks`). All structured records —
run-state or not — reject a positive `ttl_days`.

**Graph edges and audit:** `graph_query` returns active edges with IDs (`edges`,
`edge_count`) plus expired nodes/edges (`expired`, `expired_count`, `expired_edges`).
Forgetting a node reports `retired_edge_ids` and `surviving_edge_ids`.
`graph_audit` scopes DEXPI/ISA-5.1 drawing checks (unconnected equipment, dangling
lines, unmatched OPCs, incomplete control loops, missing critical specs) to nodes
with a non-empty `drawing_tag`; those checks decide `passed`/`issues_count`.
Document-learned drafts (empty `drawing_tag`) are listed separately in
`unverified_drafts`/`unverified_draft_count` and never fail the audit.

## Session loop

```
memory_boot(project_key)        → pinned context for this session
memory_recall(query, project_key) → relevant facts/documents (and run-state only if asked)
… work, saving as you learn …
memory_save_fact / note_save / record_upsert / batch_write
memory_set_block                → update pinned context so the next session boots current
```

## Retention — the rule users must hear

Idle memory is auto-deleted: items unused **>14 days** (facts, documents, blocks,
graph, ad-hoc tables and their rows) are hard-deleted by the sweeper, as are
TTL-expired facts, notes, blocks and graph nodes/edges. **Strict run-state
schemas/records are exempt.** Listing schemas does not refresh the clock;
`memory_boot` refreshes blocks only. If something must survive, put it in a
run-state record — and tell the user which store you used.

## All 28 tools (exact names)

Pinned/facts: `memory_boot`, `memory_set_block`, `memory_save_fact`, `memory_recall`,
`note_save`, `memory_forget`, `memory_forget_bulk`, `memory_purge`, `project_purge`.
Tables: `table_create`, `table_add_columns`, `table_upsert_rows`, `table_read`,
`table_drop`.
Run-state: `record_schema_define`, `record_schema_list`, `record_describe`,
`record_schema_delete`, `record_upsert`, `record_get`, `record_query`, `record_count`.
Cross-type: `batch_write`.
Graph: `graph_upsert_batch`, `graph_trace`, `graph_query`, `graph_audit`,
`graph_diff_revisions`.

Trust `tools/list` and each tool's served description, plus the server's
`initialize` instructions, over this list when they disagree (the `/mcp/general`
and `/mcp/readonly` profiles expose subsets).

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server as a custom connector (Streamable
  HTTP, credential in the connector's auth header), pass `System.User.Id` as `user_id`
  on every call, and paste this skill's body into the agent's **Instructions** — this is
  Memori's home surface (it replaces Dataverse agent memory).
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows above still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
