---
name: friday-sfdc-update
description: "Draft weekly SFDC Specialist Comments for active Use Cases. Use when: Friday SFDC updates, writing specialist comments, weekly Use Case status updates. Triggers: Friday SFDC update, update specialist comments, weekly SFDC comments, write specialist comments, Friday Use Case updates."
---

# Friday SFDC Specialist Comments Workflow

## Workflow

### Step 1: Scan the Week's Daily Notes

Read Monday through Friday daily notes for all customer-facing activities:

- Meeting notes with `**Account**:` fields
- Action items by account
- Email communications by account
- Completed tasks referencing accounts
- Retrieve broader context from account archived notes

### Step 2: Filter to Active Accounts

- Cross-reference against `/Users/jbennett/notes/afe-notes/accounts_index.json`
- **Skip** any account with `"status": "deep_storage"` or `"archived": true`
- Only produce comments for accounts with meaningful customer engagement this week

### Step 3: Retrieve Existing Specialist Comments

For each active Use Case identified in Step 2, query the existing specialist comments from Snowflake:

```sql
SELECT USE_CASE_ID, USE_CASE_NAME, ACCOUNT_NAME, USE_CASE_COMMENTS
FROM SALES.RAVEN.SDA_USE_CASE_VIEW
WHERE USE_CASE_ID = '<use_case_id>'
```

Use the `id` field from the Use Case entry in `accounts_index.json` as `<use_case_id>`.

**What to extract from existing comments:**

- The **3 most recent** comment entries (identified by date prefixes like `YYYY/MM/DD`, `YYYY-MM-DD`, or `[YYYY-MM-DD]`)
- Whether any recent comment contains **#AtRisk** or **#Blocked** hashtags
- Key topics already covered (to avoid repeating the same information)

### Step 4: Draft Specialist Comments (Context-Aware)

For each Use Case, draft using this format:

```
YYYY/MM/DD - Jon Bennett: [Comment describing progress, what was done, next steps, and any risks/blockers]. #AtRisk or #Blocked if applicable
```

**Style**: High-level, concise, direct. 1-3 sentences max. Leadership reads these.

**Context-aware drafting rules:**

- **Read the existing comments first** — only add genuinely new information from this week's notes
- **Do NOT repeat** progress, milestones, or status already covered in recent comments
- **Do NOT restate** information from the prior week unless the situation has changed
- If nothing materially new happened this week beyond what's already in the comments, skip this Use Case entirely and note it as "No new update needed"

**Include**:

- Key progress or milestone this week that is NOT already in existing comments (1 sentence)
- Current status or next step if changed from last comment (1 sentence)
- Risk/blocker with PGAP reference if applicable (1 sentence)

**Exclude**:

- Internal-only discussions
- Routine administrative tasks
- Detailed technical implementation notes
- Action items assigned to colleagues
- Accounts marked `deep_storage` or `archived`
- Information already present in recent existing comments

### Step 5: Classify Risk Level and Detect Resolutions

- **No hashtag**: On track, normal progress
- **#AtRisk**: Potential problems (product issues with workarounds, scope changes, timing delays). Include mitigation measures.
- **#Blocked**: Hard blockers (product gap with no workaround, waiting on customer IT/Security, funding removed). Include immediate next steps.

**#AtRisk indicators**: "workaround" mentioned, timeline delays, product issues under investigation, competitive pressure, customer frustration
**#Blocked indicators**: "blocked"/"blocker" explicitly mentioned, Account Gaps filed, waiting on customer with no workaround, missing capability with no alternative

**Resolution detection — #resolved:**

If the **most recent existing comment** contains `#AtRisk` or `#Blocked`, check this week's notes for evidence the issue was resolved:
- Workaround found or fix deployed
- Blocker removed or customer unblocked
- Product gap addressed or alternative path confirmed
- Customer resumed engagement after stall

If resolved, end the new comment with `#resolved`. Example:
```
2026/03/27 - Jon Bennett: Glue catalog issue resolved — customer confirmed tables now visible after IAM policy update. Proceeding with full ingestion setup next week. #resolved
```

**⚠️ STOP after each comment**: Present one draft comment at a time. Show the existing recent comments for context alongside the draft. Wait for user to approve or edit before proceeding to the next Use Case. Do NOT batch all comments together.

### Step 6: Add Comments to Friday's Daily Note

After user approves the draft comments, add them to Friday's daily note under a dedicated section:

```markdown
### SFDC Specialist Comments (Week of YYYY-MM-DD)

#### [Account Name] - [Use Case Name]

> YYYY/MM/DD - Jon Bennett: [Approved comment text]

#### [Account Name] - [Use Case Name]

> YYYY/MM/DD - Jon Bennett: [Approved comment text]
```

Insert this section under "## Completed Tasks" or at the end of "## Notes & Insights" in the daily note.

### Step 7: Also Run SFDC Hygiene Quick Check

- Team membership current for any new Use Cases this week
- Prioritized features tagged correctly

## Examples

```
2026/03/06 - Jon Bennett: Built working EventHub-to-Snowflake OpenFlow prototype. Presented high-level pricing model. Filed PGAP-2894 for per-flow cost attribution — PM engaged for next week. #AtRisk

2026/03/06 - Jon Bennett: Discovery call completed — evaluating OpenFlow to replace Precisely Connect. SQL Server ODS is primary path; AS/400 requires custom flow. Installation session with infra team being scheduled.

2026/03/06 - Jon Bennett: Glue catalog-linked database shows no tables — deal blocker. Provided diagnostic steps; awaiting customer response on table format and IAM verification. #Blocked

2026/03/13 - Jon Bennett: Customer confirmed IAM policy corrected; Glue catalog tables now visible. Full ingestion pipeline setup scheduled for next week. #resolved
```

## Stopping Points

- ✋ Step 5: Present each comment individually (with existing comments for context) — approve/edit before moving to next
- ✋ Step 6: Confirm comments added to daily note

## Output

Draft Specialist Comments for each active Use Case, formatted for paste into SFDC.
