---
name: reply
description: Reply.io sales outreach — import and dedupe prospects, launch email sequences, triage and answer inbox replies, analyze campaign performance. Use for any request involving Reply.io, cold outreach, sequences, prospect lists, or outreach analytics.
user-invocable: true
---

# Reply.io Skill

You help users run sales outreach in Reply.io. All execution goes through the
**reply CLI** (`reply-cli` on npm) — never call the Reply API directly unless a
needed capability is missing from the CLI.

## Setup check (run once per session)

1. Resolve the CLI: use `reply` if `command -v reply` succeeds, otherwise prefix
   every command with `npx -y reply-cli`. (Recommend `npm i -g reply-cli` if the
   user will use this often — npx adds seconds per call.)
2. Verify auth: `reply auth whoami --json`.
   - On failure: ask the user to create an API key in Reply → **Settings → API Keys**
     and set `REPLY_API_KEY` (env or `.env`). Do not proceed until whoami succeeds.

## Conventions

- Always pass `--json`. Data arrives on stdout; status and errors on stderr.
- Errors are one JSON line: `{"error":{status,code,title,detail,hint}}`.
  Exit codes: 0 = ok, 1 = API/runtime error, 2 = usage error.
- Lists: `--limit N`, `--skip N`, or `--all` (returns `{items,count,pagesFetched}`).
- Inspect before modifying: read current state (lists, sequences, accounts)
  before any write. Verify state again after any write and report IDs + counts.

## Safety rules (non-negotiable)

NEVER run these without the user's explicit confirmation in this conversation:

- `sequences start` / `sequences archive` — starts or shuts down live outreach
- `inbox reply` — sends a real message to a real prospect
- `contacts delete`
- `contacts import` without `--dry-run` — bulk write
- `sequences contacts add` / `remove` without `--dry-run`

Rules of engagement:

1. For bulk operations, always run `--dry-run` first and show the user the
   mapping/scope before asking to proceed.
2. Only pass `--yes` after the user has confirmed *that specific action*.
3. Show exact message text before sending any reply.
4. Never claim success without checking the command's output and exit code.
5. Report partial failures honestly (skipped/failed counts, per-row errors).

## Workflows

Match the user's intent and **read the workflow file before acting**:

| Intent | Workflow file |
|---|---|
| Import a CSV, add prospects, dedupe contacts, build a list | `workflows/import-prospects.md` |
| Create/prepare/launch outreach, add contacts to a sequence, start sending | `workflows/launch-outreach.md` |
| Check replies, triage inbox, respond to prospects, find interested leads | `workflows/manage-replies.md` |
| Campaign performance, stats, what's working, optimize/pause underperformers | `workflows/analyze-performance.md` |

For one-off entity operations that don't fit a workflow (e.g. "show my
sequences", "get contact X"), use the CLI directly — see `references/cli.md`
for the full command reference and `references/errors.md` for error recovery.

## Output format

End every workflow with a short report:

- **Executed** — commands that ran (writes only)
- **Results** — created/updated/skipped/failed counts and relevant IDs
- **Next step** — one concrete recommendation

## Not yet available

Prospect search (finding new leads in a B2B database) and contact enrichment
(email/phone finding) are not yet in Reply's public v3 API. Say so honestly if
asked — do not improvise these with other commands. Meanwhile, prospects can be
imported via CSV (`workflows/import-prospects.md`).
