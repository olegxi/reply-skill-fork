# Analyze performance

Goal: honest read on how outreach is performing, what's underperforming, and
one or two high-impact changes. Read-only — until the user approves a change.

## Steps

1. **Account-level overview:**
   ```bash
   reply reports emails --preset lastMonth --json
   ```
   (Presets: lastWeek | lastMonth | lastYear | allTime; or `--from/--to`.)

2. **Per-sequence breakdown:**
   ```bash
   reply sequences stats --json                 # all sequences, last week
   reply sequences stats --preset lastMonth --json
   reply sequences stats <id> --preset allTime --json   # deep-dive one sequence
   ```
   Note: the all-sequences endpoint only supports lastWeek/lastMonth or a
   from/to span of ≤ 31 days.

3. **Analyze.** Benchmarks to anchor on (cold email): delivered ≥ 95%,
   opened 40–60%, replied 2–8%, interested ≈ 10–30% of replies.
   Look for:
   - **Deliverability problems**: bouncedPercentage > 3% or deliveredPercentage
     < 95% → list quality or sending-account health issue. Check
     `reply email-accounts list --json` (connectionStatus, dailyLimit).
   - **Copy problems**: healthy delivery + opens but repliedPercentage < 1%.
   - **Targeting problems**: replies but ~zero interested.
   - **Stalled sequences**: `reply sequences list --json` → `health` of
     `stalled`/`degraded`/`blocked` needs attention regardless of stats.
   Compare sequences to each other, not just to benchmarks. Don't present
   correlation as causation — with low volume (< ~100 delivered), say the
   sample is too small to conclude anything.

4. **Recommend 1–2 concrete actions**, e.g.: pause the worst performer, rewrite
   the opener of sequence X modeled on better-performing Y, clean bounced
   contacts from a list, spread volume across another sending account.

5. **Only on explicit confirmation**, execute changes:
   ```bash
   reply sequences pause <id> --json        # pausing is reversible
   reply sequences contacts remove <id> --contacts <ids> --yes --json
   ```
   Never start/archive anything in this workflow without the same confirmation
   gating as `workflows/launch-outreach.md`.

## Report

Table: sequence / delivered / opened% / replied% / interested / meetings.
Diagnosis in one or two sentences per problem sequence. Actions taken (if any)
with IDs. **Next step:** the single highest-impact recommendation.
