# Launch outreach

Goal: get a sequence ready and start sending to a chosen set of contacts —
with every precondition checked and explicit confirmation before anything goes
live.

## Steps

1. **Verify sending is possible:**
   ```bash
   reply email-accounts check
   ```
   `NO_ACCOUNTS` (exit 1) → stop. The user must connect an email account in
   Reply → Settings → Email Accounts. Do not continue.

2. **Pick the sequence.** `reply sequences list --json` and discuss with the
   user: reuse an existing sequence or create a new one.
   - New sequence, simple: `reply sequences create --name "<name>" --json`
   - New sequence with steps (subject/body written with the user):
     ```bash
     echo '{"name":"<name>","emailAccounts":[<accountId>],"scheduleId":<id>,
       "steps":[{"type":"email","delayInMinutes":0,
                 "variants":[{"subject":"...","message":"<html>"}]}]}' \
       | reply sequences create --json
     ```
     Schedules: `reply schedules list --json`. Email account IDs come from step 1.
   - **Honest gap:** complex step editing (A/B variants on existing sequences,
     LinkedIn steps) is best done in the Reply app. Say so and hand off rather
     than guessing.

3. **Check the sequence is complete:** `reply sequences get <id> --json` —
   it needs ≥1 step and ≥1 email account before starting. Fix or hand off if not.

4. **Choose contacts** (IDs or emails): from a list
   (`reply contacts search --list <id> --all --json`), a fresh import, or given
   directly. Check for prospects already in sequences if the user cares:
   `reply contacts statuses <id|email> --json`.

5. **Dry-run the enrollment and show scope:**
   ```bash
   reply sequences contacts add <seqId> --contacts <ids-or-emails> --dry-run --json
   ```

6. **CONFIRM enrollment**, then run with `--yes`. Report `added` vs
   `notProcessed` (with reasons: already in sequence, opted out, invalid email).

7. **Final gate — starting the sequence.** Summarize: sequence name/ID, number
   of active contacts, sending account(s), schedule. Then ask verbatim-style:
   *"Start sequence <name> and begin sending to N contacts?"*
   Only after explicit yes:
   ```bash
   reply sequences start <seqId> --yes --json
   ```

8. **Verify:** `reply sequences get <seqId> --json` → `status` must be
   `"active"`. If the start failed (400: no contacts / no email account),
   report the reason and fix.

## Report

Sequence ID/name/status, contacts added (and skipped with reasons), sending
account, schedule. **Next step:** check replies in a few days
(`workflows/manage-replies.md`) or watch stats
(`workflows/analyze-performance.md`).
