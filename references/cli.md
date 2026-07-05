# reply CLI reference (for agents)

Install: `npm i -g reply-cli` · No install: `npx -y reply-cli <cmd>` · Node 20+.
Auth: `REPLY_API_KEY` env / `.env` / `--api-key`. Verify: `reply auth whoami --json`.

Global flags: `--json` (compact, use always), `--pretty`, `--api-key <key>`.
List flags: `--limit <n>` (default 25, max 1000), `--skip <n>`, `--all`.
Write flags: `--yes` (skip confirm — required in non-TTY), `--dry-run` (bulk cmds).

## Output contract

- stdout = data only; stderr = status/errors. Exit: 0 ok, 1 API error, 2 usage.
- List envelope: `{"items":[…],"hasMore":bool}`. With `--all`:
  `{"items":[…],"count":N,"pagesFetched":P}`.
  Exceptions (bare arrays): `schedules list`, `inbox categories list`,
  `sequences stats` (all-sequences form).
- Errors (`--json`): one stderr line `{"error":{status,code,title,detail,hint}}`.
- Dry-run: `{"dryRun":true,"action":…,"method":…,"path":…,"payload":…,"affected":N}`,
  exit 0, zero API calls.

## Commands

```
auth whoami

contacts list
contacts get <id|email>
contacts create --email <e> [--first-name --last-name --company --title --phone
                 --linkedin --city --state --country --industry --notes
                 --custom "Key=Val,Key2=Val2"]
contacts update <id|email> [same field flags; --custom matches by field name]
contacts delete <id|email> --yes
contacts search [--term <text>] [--list <id>] [--sequence <id>]
                [--rule property=condition:value ...]        # repeatable
contacts statuses <id|email>          # opt-out, call/meeting, per-sequence state
contacts import <file.csv> [--mapping '{"field":"CSV Header"}'] [--list <id>]
                [--sequence <id>] [--skip-existing | --overwrite]
                [--detect-timezone] [--dry-run] [--yes]

lists list [--search <name>]
lists get <id>
lists create --name <name> [--shared]
lists add-contacts <id> --contacts <ids-or-emails> [--dry-run] [--yes]

sequences list [--status new|active|paused] [--name <text>] [--archived]
sequences get <id>                    # includes settings, accounts, steps
sequences create [--name <n>]         # or full JSON config on stdin
sequences update <id>                 # JSON patch on stdin
sequences start <id> --yes            # CONFIRMATION GATE
sequences pause <id>                  # reversible, no gate
sequences archive <id> --yes          # CONFIRMATION GATE
sequences stats [<id>] [--preset lastWeek|lastMonth|lastYear|allTime]
                [--from <iso> --to <iso>] [--top]
    # no <id> = all sequences (bare array; preset limited to lastWeek|lastMonth,
    # from/to span ≤ 31 days). --top = top 5 by reply rate.
sequences contacts list <seqId>
sequences contacts add <seqId> --contacts <ids-or-emails>
                [--remove-from-existing] [--dry-run] [--yes]
sequences contacts remove <seqId> --contacts <ids-or-emails> [--yes]

inbox threads list [--unread] [--category <id>] [--sequence <id>]
                   [--search <text>] [--source inbox|sent|unread|aiDraft]
                   [--meeting-intent]
inbox threads get <id> [--messages]
inbox reply <threadId> (--body <text> | --body-file <path>)
                [--cc a@b.com,…] [--bcc …] [--apply-signature] --yes   # GATE
inbox categories list                 # bare array, has unreadThreadsCount
inbox categories assign <threadId> (--category <id> | --clear)

reports emails [--preset …] [--from --to] [--sequence <id>...]
reports sequences [--preset lastWeek|lastMonth] [--top]   # alias of sequences stats

email-accounts list [--my]
email-accounts check    # prints ACCOUNTS_FOUND:<n> + JSON, or NO_ACCOUNTS (exit 1)

schedules list
schedules get <id>
```

## Useful field notes

- Sequence `status`: `new` | `active` | `paused` (+ `isArchived` bool);
  `health`: `healthy` | `stalled` | `degraded` | `blocked`.
- `contacts statuses` → `statusInSequence`: active, paused, finished, inactive,
  invalidEmail, outOfOffice, contacted, opened, clicked, autoReplied, bounced, replied.
- `--contacts` accepts numeric IDs and/or emails (emails cost one lookup each —
  prefer IDs for large batches).
- Import auto-maps common headers (Email/Email Address, First/Last Name,
  Company, Title, Phone, LinkedIn, City, State, Country, Industry, Notes).
  Unmapped columns are ignored and listed in the dry-run.
