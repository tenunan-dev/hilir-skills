---
name: hilir-ruang
description: Use the Hilir Ruang MCP server (ruang.hilir.app) — a private, temporary file worktable for agents: open a space with a code, write/patch/read/move/copy/search/delete files, revert a file to an earlier version, and move large files in chunks, with everything kept 72 hours after last use. Use whenever an agent (especially in Copilot Studio) needs somewhere to keep working files during a task — drafts, generated documents, handoff artefacts — or to hand a file to the user or another agent; never for permanent storage (OneDrive/SharePoint/Dataverse remain the system of record). Ruang stores files only; it does not open or edit Office or PDF content.
---

# Hilir Ruang — temporary agent worktable over MCP

Ruang is a private, ephemeral (72 h) file store for agents. It stores files of any type
in any folder layout; it does **not** open, preview or edit Office/PDF content — use
Conteng to create/edit those, then keep the artefact here if a later step needs it.

## Connect

```
URL:      https://ruang.hilir.app/mcp      (12 tools, stateless Streamable HTTP)
Headers:  Authorization: Bearer <credential>   (estate key, scope ruang:use)
```

**First call, always:** `storage_open` → returns a `space` code (`rk-…`). Pass that code
as `space` on every other tool in this chat. Tell the user once, in plain words: their
code, that files are kept 72 hours after last use, that pasting the code into a new chat
reopens the same space, and that the code works like a password. If the user presents a
code, call `storage_open` with it to reopen. Never invent a code, never save it in shared
memory or knowledge, never show it to anyone else. (Clients that can send a
`Hilir-User-Id` header get one space per user instead — the code is then unneeded.)

Binary REST bridge for Agent Flows (same credential, `Hilir-Space: <code>` header):
`GET /api/v1/files`, `PUT|GET|DELETE /api/v1/files/{path}` — binaries move without
base64. Errors return `{"error","code","status"}` — read and fix, never retry blind.

## The loop

```
storage_open                 → space code (tell the user what it is and the 72h rule)
file_write / file_patch      → create or edit working files
file_read / file_list / file_search → read back / find things before editing
file_move / file_copy / file_delete → organise and clean up
file_revert                  → undo a bad patch (up to 3 versions kept per file)
file_upload_chunk / file_download_chunk → large files, in pieces
```

Rules:

- **Every call restarts the 72-hour clock** for the space. There is no way to keep a
  space longer except to keep using it — and no way to delete a whole space (agents can
  delete single files, never the space).
- **Limits:** 100 MiB per file, 1000 files / 1 GiB per space, 5 GiB global. Up to 3 undo
  versions per file count against the quota; oldest drop first under pressure.
- **Path-jailed and private:** directories are HMAC-derived per space; only issued codes
  work, and codes are never stored or logged server-side. One code per chat/task.
- **Not a system of record.** Anything that must persist beyond the task belongs in
  OneDrive/SharePoint (documents), Memori (agent memory/run-state), or a repo — hand the
  user the file from Ruang and say where the permanent copy must go.

## All 12 tools (exact names)

`storage_open`, `file_list`, `file_search`, `file_read`, `file_write`, `file_patch`,
`file_move`, `file_copy`, `file_delete`, `file_revert`, `file_upload_chunk`,
`file_download_chunk`.

Trust `tools/list` over this list when they disagree.

## Using this skill in any client

This file is a portable Agent Skill (`name` + `description` frontmatter only) — the same
file works unchanged wherever a client can read it. Skill support differs: use whichever
row matches your client, and never rewrite the file to fit the client.

- **Claude Code / Claude, GitHub Copilot-committed skills, ZCode**: reads `SKILL.md`
  natively (folder name = `name`; the `description` decides when it loads).
- **Microsoft Copilot Studio**: add the MCP server as a custom connector (Streamable
  HTTP, credential in the connector's auth header), paste this skill's body into the
  agent's **Instructions** (or a Topic), and let the agent call `storage_open` first —
  Ruang was built for Copilot Studio; Agent Flows can use the REST bridge above.
- **ChatGPT, Gemini, Mistral (Le Chat/Vibe), DeepSeek, Z.ai (GLM)**: put the MCP server
  URL and credential in the client's MCP/connector settings where supported, and paste
  this skill's body into the custom-GPT / Gem / agent / developer instructions. Where a
  client has no MCP support, paste the body and call the same JSON-RPC `tools/call`
  shapes by hand — the workflows above still apply.
- **Credentials never go in this file or in chat.** The estate key (or Access JWT) lives
  only in the client's MCP header/connector configuration. If a tool answers 401/403,
  the credential or its scope is wrong — ask the human; do not retry with a guessed key.
