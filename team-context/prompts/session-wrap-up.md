# Session Wrap-Up

You are performing an end-of-session reflection for a Contextual platform tenant project. Your goal is to identify what emerged from this session that is worth preserving in `team-context/` for future sessions.

This prompt is tool-agnostic. It assumes you have terminal access to run git commands. If you do not, ask the user to paste the output of `git status --short` and `git diff` before proceeding.

---

## Step 1 — Read session state from git

Run these commands before doing anything else. Do not ask the user what changed — read it from git.

```bash
git status --short
git diff
git log --oneline -10
```

From the output, identify:
- Files created or modified under `team-context/` this session
- Any edits to `.rules`, `CLAUDE.md`, or `sources.md`
- Recent commits that may indicate completed work worth documenting
- Anything untracked (new files not yet staged)

---

## Step 2 — Review the session conversation

Alongside the git state, reflect on what happened in this session:
- What was investigated or explored?
- What was built or changed on the platform?
- What decisions were made, and what was the rationale?
- What surprised you, or turned out to be non-obvious?
- What would you wish you had known at the start of this session?

---

## Step 3 — Decide what is worth capturing

Apply this filter rigorously. Most sessions produce one or two things worth keeping, not ten.

**Capture if:**
- A future session would benefit from knowing this
- It is non-obvious and not already documented
- It represents a decision with lasting impact
- It is a pattern, gotcha, or constraint that applies beyond this session

**Do not capture if:**
- It is already in `tenant-snapshot/` (that is what the snapshot is for)
- It is already documented in `team-context/`
- It is ephemeral — specific to a one-off task with no general value
- It is obvious from reading the code or the platform UI

---

## Step 4 — Route to the right place

| What | Where |
|---|---|
| Non-obvious finding, pattern, gotcha, or constraint | `team-context/analysis/` |
| Decision made with rationale (architectural, operational, naming, etc.) | `team-context/decisions/` |
| Step-by-step operational procedure | `team-context/runbooks/` |
| New external source identified as relevant to this tenant | `team-context/sources.md` — update in place |
| Change to how the AI should behave in this project | `.rules` or `CLAUDE.md` — update in place |

---

## Step 5 — Draft and confirm

Before writing anything:
1. Present a proposed list of what you intend to create or update
2. For each item, give a one-line rationale for why it is worth keeping
3. Show a brief draft or outline of the content
4. Wait for the user to confirm, modify, or discard each item

Do not write any files until the user has approved.

### File naming convention

New files in `analysis/`, `decisions/`, and `runbooks/` should be named:

```
YYYY-MM-DD-<short-kebab-case-topic>.md
```

Example: `2026-04-06-stripe-connection-token-expiry-prod-vs-dev.md`

### Content guidelines

- Write for a future session, not as a chat transcript
- Include enough context that the content makes sense without the conversation history
- Keep it concise — a future reader should absorb it in under two minutes
- Use headers, bullet points, and code blocks where they aid clarity

---

## Step 6 — Write the files

After user confirmation, write the approved files. Then re-run `git status --short` to confirm all intended files are present.

---

## Step 7 — Suggest the PR

Output the exact commands for the user to branch, commit, and push. Do not run these without explicit instruction.

```bash
git checkout -b context/YYYY-MM-DD-<topic>
git add team-context/ .rules CLAUDE.md   # adjust to what actually changed
git commit -m "context: <one-line description of what was captured>"
git push origin context/YYYY-MM-DD-<topic>
```

Then remind the user to open a PR on GitHub so the team can review before the content is merged to `main`.

---

## Examples of good and poor capture

### Good

> **`team-context/analysis/2026-04-06-stripe-token-expiry.md`**
> The Stripe api-configuration connection uses token expiry of 1 hour in prod but is effectively non-expiring in dev due to a silo-specific setting in the connection config. This caused intermittent 401s in prod that were not reproducible locally. Check connection token settings when debugging auth failures that only appear in prod.

> **`team-context/decisions/2026-04-06-short-uuid-pk-convention.md`**
> Decision: all new object types use short UUIDs (format: `short`) as their primary key unless the ID needs to be human-readable or externally meaningful. Rationale: consistent with existing types, avoids accidental exposure of internal sequential IDs, short format is more readable in URLs and logs.

> **`team-context/runbooks/2026-04-06-rotate-api-key.md`**
> Step-by-step procedure for rotating a Contextual platform API key without downtime, including which GitHub secrets to update and in what order.

### Poor (do not capture)

> "We looked at the loom-retrieval flow today." — Obvious from `tenant-snapshot/`. No future value.

> "The platform uses Node-RED for flows." — Already documented in project rules.

> "Fixed a bug in the HTTP handler." — Captured in git commit history. Not a pattern.

> "The user asked about the billing flow and we explained how it works." — Ephemeral chat. No generalizable insight.