# Manage replies

Goal: triage the inbox, surface the conversations that matter (interested
prospects first), and send user-approved replies.

## Steps

1. **Get the lay of the land:**
   ```bash
   reply inbox categories list --json     # includes unread counts per category
   reply inbox threads list --unread --json
   ```
   Useful filters: `--category <id>` (category IDs from the first call — e.g.
   "Interested"), `--sequence <id>`, `--search <text>`, `--meeting-intent`.

2. **Summarize for the user:** group threads by category / meeting intent;
   lead with interested + meeting-intent threads. Show contact, company,
   subject, last activity.

3. **Open a conversation the user picks:**
   ```bash
   reply inbox threads get <id> --messages --json
   ```
   Present the exchange compactly (who said what, when). Note the thread's
   `channel` — replies go out on the same channel (email or LinkedIn).

4. **Draft the reply with the user.** Propose a draft grounded in the thread
   context; iterate until they're happy. Show the FINAL exact text.

5. **CONFIRM sending** ("Send this to <contact>?"), then:
   ```bash
   reply inbox reply <threadId> --body-file <tmpfile> --yes --json
   ```
   (Write the approved text to a temp file — avoids shell-quoting bugs.
   `--apply-signature` appends the account's signature on email threads.)
   Exit 0 + returned message = sent. Report it.

6. **Categorize the thread** so the pipeline stays clean:
   ```bash
   reply inbox categories assign <threadId> --category <id>
   ```
   Suggest the right category (Interested / Not interested / Not now / Do not
   contact) based on the exchange; confirm if ambiguous.

7. **Loop** through remaining threads as the user wants.

## Report

Threads reviewed, replies sent (thread IDs + recipients), categories assigned,
threads still needing attention. **Next step:** for interested prospects with
no meeting yet, suggest a follow-up date; for "not interested", offer
`reply sequences contacts remove` to stop further touches.
