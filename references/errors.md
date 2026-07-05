# Error handling & recovery

Every CLI error is one stderr JSON line (with `--json`):
`{"error":{"status":<http>,"code":"<slug>","title":…,"detail":…,"hint":…}}`
`code` is a slug like `contact.notFound`, `sequence.archived`.

| Status | Meaning | What to do |
|---|---|---|
| 400 (validation) | Bad body/params; `detail` says what | Fix the flag/payload and retry once. If it persists, show the user the detail. |
| 401 | Bad/missing API key | Re-run setup check: ask user to fix `REPLY_API_KEY`, verify with `auth whoami`. |
| 403 | Key lacks a scope, or plan limitation | Tell the user which operation was denied; they may need a new API key with more scopes (Reply → Settings → API Keys) or a plan change. Don't retry. |
| 404 | Resource gone/wrong ID | Re-list the entity (`… list --json`) and re-resolve the ID. Don't invent IDs. |
| 409 | Conflict (e.g. `sequence.archived`) | Explain the state conflict; ask the user how to proceed. |
| 429 | Rate limit (100/min, 3000/hr) | The CLI already retried honoring Retry-After. If it still failed: wait ~60s, then retry once. For `--all` sweeps over huge data, warn about duration. |
| 5xx / network | Transient | CLI retried 3×. Wait a minute, retry once. If persistent, report Reply API may be down. |

## Partial failures (exit 0 or 1 with mixed results)

- `contacts import` → `{added, updated, skipped, failed, failures[]}` — report
  all four numbers and the first failure reasons. `skipped` + `--skip-existing`
  usually means duplicates, which is expected, not an error.
- `sequences contacts add` → `added[]` + `notProcessed{}` with per-contact
  reasons (contactAlreadyInSequence, contactNotFound, forbidden,
  contactLimitExceeded). Explain each skipped contact.
- `lists add-contacts` → failure dict keyed by contact ID; absent = success.

Never summarize a partial failure as full success. State: N succeeded,
M failed, and why.

## Required scopes by workflow (v3 API keys are scoped)

| Workflow | Scopes used |
|---|---|
| import-prospects | contacts:read, contacts:write, contacts:operate |
| launch-outreach | sequences:read/write/operate, contacts:read, channels:read |
| manage-replies | inbox:read, inbox:operate |
| analyze-performance | reporting:read, sequences:read, channels:read |

A 403 mid-workflow usually means the key is missing one of these.
