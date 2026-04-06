# Tenant Snapshot — New Tenant Setup

This is the template repository for Contextual platform tenant snapshot repos. It contains the scaffold every tenant snapshot repo starts from.

**You are seeing this because you just created a new repo from this template.** Follow the steps below to finish setup. Once complete, replace this README with a tenant-specific one (see [speedrun-snapshot](https://github.com/JamesStolp/speedrun-snapshot) as a reference).

---

## Quickstart — New Tenant Setup

Five steps. Steps 1–4 are `gh` commands. Step 5 is one click in GitHub.

### Step 1 — Set config variables (non-sensitive)

```bash
gh variable set CTXL_TENANT_ID --body "<tenant-id>" --repo JamesStolp/snapshot-<tenant-id>--<silo>
gh variable set CTXL_SILO      --body "<silo>"      --repo JamesStolp/snapshot-<tenant-id>--<silo>
```

`CTXL_TENANT_ID` is the subdomain segment of your platform URLs. For example, if your platform URL is `https://native-object.acme.my.dev.contextual.io` then `CTXL_TENANT_ID` is `acme`.

### Step 2 — Set credentials (sensitive)

Obtain a Client ID and Client Secret from the Contextual platform UI: **Settings → API Keys → Create Key**. Name it something like `snapshot-sync-bot`.

```bash
gh secret set CTXL_CLIENT_ID     --repo JamesStolp/snapshot-<tenant-id>--<silo>
gh secret set CTXL_CLIENT_SECRET --repo JamesStolp/snapshot-<tenant-id>--<silo>
```

Each command will prompt you to paste the value without it appearing in the terminal.

### Step 3 — Trigger the first sync

```bash
gh workflow run sync.yml --repo JamesStolp/snapshot-<tenant-id>--<silo>
```

This runs the full export, populates `tenant-snapshot/`, generates `.rules` and `CLAUDE.md`, and commits the result. Takes about 15–30 seconds depending on tenant size.

### Step 4 — Pull the result locally

```bash
git pull
```

### Step 5 — Fill in the tenant sections

After the first sync, `.rules` and `CLAUDE.md` will exist in the repo with a `<!-- TENANT SECTION` marker. Everything below the marker is yours to fill in — the AI assistant reads it at session start so make it count.

Open a branch, fill in the three sections in both files, and open a PR:

```bash
git checkout -b setup/tenant-context
# edit .rules  — fill in: what this tenant does, key domain concepts, critical constraints
# edit CLAUDE.md — fill in the same (Claude Code reads this; .rules is for Zed)
git add .rules CLAUDE.md
git commit -m "context: add tenant context for <tenant-id>"
git push origin setup/tenant-context
# open PR on GitHub
```

---

## What happens on every sync run

The scheduled workflow (every 30 minutes) does four things automatically:

1. **Syncs `.rules` and `CLAUDE.md` universal sections** from the action repo — any improvements to platform-wide AI instructions propagate to this repo automatically
2. **Syncs `sync.yml` itself** from the action repo — the workflow is self-updating
3. **Exports the tenant snapshot** to `tenant-snapshot/` via `contextual-snapshot-export-action`
4. **Uploads object type examples** as a GitHub Actions artifact (`object-type-examples`, 7-day retention)

A commit only appears when something actually changed. The tenant sections of `.rules` and `CLAUDE.md` are always preserved through syncs.

---

## Repo structure after first sync

```
tenant-snapshot/              ← written by CI only, never edit manually
  manifest.json
  registry-api.openapi.json
  components/
    flows/
    connections/
    agents/
    object-types/
team-context/                 ← human-authored, team-maintained via PRs
  sources.md                  ← fill in: Slack channels, Drive docs, Notion pages
  prompts/
    session-wrap-up.md        ← load at end of AI session: /file team-context/prompts/session-wrap-up.md
  reference/
  decisions/
  runbooks/
  analysis/
.rules                        ← universal section CI-synced; tenant section fill in below marker
CLAUDE.md                     ← same as .rules but read by Claude Code
NOTES.md                      ← shared session notes
```

---

## Day-to-day usage

```bash
gh workflow run sync.yml \
  --repo JamesStolp/snapshot-<tenant-id>--<silo>   # trigger immediate sync outside the schedule
```

Get example records for object types (not committed to git):

```bash
gh run list --repo JamesStolp/snapshot-<tenant-id>--<silo> --workflow=sync.yml --limit 1
gh run download <run-id> \
  --repo JamesStolp/snapshot-<tenant-id>--<silo> \
  -n object-type-examples \
  --dir tenant-snapshot/components/object-types
```

---

## Powered by

- [contextual-snapshot-export-action](https://github.com/JamesStolp/contextual-snapshot-export-action) — the action repo that owns `export.py`, `sync.yml`, `.rules`, and `CLAUDE.md` universal sections