---
name: backfill-daily-note
description: "Lightweight cleanup and archiving pass for a daily note. Use when: backfilling archived notes, cleaning up old daily notes, running note hygiene on a past date. Triggers: backfill note, backfill daily note, cleanup note, archive note, note hygiene, process old note, backfill."
---

# Backfill Daily Note

Runs the four lightweight hygiene steps from `evening-wrapup` against a single daily note — no priority planning, no calendar sync, no tomorrow's note. Designed for archived or past-date notes.

## Prerequisites

- Target note must exist (either `~/notes/afe-notes/daily_notes/YYYY-MM-DD.md` or an archived path)
- `account_notes_extractor.py` available at `~/notes/afe-note-generator/scripts/daily_operations/`

## Workflow

### Step 1: Identify Target Note

If the user provides a date or file path, use that. If not, ask:

```
Which note should I backfill? (provide a date YYYY-MM-DD or full file path)
```

Resolve to an absolute path. If the file does not exist, stop and report — do not create it.

### Step 2: Note Cleanup

Read the target note. Remove empty boilerplate sections — defined as a section heading whose entire content is only a placeholder comment or italicized stub with no real content:

- `## 🔧 Product Gaps & Account Gaps` — remove if body is only the italic placeholder line
- `## 📚 Ongoing Enablement` — remove if body is only the italic placeholder line
- Any other section whose sole content matches `*[... agent will provide ...]*` patterns

Keep any section that has real content, even if partially filled.

Write the cleaned note back.

### Step 3: Account Notes Archiving

Run the account notes extractor using the `--note-path` flag so it processes the target note directly rather than today's note:

```bash
python3 /Users/jbennett/notes/afe-note-generator/scripts/daily_operations/account_notes_extractor.py \
  --note-path <ABSOLUTE_PATH_TO_TARGET_NOTE>
```

The date is auto-inferred from the filename (`YYYY-MM-DD.md`). This discovers new accounts from meeting headers, updates metadata, and archives account-specific notes into the appropriate account archive files.

**If the script exits non-zero**, report the error and continue to Step 4 — do not abort the full run.

### Step 4: SFDC Hygiene Check

Trigger the `sfdc-hygiene` skill scoped to the accounts mentioned in the target note.

- If any Use Cases are missing team membership, surface them for the user to action
- If validation tasks were noted in the target note's meetings, update `validation_submitted` in `~/notes/afe-notes/accounts_index.json` for the corresponding Use Cases
- Then run: `python3 /Users/jbennett/notes/afe-note-generator/scripts/account_management/update_account_archives.py`

### Step 5: Markdown Lint Check

Check the target note for common markdown lint issues:

- Trailing spaces
- Missing blank lines around headings
- Unclosed HTML comments
- Broken checklist syntax (`- []` instead of `- [ ]`)

Report any issues found. If the note is clean, confirm with ✅.

**⚠️ STOP**: Present a summary of all steps before finishing.

## Stopping Points

- ✋ Step 1: File not found — stop and report
- ✋ Step 5: Final summary presented for user review

## Output

```
Backfill complete — YYYY-MM-DD
══════════════════════════════
✅ Step 2: Note cleanup — [N sections removed / "no changes needed"]
✅ Step 3: Account archiving — [accounts discovered/updated]
✅ Step 4: SFDC hygiene — [issues found or "all clear"]
✅ Step 5: Lint — [issues found or "clean"]
```
