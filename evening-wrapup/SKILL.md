---
name: evening-wrapup
description: "Daily evening wrap-up and tomorrow planning workflow. Use when: closing today's work, planning tomorrow, calendar blocking, focus time planning. Triggers: evening wrapup, evening wrap-up, wrap up and plan tomorrow, wrap up the day, end the day, finish up today's notes, plan my day, help me with my calendar, block time for focus, schedule focus time, plan my calendar blocks, create focus blocks, calendar planning, time blocking."
---

# Evening Planning Workflow

**Current Approach**: Daily planning happens in the **evening (5-6pm the day prior)** for better calendar visibility and faster morning execution.

**Automated Fallback**: Daily automation creates tomorrow's note at 6:00 AM if you skip evening planning. Evening planning is now **optional but recommended**.

## Workflow

### Phase 1: Close Today's Work (Always Recommended)

### Step 1: Clean Up Today's Note

1. **Remove unused boilerplate sections** including:
   - Empty "Product Gaps & Account Gaps" placeholder sections
   - Empty "Ongoing Enablement" placeholder sections
   - Any other sections with only placeholder text and no actual content
2. **Keep sections that have content**, even if partially filled

### Step 2: Extract Action Items to Pending Action Items

**CONSERVATIVE APPROACH** — follow ownership rules from AGENTS.md:

1. Scan all meeting notes for **"Action Items:"** sections (NOT "Next Steps:")
2. **ONLY extract items with explicit ownership assignment**
3. **Filter out meeting-attendance items** — "Join [call/meeting/standup]", "Attend [session]", "Be on the [call]", etc. are calendar events, NOT action items. The test: does this item produce a deliverable or require work beyond showing up? If not, skip it.
4. **Format with assignee**: `- [ ] [Assignee Name] Action description`
5. Look for clear language patterns:
   - "I will..." / "Action for me to..." → `[Jon]`
   - "Jon to..." / "Jon will..." → `[Jon]`
   - "Kevin will..." / "Stefanie to..." → Do NOT add to Pending Action Items
   - "Team will..." / "We will..." → Note in meeting context, not Pending Actions
6. **Only add to Pending Action Items if assigned to Jon**
7. Include account context and unscored placeholder: `**[--]** **[Account]** Action description *(Added: MM/DD)*`
8. Place new items at the bottom of the relevant subsection (Customer / Internal)
9. **When in doubt about assignment, skip it**

### Step 3: Extract Account Notes and Update Metadata

Run the account notes extractor to:

- Auto-discover new accounts from meeting headers
- Extract and update account metadata (Salesforce links, use case IDs, notes)
- Archive account-specific notes from today's daily note
- Maintain chronological order (oldest first) in account archive files

```bash
python3 /Users/jbennett/notes/afe-note-generator/scripts/daily_operations/account_notes_extractor.py
```

### Step 4: SFDC Hygiene Check (Daily)

Trigger the `sfdc-hygiene` skill to audit Use Case team membership and DE feature tags.

1. If any use cases are missing team membership, prompt to add before continuing
2. If validation tasks were noted in today's meetings, update `validation_submitted` in `/Users/jbennett/notes/afe-notes/accounts_index.json` for the corresponding use cases
3. Run archive update: `python3 /Users/jbennett/notes/afe-note-generator/scripts/account_management/update_account_archives.py`

### Step 5: Friday-Only — SFDC Specialist Comments

If today is **Friday**, trigger the `friday-sfdc-update` skill workflow.

### Step 6: Verify Markdown Linting

Check Cursor's linter panel — all markdown files should be lint-compliant.

### Step 7: Score Pending Action Items

Trigger the `action-item-scoring` skill to score all Pending Action Items before selecting tomorrow's priorities. This provides an objective ranking to inform priority selection.

- Run through Steps 1–4 of the scoring workflow
- Present the scored table for review
- Write inline scores and sort items by score (highest first) within each subsection

### Step 8: Populate Tomorrow's Priorities

**Primary source — Scored Pending Action Items** (from Step 7):

- Select top P0/P1 items as tomorrow's priorities
- Include any quick wins (high effort score, medium+ overall) for gap-filling

**Secondary source — Incomplete Today's Focus**:

- Items NOT marked as completed in "Completed Tasks"

**Format**: Keep the list focused (3-5 items), most urgent first, with account context for customer items.

**Relationship**: Items selected for Tomorrow's Priorities should be removed from Pending Action Items.

**⚠️ STOP**: Present today's wrap-up summary before proceeding to Phase 2.

### Phase 2: Plan Tomorrow (Optional — Automation Fallback Available)

**Note**: If you skip Phase 2, daily automation creates tomorrow's note at 6:00 AM.

### Step 9: Create Tomorrow's Daily Note

- Generate from template: `/Users/jbennett/notes/afe-note-generator/templates/daily_template.md`
- File location: `/Users/jbennett/notes/daily_notes/[YYYY-MM-DD].md`
- If file already exists, update it instead of creating

### Step 10: Populate "Today's Focus" in Tomorrow's Note

Source from:

- "Tomorrow's Priorities" section from today's note
- Highest priority items from "Pending Action Items"
- Time-sensitive commitments

**CRITICAL**: Each task MUST be its own line item with its own account label. NEVER group multiple tasks into a single bullet point (e.g., do NOT write `- **[Quick Wins]** Task A, Task B, Task C`). Every task gets a separate `- **[Account]** Task description` entry, even if they are small or quick.

### Step 11: Add Meeting Note Templates from Calendar

Use `mcp_google-worksp_list_events` to fetch tomorrow's events, then insert meeting templates into tomorrow's daily note. Follow the fetch, filter, and template format defined in the `calendar-integration` skill.

- `calendarId`: `"primary"`, `timeMin`/`timeMax`: full day range for tomorrow (America/Chicago)
- Filters: skip cancelled, declined, tentative, needsAction, all-day, and excluded event types
- Generates templates: `#### [Meeting Title] - [Time] CDT`
- Checks for duplicate headings before inserting

### Step 12: Analyze Calendar and Suggest Focus Time Blocks

**User's Schedule**:

- **Daily Prep Time**: 8:30am - 9:00am CT (RESERVED)
- **Focus Time Hours**: 9:00am - 5:00pm CT

**Block matching**:

- 15-30 min: Email, quick reviews, admin
- 45-60 min: Quick wins, gap filing, targeted research
- 1.5+ hours: Deep work, complex research, prep

**Format**:

```markdown
### **Focus Block [Number]**
- **Title**: [Focus Area Description]
- **Time**: [Day], [Month] [Day] • [Start] - [End] ([Duration])
- **Description/Notes**:
  - [Task 1 from Today's Focus]
  - [Task 2 from Today's Focus]
```

Mark best/longest block with a star.

### Step 13: Sync Focus Blocks to Google Calendar

After focus blocks are approved (Step 12), create Focus Time events using `mcp_google-worksp_create_event` for each block so the time is protected from meeting invites. Follow the create and idempotency steps defined in the `calendar-integration` skill.

- Parse the `### Suggested Focus Time Blocks` section from tomorrow's daily note
- Delete any existing `Focus:` events for tomorrow first (`mcp_google-worksp_list_events` + `mcp_google-worksp_delete_event`)
- Create each block as a `focusTime` event with tasks in the description
- Verify creation with `mcp_google-worksp_list_events` and report count to user

## Morning Shift (8:30-9:00am)

Morning prep is streamlined:

- Quick review of the day's plan
- Last-minute adjustments (new meetings added overnight)
- Mental preparation for first focus block
- Light admin: Email triage, Slack catch-up

**If evening planning was skipped**: File was created at 6:00 AM with carryover items. Add meetings manually and adjust priorities.

## Stopping Points

- ✋ After Step 7: Present scored action items table for review
- ✋ After Step 8: Present wrap-up summary before planning tomorrow
- ✋ After Step 12: Present focus block suggestions for approval
- ✋ After Step 13: Confirm focus events were created on calendar

## Output

- Clean, wrapped-up today's note with extracted action items
- Tomorrow's note with focus items, meeting templates, and focus blocks
- Google Calendar Focus Time events protecting tomorrow's focus blocks
