---
name: sync-notes-to-drive
description: "Sync and migrate account engagement notes to the DE Acquisitions Specialists shared Google Drive. Source can be a local markdown file, a Google Doc URL, or a folder. Handles both initial migration (new docs) and incremental updates (new sections only). Idempotent — safe to run repeatedly. Use when: sync notes, sync notes to drive, sync from google doc, sync my doc, update drive doc, push new meeting notes, sync changes, sync account notes, migrate notes, migrate to drive, add meeting note to drive, move notes to google drive, update meeting notes in drive, sync since last migration. Replaces migrate-to-drive for all use cases."
---

# Sync Notes to Drive

Shared Drive: `0AKp7hPfb0B8ZUk9PVA`
Region folders: CentralExp, CommAcqEast, CommAcqWest, EntAcqCentral, EntAcqEast, EntAcqWest, LATAM, MajorsAcq, NortheastExp

---

## Modes

| Mode | Source | Behavior |
|------|--------|----------|
| **Local file** | File path | Diff all `## YYYY-MM-DD` sections; append new ones |
| **Google Doc** | Google Doc URL or doc ID | Read source doc, diff date sections, append new ones |
| **Single section** | File path + date, Doc URL + date, or pasted block | Check that one date only |
| **Batch** | Folder path | Loop silently per-account; print summary at end |

---

## Workflow

### Step 1: Identify Mode + Account Name

- **File path** → read file; name from `# Heading` at top, or filename (underscores → spaces, title case)
- **Google Doc URL / doc ID** (e.g. `https://docs.google.com/document/d/{id}/edit` or just the ID) → Google Doc mode; extract doc_id with `re.search(r'/d/([a-zA-Z0-9_-]+)', url).group(1)` or use ID directly; `read_document(doc_id)` → name from doc title or first `# Heading` line or `**Salesforce Account**:` in content
- **File path + date** (e.g. "sync 2026-06-11 from starrez.md") → single-section mode
- **Google Doc URL + date** → single-section from Google Doc source
- **Pasted `## YYYY-MM-DD` block** → single-section; name from `**Salesforce Account**:` line or ask
- **Folder path** → batch mode; list `.md` files and account names, ask to confirm before running

**⚠️ STOP**: Confirm account name (and target date if single-section mode).

---

### Step 2: Find Drive Doc

```
search_drive(query="{ACCOUNT_NAME}")
```

Filter results to docs inside the shared drive (parent `0AKp7hPfb0B8ZUk9PVA` or a known region folder).

- **One match** → proceed to Step 3
- **Multiple matches** → show list, ask user to select
- **No match** → proceed to Step 4 (create new doc)

---

### Step 3: Diff and Append

Run this Python to detect new sections and transform them:

```python
import re

def extract_date_keys(text):
    """Return set of YYYY-MM-DD strings from either markdown (## YYYY-MM-DD)
    or Google Doc plain text (YYYY-MM-DD at line start — read_document strips ## markers)."""
    return set(re.findall(r'^(?:## )?(\d{4}-\d{2}-\d{2})\b', text, re.MULTILINE))

def extract_sections_by_date(text):
    """For local markdown files: split on ## YYYY-MM-DD. Returns {date: section_text}."""
    parts = re.split(r'(?=^## \d{4}-\d{2}-\d{2})', text, flags=re.MULTILINE)
    result = {}
    for part in parts:
        m = re.match(r'^## (\d{4}-\d{2}-\d{2})', part)
        if m:
            result[m.group(1)] = part.strip()
    return result

def extract_sections_from_doc(text):
    """For Google Doc sources (read_document returns plain text, no ## markers).
    Splits on YYYY-MM-DD at line start; reconstructs ## prefix for markdown output."""
    parts = re.split(r'(?=^\d{4}-\d{2}-\d{2}\b)', text, flags=re.MULTILINE)
    result = {}
    for part in parts:
        m = re.match(r'^(\d{4}-\d{2}-\d{2})', part)
        if m:
            result[m.group(1)] = '## ' + part.strip()  # restore ## prefix
    return result

def transform_section(s):
    s = re.sub(r'\n+### Suggested Focus Time Blocks.*?(?=\n## |\Z)', '', s, flags=re.DOTALL)
    s = re.sub(r'<!-- .*?-->', '', s)
    for h in ['Meetings & Discussions', 'Customer Email Communications', 'Internal Email Communications']:
        s = re.sub(r'\n### ' + re.escape(h) + r'\n', '\n', s)
    s = re.sub(r'(## \d{4}-\d{2}-\d{2})\n+#### (.+)', r'\1 \2', s)
    s = re.sub(r'\n{3,}', '\n\n', s)
    return s.strip()
```

Steps:
1. `read_document(dest_doc_id)` → get current destination Drive doc text
2. `drive_dates = extract_date_keys(drive_text)`  *(works for both markdown and plain-text Drive docs)*
3. Get source sections — **branch on source type**:
   - Local file: `source_sections = extract_sections_by_date(local_text)`
   - Google Doc: `read_document(source_doc_id)` → `source_sections = extract_sections_from_doc(source_text)`
   - Single section (pasted): `source_sections = {date: pasted_block}`
4. `new_dates = sorted(source_sections.keys() - drive_dates)`
5. If `new_dates` is empty → report "Already up to date — nothing to sync." and stop
6. Transform each new section: `content = '\n\n'.join(transform_section(local_sections[d]) for d in new_dates)`
7. **⚠️ STOP**: Show preview — "Will add **N section(s)**: `{date_list}`. Proceed?" *(skip this stop in batch mode)*
8. `append_to_document(doc_id, content)`
9. Report: "Added **N section(s)** to **[Doc Name]** (`{date_list}`)"

---

### Step 4: Create New Doc (no existing Drive doc)

Use this path when no Drive doc is found. No accounts_index needed.

**4a. Resolve region + use cases via Snowhouse** (or ask user if unavailable):

```sql
SELECT
    ACCOUNT_NAME,
    USE_CASE_NAME,
    USE_CASE_NUMBER,
    USE_CASE_STATUS,
    USE_CASE_ID,
    SUB_REGION_NAME,
    'https://snowforce.lightning.force.com/lightning/r/Use_Case__c/' || USE_CASE_ID || '/view' AS SFDC_LINK
FROM MDM.MDM_INTERFACES.DIM_USE_CASE
WHERE ACCOUNT_NAME ILIKE '%{ACCOUNT_NAME}%'
  AND ARRAY_CONTAINS('{USER_NAME}'::VARIANT, USE_CASE_TEAM_NAME_LIST)
ORDER BY USE_CASE_STATUS
```

- If caller's Salesforce name is unknown: ask "What is your display name in Salesforce (e.g. Jon Bennett)?"
- Map `SUB_REGION_NAME` to the Drive region folder. If ambiguous, ask user.
- Leave use cases section empty if no Snowhouse results.

**⚠️ STOP**: Confirm region folder and use cases before creating.

**4b. Build and create doc:**

```markdown
# {ACCOUNT_NAME}

**Salesforce Account**: {SFDC_LINK_OR_LINK_NOT_AVAILABLE}

**Region**: {REGION_FOLDER}

**Use Cases**:

- **{USE_CASE_NAME}** ({USE_CASE_STATUS}) — [{USE_CASE_NUMBER}]({SFDC_LINK})

---

{TRANSFORMED_CONTENT}
```

- `create_document(title=ACCOUNT_NAME, content=full_content)`
- `move_file(file_id, region_folder_id)`
- Remind user: rename "Tab 1" → "Meeting Notes" in the Google Doc UI (not supported via API).

---

### Batch Mode Detail

1. List all `.md` files in folder with inferred account names
2. **⚠️ STOP**: Confirm to proceed (show list)
3. **Sync phase** — for each file, silently:
   - Step 2: search for Drive doc
   - If found: Step 3 diff + append (no per-account confirmation)
   - If not found: collect in `missing_accounts` list
4. **Create phase** — for accounts in `missing_accounts`:
   - Ask once: "What is your display name in Salesforce?" (if not already known)
   - Run a **single batched Snowhouse query** for all missing accounts:
     ```sql
     SELECT ACCOUNT_NAME, USE_CASE_NAME, USE_CASE_NUMBER, USE_CASE_STATUS,
            USE_CASE_ID, SUB_REGION_NAME,
            'https://snowforce.lightning.force.com/lightning/r/Use_Case__c/' || USE_CASE_ID || '/view' AS SFDC_LINK
     FROM MDM.MDM_INTERFACES.DIM_USE_CASE
     WHERE (
       ACCOUNT_NAME ILIKE '%{ACCOUNT1}%'
       OR ACCOUNT_NAME ILIKE '%{ACCOUNT2}%'
       -- one clause per missing account
     )
     AND ARRAY_CONTAINS('{USER_NAME}'::VARIANT, USE_CASE_TEAM_NAME_LIST)
     ORDER BY ACCOUNT_NAME, USE_CASE_STATUS
     ```
   - Extract SFDC account URL from each local file's `**Salesforce Account**:` line (use `_Link not available_` if absent)
   - Show a consolidated review table:
     ```
     | Account           | Region        | Use Cases           |
     |-------------------|---------------|---------------------|
     | StarRez           | EntAcqCentral | UC-151069 (In Pursuit) |
     | Empower           | EntAcqCentral | (none)              |
     ```
   - **⚠️ STOP**: "Will create **N new docs**. Confirm region/use cases above, then proceed?"
   - For each missing account, silently: create doc (Step 4b template) → move to region folder
5. Print summary table:

```
| Account           | Sections Added | Status   |
|-------------------|----------------|----------|
| StarRez           | 3              | Synced   |
| Empower           | —              | Created  |
| Country Financial | 0              | Up to date |
```

Remind user to rename "Tab 1" → "Meeting Notes" for any newly created docs.

---

## Error Handling

- **Multiple Drive docs match**: Show list, ask user to select
- **read_document fails**: Warn user; offer to skip or retry
- **append_to_document fails**: Warn user; show content for manual copy if needed
- **Snowhouse unavailable**: Ask user for region folder name and SFDC account URL directly
- **Google Doc source not date-structured**: If `extract_sections_from_doc` returns empty (no `YYYY-MM-DD` lines found), warn: "Source doc doesn't appear to have date-sectioned notes. Expected lines starting with YYYY-MM-DD."

## Stopping Points

- ✋ Step 1: Confirm account name (and date for single-section mode)
- ✋ Step 2: Select doc if multiple matches
- ✋ Step 3: Preview new sections before appending (single/full file modes only)
- ✋ Step 4a: Confirm region + use cases (new doc only; single/full-file mode)
- ✋ Batch Step 2: Confirm account list before running
- ✋ Batch Create phase: Confirm consolidated region/use cases table before creating new docs
