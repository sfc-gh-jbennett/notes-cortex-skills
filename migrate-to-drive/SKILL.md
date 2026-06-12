---
name: migrate-to-drive
description: "Sync account engagement notes to the DE Acquisitions Specialists shared Google Drive. Works with any note source — a local file path or an inline text selection. Handles account identification, destination file matching, Snowhouse use case lookup, and consistent formatting. Use when: sync notes to drive, migrate to drive, add meeting note to drive, append note, migrate notes, move notes to google drive, sync account notes."
---

# Sync Notes to Drive

## Destination

- **Shared Drive**: DE Acquisitions Specialists (`0AKp7hPfb0B8ZUk9PVA`)
- **Structure**: One region folder per team segment, one Google Doc per account
- **Region folders**: CentralExp, CommAcqEast, CommAcqWest, EntAcqCentral, EntAcqEast, EntAcqWest, LATAM, MajorsAcq, NortheastExp

---

## Workflow

### Step 1: Identify Input & Account Name

**Determine input type:**

- **File path provided** → read the file; extract account name from `# Account Name` heading at top, or derive from filename (underscores → spaces, title case)
- **Text pasted/selected** → use as-is; extract account name from `# Account Name`, `**Account**: Name`, or `**Salesforce Account**:` in the content
- **Neither clear** → ask the user what they're syncing and for the account name

**⚠️ STOP**: Show the inferred account name and ask user to confirm or correct before continuing.

---

### Step 2: Find Destination Doc

Search the shared drive for an existing Google Doc matching the account name:

```
search_drive(query="{ACCOUNT_NAME}")
```

Filter results to docs inside the shared drive (parent = `0AKp7hPfb0B8ZUk9PVA` or a known region folder).

- **Match found** → confirm with user: "Found **[Doc Name]** in [Folder]. Append to this doc?"
- **No match found** → this is a new account; proceed to Step 3

**⚠️ STOP**: Confirm whether to append to existing or create new doc.

---

### Step 3: Resolve Region & Use Cases (new docs only)

Look up use cases and region from Snowhouse. Replace `{ACCOUNT_NAME}` and optionally `{USER_NAME}` (the caller's display name as it appears in Snowhouse):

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

- If caller's name is unknown, ask: "What is your display name in Salesforce (e.g. Jon Bennett)?"
- Use `SUB_REGION_NAME` to identify the region folder. If ambiguous, ask user to confirm.
- Leave the use cases section empty if no results.

**⚠️ STOP**: Confirm region folder and use cases before creating the doc.

---

### Step 4: Transform Content

Apply these transformations to the input content:

1. Strip `### Meetings & Discussions`, `### Customer Email Communications`, `### Internal Email Communications` subheadings
2. Merge `## YYYY-MM-DD` + `#### TITLE` into `## YYYY-MM-DD TITLE`
3. Strip note-taking automation artifacts (focus time blocks, pending context markers, email auto-population comments)
4. Collapse 3+ blank lines to one

For files, run via Python:

```python
import re

def transform_md(content):
    content = re.sub(r'\n+### Suggested Focus Time Blocks.*?(?=\n## |\Z)', '', content, flags=re.DOTALL)
    content = re.sub(r'<!-- .*?-->', '', content)
    for section in ['Meetings & Discussions', 'Customer Email Communications', 'Internal Email Communications']:
        content = re.sub(r'\n### ' + re.escape(section) + r'\n', '\n', content)
    content = re.sub(r'(## \d{4}-\d{2}-\d{2})\n+#### (.+)', r'\1 \2', content)
    content = re.sub(r'\n{3,}', '\n\n', content)
    return content.strip()
```

For a selection/snippet, apply transformations inline (no file needed).

---

### Step 5: Write to Drive

**Appending to existing doc:**

Use `append_to_document` with the transformed content. No header needed — the doc already has the account header.

**Creating new doc:**

Build the full document structure:

```markdown
# {ACCOUNT_NAME}

**Salesforce Account**: [{ACCOUNT_NAME}]({SFDC_ACCOUNT_URL})

**Region**: {REGION_FOLDER}

**Use Cases**:

- **{USE_CASE_NAME}** ({USE_CASE_STATUS}) — [{USE_CASE_NUMBER}]({SFDC_LINK})

---

{TRANSFORMED_CONTENT}
```

- Create with `create_document`, then move to the region folder
- Use case section left empty if no Snowhouse results

**Report:**
- Append: `✅ Appended to [Doc Name]`
- New doc: `✅ Created [Doc Name] → [Region Folder]`

---

### Step 6: Rename Tab (manual reminder)

After creating a new doc, remind the user to rename "Tab 1" to "Meeting Notes" in the Google Doc UI (click tab name → type → Enter). Tab renaming is not supported via API.

---

## Formatting Rules (reference)

- Headings: Snowflake-native blue (no color overrides)
- Meeting entries: `## YYYY-MM-DD Meeting Title` (Heading 2)
- Field labels: **Bold**
- Use case links: `[UC-XXXXXX](Use_Case__c URL)`
- No "None tracked" placeholder — leave empty if no use cases

## Error Handling

- **Account name ambiguous**: Show candidates from Snowhouse; ask user to select
- **Multiple Drive docs match**: Show list, ask user to select
- **Region unclear from Snowhouse**: Ask user which folder to use
- **Append fails**: Warn user and offer to create a new doc instead

## Stopping Points

- ✋ Step 1: Confirm account name
- ✋ Step 2: Confirm destination (append vs create)
- ✋ Step 3: Confirm region + use cases (new docs only)
