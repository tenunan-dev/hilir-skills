# AGENTS.md — `hilir-skills`

Single source of truth for any AI coding agent working on **`hilir-skills`** — the
canonical aggregator of Hilir app skills (15 apps; landing, access and Market
Intel/WoodMac are out of scope). Every skill is named `hilir-<app>`, with no `-mcp` ending. Each `skills/<name>/SKILL.md` here is byte-identical
to the mirror in its app repo (`skills/<name>/SKILL.md` there). Fix skills here first,
re-copy to the app repo, verify with `sha256sum`, then commit both sides. See README
"Syncing" and Rules for contributors.

## Standing GitHub & Deployment Policy
- **No GitHub CI or deployments:** Do not configure or run anything on GitHub Actions (no CI, tests, builds, scheduled jobs, releases, or deployments).
- **GitHub is code & docs storage only:** Run all builds, tests, verification checks, and deployments directly from the Mini PC.
