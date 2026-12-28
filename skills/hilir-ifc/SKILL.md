---
name: hilir-ifc
description: Read, summarise, check and write IFC building models through the HILIR IFC MCP server (ifc.hilir.app) — 11 tools to upload and store IFC files, list elements and property sets, check against IDS 1.0 rules, detect volumetric clashes between models or within one with selectors and tolerances, and write IFC4 models from a JSON plan. Use when the user asks to open or summarise an IFC model, list walls or storeys, run an IDS check, find clashes or soft/hard overlaps between architectural and MEP models, or create a simple IFC4 model with walls, slabs, columns, beams and property sets.
---

# HILIR IFC — read, check and write IFC models over MCP

`ifc.hilir.app` stores IFC models per account, reads their structure and geometry with
IfcOpenShell, checks them against IDS 1.0 documents with ifctester, finds volumetric clashes
between two models (or within one), and writes new IFC4 models from a JSON spec. It is a
separate service from CAD: `cad` draws and takes off, `ifc` owns model reading, checking and
writing.

Engines are pinned: **IfcOpenShell 0.9.0.post1**, **ifctester 0.9.0**, **numpy 2.5.5**, and
HILIR IFC's own exact mesh-overlap clash test. Every result carries an `engine` block and an
`inputs` block.

## Connect

```
URL:      https://ifc.hilir.app/mcp
Headers:  Authorization: Bearer <credential>   (or X-Api-Key: <credential>)
```

The credential is an **estate key** from access.hilir.app (or an Access JWT with
`aud = https://ifc.hilir.app`) carrying the scope **`ifc:run`**, the single scope every tool
checks. `401` = missing or invalid credential; `403` = valid credential without the scope (fix
the grant, do not retry).

Open without a credential: `GET /healthz`, `/llms.txt` (the operating guide) and
`/.well-known/oauth-protected-resource`. Models are private to the account (or the
`Hilir-User-Id` subdivision of it) that stored them.

## Units and model handling

Results are in **SI metres**: IfcOpenShell geometry output is metres whatever the file's declared
length unit (`convert-back-units` off), so bounding boxes, tolerances and clash geometry are
metres. Unit metadata in `model_summarise` still reports the file's declared unit and scale (for
example Duplex_Electrical is `FOOT`, 0.3048 m per unit, with storeys at 3.1 m and 6.0 m).

Models are stored gzipped with their sha256. Upload sends the `.ifc` bytes as **base64** in
`ifc_base64` (file up to 10 MB; request body up to 16 MB). `model_id` prefixes are `mdl_`.

## The loop

1. **`get_capabilities`** once: engines, units, limits, capabilities and `not_available`.
2. **`model_upload`** with `name`, `ifc_base64`, optional `filename` and `description`. Or
   **`ifc_create`** to write a new IFC4 model from a spec. `model_list` shows your models.
3. **`model_summarise`**: schema, header, units, counts, storeys with element counts, property
   set names, and a geometry pass (shapes, triangles, missing geometry, errors, world bounds).
4. **`model_elements`** with optional `ifc_class`, `name_contains`, `storey`, `include_psets`,
   `limit` (default 50) and `offset`.
5. **`ids_check`** with `ids_xml` (IDS 1.0 XML text) and optional `max_failed` / `include_passed`.
6. **`clash_check`** with `a_model_id`, `b_model_id` (the same id for a self-check), optional
   `a_selector`, `b_selector`, `a_ignore`, `b_ignore`, `tolerance_m` (default 0.001 = 1 mm) and
   `max_clashes` (default 100).
7. **`model_export`** returns the stored IFC bytes as base64 with the sha256; **`model_delete`**
   removes a model permanently.

`get_tool_schema` with a tool name returns that tool's full argument schema; with `ifc_create`
it also returns the spec fields and a worked example.

## The 11 tools

- **Discovery (2):** `get_capabilities`, `get_tool_schema`
- **Models (5):** `model_upload`, `model_list`, `model_summarise`, `model_elements`,
  `model_export`
- **Delete (1):** `model_delete` (permanent, no undo)
- **Checks (2):** `ids_check`, `clash_check`
- **Write (1):** `ifc_create`

Trust `tools/list` over this list when they disagree.

## Reading the results

- **`model_summarise`**: `geometry.bounds_m` is the world bounding box in metres;
  `missing_geometry` lists physical elements that produced no shape (for example Duplex's roof
  and two stairs); `error_count` counts tessellation errors; `spatial.storeys` has elevation and
  element counts (elements inside rooms count on the room's storey).
- **`ids_check`**: `result` is `pass`, `fail` or `not_applicable`; `status` is true/false/null.
  `summary` gives `specifications_applied`, `specifications_not_applicable`, `requirements` and
  `checks` counts. A specification whose `ifcVersion` does not name the model schema is not
  applied and says so. Failed entities list `ifc_class`, `name`, `global_id` and `reason`,
  capped at `max_failed`; `failed_entities_truncated` says when the list was cut. Counts are
  always full.
- **`clash_check`**: a clash is a **volumetric overlap** of the tessellated solids deeper than
  `tolerance_m` on every axis. Touching or flush faces are not clashes. `total` counts every
  pair found; `clashes` lists up to `max_clashes` with `a` and `b` (global_id, ifc_class,
  name); `truncated` says when the list was cut; `class_pairs` summarises the listed pairs.
  `elements.a`/`elements.b` give selected / with_geometry / without_geometry. `shared_global_ids`
  counts GlobalIds present in both different files (usually the same product in two exports),
  with a warning. `geometry_errors` reports tessellation errors per side. Selectors use
  IfcOpenShell selector syntax (e.g. `IfcWall`, `IfcFlowTerminal`, `IfcWall, IfcSlab`) and act
  on physical elements only.
- **`ifc_create`**: returns `model` (metadata), `counts` by type, `storeys`, and `elements` with
  their new `global_id`s. Coordinates are absolute world metres.

## The IFC4 write spec (`ifc_create`)

`spec` is an object with optional `project` (`name`, `description`, `author`, `organization`),
`site` (`name`, `description`), `building` (`name`, `description`), `storeys` (list of
`{name, elevation_m?, description?}`; default one storey `Level 1`; elevation is metadata only)
and required non-empty `elements`. All coordinates are world metres.

- **wall**: `{type:"wall", start:[x,y], end:[x,y], thickness_m, height_m, base_m?}` — centred on
  the start→end line, extruded upward from `base_m`.
- **slab**: `{type:"slab", outline:[[x,y],...], thickness_m, base_m?}` — simple polygon (≥3
  points, non-zero area), extruded upward from `base_m`.
- **column**: `{type:"column", position:[x,y], width_m, depth_m, height_m, base_m?}` — centred
  on `position` (width along X, depth along Y), upward from `base_m`.
- **beam**: `{type:"beam", start:[x,y,z], end:[x,y,z], width_m, height_m}` — centred on the 3D
  start→end line (width horizontal, height vertical).
- Every element accepts `name`, `storey` (required when there is more than one storey) and
  `psets` (`{PsetName: {Property: true|number|string}}`); property types are inferred (boolean,
  integer, real, label/identifier).

## Rules that bite

- **Storey in IDS:** IDS rules name exact IFC classes. In Duplex_A the walls are 56
  `IFCWALLSTANDARDCASE` and 1 `IFCWALL`; a rule naming only `IFCWALL` checks 1 wall. List both
  classes in the IDS when you mean all walls.
- **Tolerance:** the default `tolerance_m` 0.001 (1 mm) ignores overlaps of 1 mm or less on any
  axis. Lower it (for example 0.0001) to see hairline interferences; `0` counts any positive
  overlap and can include numerical contact noise. State the tolerance with any clash count.
- **Designed penetrations:** raw clashes include wall-embedded electrical boxes, sockets and
  switches. Report the raw total and filter with `a_selector`/`b_selector` and
  `a_ignore`/`b_ignore` rather than presenting the raw number as defects. On Duplex_A ×
  Duplex_Electrical at 1 mm: 72 raw clashes, of which 57 are `IfcWallStandardCase` ×
  `IfcFlowTerminal`; `a_selector:"IfcWall", b_selector:"IfcFlowTerminal"` gives 59.
- **Openings are excluded:** `IfcFeatureElement` (openings and similar) never takes part in
  clashes. A selector that only matches openings raises `empty_selection`. Elements without a
  valid mesh cannot clash and are counted in `without_geometry`.
- **Same GlobalIds across two files:** if two different files share GlobalIds, pairs with equal
  GlobalIds may be the same product in two exports; the warning and `shared_global_ids` flag it.
- **Same model:** pass the same `a_model_id` and `b_model_id` (with the same selectors) to check
  clashes inside one model; each unordered pair is reported once.
- **IDS schema versions:** a specification whose `ifcVersion` does not name the model schema is
  not applied; when none apply the result is `not_applicable`, not `pass`. Check
  `specifications_not_applicable` before reporting a pass.
- **IDS failed lists are capped:** `max_failed` (default 50) caps the entities listed per
  requirement; use `failed` for the full count.
- **Created models have no openings, doors, windows, MEP, materials or curves.** `ifc_create`
  writes IFC4 walls, slabs, columns and beams with property sets only.
- **Model names are unique per account:** uploading or creating with an existing name returns
  `conflict`; pick another name or delete the old model first.

## Limits — state these honestly

- Upload 10 MB per file (16 MB request body), 100 models per account.
- Geometry passes stop at 90 s or 4,000,000 triangles; clash checks stop at 120 s.
- Clash lists cap at `max_clashes` (default 100, at most 1,000); `total` and `class_pairs` are
  always counted.
- Clash detection tests triangulated tessellation. Curved, open or self-intersecting shells are
  approximated by that mesh. IfcClash was trialled and rejected (it returned no clash for flush
  coplanar wall overlaps); this service uses its own exact mesh test.
- No BCF export, no IDS authoring, no certification of the IFC file against ISO 16739.
- Results are aids, not a certified model check. Report the engine versions, tolerance,
  selectors, units and assumptions with any conclusion.

## Working with the other Hilir apps

You carry the data between servers; none of them call each other.

- **Drawings and takes-off:** `hilir-cad` draws sheets and takes off; use `model_elements` and
  `clash_check` to source GlobalIds and coordinates.
- **Site and maps:** `hilir-mygis` for location, terrain and climate screening.
- **Analysis and simulation:** `hilir-struktur` for structural checks, `hilir-dwsim` for process.

## How the checks are worked out

<https://www.hilir.app/methods/ifc> explains, for people, the geometry, tolerance, clash test,
IDS handling, IFC4 writing conventions and limits behind the results. It is public and needs
no sign-in.

- When someone asks how a check was worked out, where the data comes from, or how far to trust
  it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.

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
  shapes against the URL.
- **Credentials never go in this file or in chat.** The estate key or Access token lives
  only in the client's MCP header/connector configuration.
- **Rename `name` to match the folder** (`hilir-ifc`) when installing it as a skill; do
  not change anything else.
