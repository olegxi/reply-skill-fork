# Import prospects

Goal: get contacts from a CSV (or pasted data) into Reply.io, deduplicated,
optionally organized into a list — ready for outreach.

## Steps

1. **Locate the input.** If the user pasted rows instead of a file, write them
   to a temp CSV with a header row first.

2. **Dry-run to inspect the mapping** (zero API calls):
   ```bash
   reply contacts import <file.csv> --dry-run --json
   ```
   Check `payload.mapping` (auto-mapped columns), `payload.unmappedColumns`,
   `payload.sampleItems`, and `affected` (row count).
   - If important columns are unmapped, fix with
     `--mapping '{"field":"CSV Header"}'` (fields: email, firstName, lastName,
     company, title, phone, city, state, country, industry, linkedInUrl, notes…)
     and re-run the dry-run.

3. **Decide dedupe + destination with the user:**
   - `--skip-existing` (default recommendation — never clobbers data) or
     `--overwrite` (updates fields of existing contacts).
   - Target list: `reply lists list --json` to check for an existing one;
     create with `reply lists create --name "<name>" --json` if wanted.
     Pass `--list <id>` on the import.
   - Optionally `--sequence <id>` to enroll on import (only if the user asked).

4. **Show the plan and CONFIRM**: file, row count, mapping, dedupe mode,
   target list. Wait for explicit approval.

5. **Import:**
   ```bash
   reply contacts import <file.csv> --list <id> --skip-existing --yes --json
   ```

6. **Verify and report:** the output has `added/updated/skipped/failed` and
   per-row `failures`. Cross-check membership:
   ```bash
   reply contacts search --list <id> --all --json | jq '.count'
   ```

## Report

Created / updated / skipped / failed counts, list ID and name, failure reasons
(first few rows). **Next step:** usually `workflows/launch-outreach.md` — offer
to add these contacts to a sequence.
