# team-context/

Human-authored context for AI-assisted sessions on this tenant. Everything here is team-maintained and updated via PRs — it is the interpretive layer on top of the machine-generated `tenant-snapshot/`.

---

## Structure

| Path | Purpose |
|---|---|
| `sources.md` | Map of external context sources (Slack, Drive, Notion, etc.) — tells AI assistants where to look beyond this repo |
| `reference/` | Specs, API docs, product briefs, external links |
| `decisions/` | Architectural and operational decision records |
| `runbooks/` | Step-by-step operational procedures |
| `analysis/` | Durable AI-assisted findings and insights worth preserving across sessions |

---

## How to use it

At the start of an AI session, the assistant should read `sources.md` to understand what external context is available, then pull in whichever subdirectory content is relevant to the task at hand.

Add files here via PRs. If an insight from a session is worth preserving, commit it to `analysis/`. If a new decision is made, add a record to `decisions/`. Treat this folder as a living knowledge base, not an archive.

## What belongs here vs `tenant-snapshot/`

| | `tenant-snapshot/` | `team-context/` |
|---|---|---|
| Written by | CI (automated) | Team (humans) |
| Updated via | Scheduled sync | PRs |
| Content | Live platform state | Curated team knowledge |
| Examples | Flow code, connections, schemas | Runbooks, decisions, analysis |