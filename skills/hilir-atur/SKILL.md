---
name: hilir-atur
description: Use the hilir Atur MCP server (atur.hilir.app) — project planner and schedule record: CPM (dates, float, critical path), DCMA 14-point health, Monte Carlo risk (P50/P80), earned value/S-curve, delay/EOT analysis, look-ahead, BOQ reconciliation, Malaysian calendar, append-only revisions, signed baselines and progress. Use when asked to build or check a schedule, baseline a programme, assess float/health, run P80 risk, report earned value, record weekly progress, analyse a delay or EOT, reconcile a BOQ, clear a test project, or hand someone a Gantt/report PDF.
---

# Atur MCP (planner + schedule record)

**atur plans; 5M Resources supplies data.** atur computes the schedule — CPM, DCMA health, risk,
earned value, delay analysis, look-ahead — holds the Malaysian planning data it needs (working
calendar, approval lead-time ranges), and keeps the auditable record: projects, append-only
revisions, baselines a named human signed off, progress, delays, analyses and an audit. Resources
gives it norms that produce durations, rates, BOQ→WBS rules and parsed P6/MSP files — two tools,
`parse_schedule` and `map_boq_to_wbs`. Contract forms belong to **Hilir Kontrak**; atur records a
clause label and never asserts a clause number. Never re-derive data at atur, and never pretend a
missing data tool exists.

> **`parse_schedule` is live and verified (2026-11-23).** 5M Resources catalog `0.36.0`; all three
> formats (`p6_xml`, `p6_xer`, `msp_xml`) parse and import into atur with zero errors and zero
> warnings, and `p6_xer` solves under CPM. Use it as
> step 1 of the "new project from a planner's file" recipe — no manual fixing of the document.
> Summaries/milestones may omit `duration_days` (accepted, stored 0). `data_date` is required by
> atur and the parser supplies it for all three formats; if a file prints none, atur rejects it
> rather than inventing one. See `docs/RESOURCES-ADDITIONS.md` for the contract.

## Connection

| | |
|---|---|
| MCP endpoint | `POST https://atur.hilir.app/mcp` |
| Discovery | `GET https://atur.hilir.app/.well-known/oauth-protected-resource` |
| Auth | `Authorization: Bearer <credential>` — `x-api-key` accepted identically |
| Credential | hilir Access JWT with `aud = https://atur.hilir.app`, or a person's estate key |
| Scopes | `atur:read` (every read and analysis), `atur:write` (create, import, freeze, progress, delays, analyses) |
| Transport | Streamable HTTP, stateless — no session handshake |
| Documents | `GET /api/projects/:id/gantt.pdf`, `GET /api/projects/:id/report.pdf` (same credential; `schedule_export` builds the URL) |
| Health | `GET https://atur.hilir.app/healthz` — anonymous; `status`, `version`, `tools` (the deployed count) and `toolset_fingerprint`, so you can see what a deployment serves before signing in |

```bash
TOKEN="…"
H=(-H "Authorization: Bearer $TOKEN" -H "accept: application/json, text/event-stream" \
   -H "content-type: application/json")
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' https://atur.hilir.app/mcp
curl -fsS "${H[@]}" -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_capabilities","arguments":{}}}' https://atur.hilir.app/mcp
```

A 401 means missing/expired/wrong audience; a 403 on a write means the credential lacks
`atur:write`. Refresh the credential; never widen a scope to make a call work.

## The loop

```
5M Resources (data)                     atur (plan + record)
───────────────────                     ────────────────────
parse_schedule (P6/XER/MSP) ──────────▶ project_create → schedule_import (preview → apply)
estimate_resources (durations) ────────▶
atur calendar_get / localisation_lookup ─▶ (state weekends, holidays, monsoon, approval ranges)
                                        schedule_cpm
                                        schedule_health  ← the baseline gate
                                        schedule_sra     → contingency, P80
                                        baseline_freeze (sign-off, health gate)
log_actuals ◀──────── calibration_export
                                        progress_ingest (weekly, work-package %)
                                        schedule_diff (format=markdown) → the weekly report
                                        schedule_evm · schedule_lookahead · eot_analyse
```

## Tools (27)

| Tool | Scope | What it does |
|---|---|---|
| `whoami`, `get_capabilities` | — | identity; the exact planner/data boundary and what is not implemented |
| `calendar_get` | read | Malaysian working calendar: state weekend rule, every state's holidays 2026–2038 by confidence with replacement days, monsoon/earthwork windows |
| `localisation_lookup` | read | approval lead-time ranges (DOE, BOMBA, TNB, councils) with basis and `as_of` |
| `project_create`\* | write | create a project; `test: true` marks a throwaway one (the only kind `project_purge` removes) |
| `project_list`, `project_open` | read | projects (archived ones too with `include_archived: true`); a revision's full document + baseline + delays + progress history |
| `project_archive`\* | write | soft delete; revisions survive |
| `project_purge`\* | write | delete a test project and everything stored for it; refuses a project with a frozen baseline, and a real project without `confirm: "<its name>"` |
| `revision_list` | read | history: kind, note, author, data date, task count |
| `schedule_import`\* | write | validate + store a revision; `preview: true` diffs without writing; `validation.ignored_fields` / `mistyped_fields` name anything that was not stored |
| `schedule_diff` | read | structural diff; `format: "markdown"` gives the weekly report; defaults to baseline → latest |
| `schedule_cpm` | read | early/late dates, total/free float, critical path, summary roll-up |
| `schedule_health` | read | DCMA 14 + out-of-sequence, float erosion, WBS completeness; the logic test exempts the open start and finish; `na` with reasons |
| `schedule_sra` | read | seeded Monte Carlo: P10/P50/P80/P90/P95, contingency, criticality, sensitivity |
| `schedule_evm` | read | BAC/PV/EV/AC, SPI/CPI, EAC/ETC/VAC/TCPI, S-curve, cash flow; `pv_basis` says whether PV used planned dates or CPM early dates |
| `schedule_lookahead` | read | 3/6-week look-ahead with open predecessors |
| `boq_reconcile` | read | reconcile a BOQ against the revision: which lines an activity carries, quantity/unit/WBS agreement, uncovered lines and orphan items; `matched_ok + mismatched + unmatched_lines = lines_total` |
| `eot_analyse` | read | window analysis / TIA: days moved per window on the activities the events name, concurrency flagged |
| `baseline_freeze`\* | write | freeze a revision: named sign-off, health gate, reasoned rebaseline |
| `progress_ingest`\* | write | per-task actuals → a new revision, with work-package roll-up; an actual date after the data date is refused |
| `calibration_export` | read | actual man-hours as rows for resources' `log_actuals` |
| `delay_event_add`\* | write | record a delay event; `affected_tasks` must be task ids in the revision, and unknown ones are reported |
| `record_analysis`, `analysis_list` | write / read | bind an analysis result to the revision it ran on |
| `audit_log` | read | the write history — who called which tool, on which project, when; `project_id` narrows it to one project (default: every project the caller owns), `limit` defaults 50, max 200 |
| `schedule_export` | read | returns the URL of the P6/MS-Project Gantt PDF or the schedule-report PDF for a revision — hand a person a link, not a base64 blob. With a frozen baseline the Gantt becomes a tracking chart: BL Start, BL Finish and finish-variance columns plus baseline bars |

## The document — `atur.schedule/1`

```json
{
  "schema": "atur.schedule/1",
  "name": "Pengerang Tank Farm — Phase 2",
  "data_date": "2026-11-22",
  "currency": "MYR",
  "calendar": { "hours_per_day": 8, "weekend": [0, 6], "holidays": ["2026-12-25"],
                "state": "JHR", "source": "atur calendar_get",
                "exclude_windows": [{ "from": "2027-01-01", "to": "2027-01-31", "reason": "NE monsoon" }] },
  "tasks": [
    { "id": "S4000", "name": "Civil", "type": "summary", "duration_days": 0 },
    { "id": "A1020", "name": "Pile caps", "wbs": "4000", "parent": "S4000", "type": "task",
      "duration_days": 12,
      "predecessors": [{ "id": "A1010", "type": "FS", "lag_days": 0 }],
      "constraint": { "type": "SNET", "date": "2027-01-05" },
      "three_point": { "min": 10, "most_likely": 12, "max": 18 },
      "cost": { "budget": 184000 },
      "actual": { "start": "2027-01-06", "finish": null, "pct": 35, "cost": 61000, "manhours": 940 },
      "planned": { "start": "2027-01-05", "finish": "2027-01-20" },
      "boq": { "item": "2.4.1", "unit": "m3", "qty": 340 },
      "source": { "norm_id": "CIV-PILECAP-01", "norm_version": 3 } }
  ],
  "delays": [{ "id": "D1", "name": "Late AFC drawing", "start": "2027-02-01", "end": "2027-02-12",
               "responsible": "employer", "contract_clause": "PAM 2018 cl. 23.1", "affected_tasks": ["A1020"] }]
}
```

Rules that matter:

- `id` stable across revisions; never renumber.
- `duration_days` and `lag_days` are **working days** on the document calendar; negative lags are
  preserved (the health check flags them).
- `parent` is what lets atur roll summary/WBS dates up; `type` is task | milestone | summary.
- Missing values are omitted — an unknown cost is not a free activity.
- `three_point` is required for risk; atur will not invent a range from one duration.
- `actual.manhours` is what `calibration_export` hands back to the norm catalogue.

## Analysis semantics you must repeat to a user

- **CPM**: FS successor starts the next working day after its predecessor (lag 0 = adjacency).
  Total float = LS − ES in working days; free float is computed for FS links only. Float ≤ 0 is
  critical. Constraints are clamps.
- **Health**: DCMA thresholds are 5 % (0 % for leads and negative float), CPLI/BEI ≥ 0.95 — they
  are conventions, not law. `na` means the data is absent, not that the check passed. `extra`
  checks (out-of-sequence, float erosion, WBS completeness) are atur's, not DCMA's. The logic test
  exempts the open start and the open finish, as DCMA does: a clean chain with one start and one
  finish passes; a loose activity that is neither still fails.
- **Risk**: duration-only, activities independent, triangular distribution, seeded. Report the
  count of activities with no three-point estimate; they were treated as certain.
- **EVM**: `na` without budgets; `spi`/`cpi` null when a denominator is zero; EAC = BAC/CPI. PV is
  measured on the baseline's planned dates when one exists, else this revision's; an activity that
  stores none uses its CPM early dates, anchored at the earliest data date in the record. Quote
  `pv_basis` with the number — which dates PV was measured on is part of the answer.
- **EOT**: days moved per window with concurrency flagged. Analysis only — entitlement and clause
  numbers belong to the contract.

## Authority — what an agent may do

| Action | Authority |
|---|---|
| Create a project, import a revision, preview a diff | **Freely** — but preview before every import and show the user |
| Record progress, delay events, analyses | **Freely** — it is the record of what was reported |
| Freeze or supersede a baseline | **Human sign-off required**: `signoff_name` must be a real person who approved it; a rebaseline needs `reason` |
| Override a failed health gate | **Human decision**, with `allow_unhealthy: true` and a `reason`; the override is audited |
| Purge a project | **Only a test project** (`test: true`), or a real one with `confirm: "<its exact name>"`; never one with a frozen baseline — that record is signed |
| Invent a sign-off, a duration, a cost, a float or a clause | **Never** |

## Recipes

**New project from a planner's file**
1. `resources.parse_schedule({ content })` + `atur.calendar_get({ state: "JHR", year: 2027 })` →
   the document and the calendar it should be computed on.
2. `atur.project_create({ name, currency: "MYR" })` — add `test: true` only for a throwaway.
3. `atur.schedule_import({ project_id, schedule, preview: true })` → show validation + diff.
4. `atur.schedule_import({ project_id, schedule })` → revision 1.
5. `atur.schedule_cpm` and `atur.schedule_health` → show dates and the failing checks.
6. `atur.schedule_sra({ iterations: 1000, seed: 42 })` → P80 and contingency.
7. On a human's approval: `atur.baseline_freeze({ project_id, revision: 1, label, signoff_name })`.
   If health fails, fix it or get an explicit override.

**Weekly update**
1. `atur.progress_ingest({ project_id, period_end, data_date, updates: [{ task_id, pct, actual_start, actual_finish, actual_cost, actual_manhours }] })`.
2. `atur.schedule_diff({ project_id, format: "markdown" })` → the weekly report.
3. `atur.schedule_evm({ project_id })` → SPI/CPI, EAC, curve.
4. `atur.schedule_lookahead({ project_id, weeks: 6 })` → ready-to-start versus blocked.
5. `atur.calibration_export({ project_id })` → post the rows to `resources.log_actuals` (actuals:write).

**Delay / EOT**
1. `atur.delay_event_add({ project_id, event: { name, start, end, responsible, contract_clause, affected_tasks } })`.
2. `atur.eot_analyse({ project_id, contract_form: "PAM_2018", method: "window" })`.
3. Report days moved per window and concurrency; say plainly it is analysis, not entitlement.
4. `atur.record_analysis({ project_id, revision, kind: "eot", result, engine: "atur" })` if the
   result must be preserved against that revision.

**Rebaseline**
`atur.baseline_freeze({ project_id, revision, label, signoff_name, reason })` — the reason is
mandatory when a baseline exists; the old one is superseded, never edited.

**Hand a person a PDF**
1. `atur.schedule_export({ project_id, kind: "gantt" })` → a URL on atur.hilir.app.
2. Open it with the caller's own credential — it is **not** a public link, and it 401s without one.
3. `kind: "report"` gives the schedule report instead. Options: `revision` (default latest),
   `links: all|critical|none` (a dense network reads better critical-only), `paper: auto|a3|a2|a4`
   (auto picks A2 above 380 working days), `baseline` and `float` (both default true).
4. The Gantt is the P6/MS Project view: activity table with predecessor and successor columns in
   `A1FS+2` notation, summary brackets, milestone diamonds, progress fill, float bars, elbow logic
   links with arrowheads, a two-tier date axis and a dashed data-date line. The critical path is
   red, other work blue.
5. With an active frozen baseline it is a **tracking** Gantt: `BL Start`, `BL Finish` and `Var`
   (finish variance in working days — red late, green early) join the table, grey baseline bars sit
   under each activity bar, and the title block prints the project-level slip. `baseline: false`
   turns it off.

## Honesty rules and error codes

- Only a human freezes a baseline; if you do not have a person's approval, stop and ask.
- `preview` writes nothing. Report `written: true` and the `revision` number only when they appear.
- A skipped progress line is a finding: report the task id and reason.
- `schedule_health` `na` is not a pass; say which data is missing.
- Calendar data carries confidence: 2026 is **gazetted**, 2027 is **published** (the JPM list, not yet
  gazetted; `subject_to_change` marks moon-sighting dates), 2028–2038 is **estimated**. Replacement
  days carry `replacement_for`. Quote the confidence and the verify note when a date matters.
- Analysis is bound to a revision; quoting it against another revision is a misquote.
- If `audit_log` does not show a write, it did not happen through atur.

Codes: `forbidden` (scope), `not_found`, `schedule_invalid` (validation in the message),
`reason_required`, `health_gate` (fix or override), `nothing_applied`, `no_comparison_base`,
`logic_cycle`, `no_revisions`, `confirm_required` (purge without the project name),
`baseline_exists` (purge of a signed record), `actual_after_data_date` (progress after the data date,
with the field named in `details.issues`).

## What atur does not do

Norm catalogues, cost rates, BOQ→WBS rules and file parsing (5M Resources); contract forms and
clause text (Hilir Kontrak); site constraints (mygis); resource levelling and crew histograms;
correlated risk; weather simulation beyond explicit exclusion windows; legal advice.

## How the figures are worked out

<https://www.hilir.app/methods/atur> explains, for people, the standards or sources, formulas,
flowcharts, defaults and limits behind the results. It is public and needs no sign-in.

- When someone asks how a number was calculated, where the data comes from, or how far to
  trust it, read that page, answer from it, and give them the link.
- Put the link in any report that quotes a result.
- Two points matter in every report. Calculated dates ignore reported progress: finished work is planned again at full length from the data date. CPLI stays close to 1, so it cannot warn of a missed deadline; use negative float.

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
