---
name: transcript-sync
description: "Sync transcripts from both local recordings and Gong for a given date, matching each to meeting sections in the daily note and merging summarized content. Use when: syncing transcripts, local recording sync, gong transcript sync, transcript recorder sync, zoom local recording, transcript to notes. Triggers: sync transcripts, local transcript sync, transcript recorder sync, sync local recordings, gong transcript, fetch transcripts, call transcript, meeting transcript, what was said in, gong summary, transcript to notes."
---

# Transcript Sync

Syncs transcripts from **two sources** for a target date — local recordings and Gong — matching each to meeting sections in the daily note and merging summarized content using note-taking conventions.

Run this skill instead of `gong-transcript-sync` or `transcript-recorder-sync` individually. Both sources are processed independently; either can succeed while the other has nothing to sync.

## Prerequisites

- Daily note for the target date must exist at `~/notes/afe-notes/daily_notes/YYYY-MM-DD.md`
- **Source A (Local)**: Recording dirs must exist under `~/notes/transcriptions/recordings/YYYY/MM/`
- **Source B (Gong)**: Snowflake connection `snowhouse` must be active; Google Workspace MCP must be authenticated (or meeting sections already exist in the daily note as fallback)

## Architecture

### Source A — Local Recordings
- **Recording source**: `~/notes/transcriptions/recordings/YYYY/MM/recording_YYYY-MM-DD_HHMM_TYPE/`
- **Time extraction**: Parse `HHMM` from directory name; verify against `meeting_details.txt` if present
- **Meeting matching**: Parse `#### ` headings from daily note; ±30 minute window
- **Summarization**: In-context LLM (no Snowflake required)
- **Idempotency marker**: `**AI Summary (Local Recording)**`

### Source B — Gong
- **Calendar source**: `mcp_google-worksp_list_events` if available; fallback = read `#### ` sections from the daily note
- **Gong source**: `GONG_SHARE.GONG_DATA_CLOUD` via `snowflake_sql_execute` (connection: `snowhouse`)
- **User email**: `jon.bennett@snowflake.com`
- **Meeting matching**: Calendar event start ±45 minutes of Gong `EFFECTIVE_START_DATETIME`; title keyword fallback
- **Summarization**: `SNOWFLAKE.CORTEX.COMPLETE` (`mistral-large2`)
- **Idempotency marker**: `**AI Summary (Gong)**`

Both sources write to the same `#### [Meeting]` sections but with distinct idempotency markers — they do not interfere with each other.

---

## Workflow

### Step 1: Determine Target Date

Default to today in CDT. Apply the timezone rule from AGENTS.md — use local Central Time, not the env UTC date.

Verify the daily note exists at `~/notes/afe-notes/daily_notes/YYYY-MM-DD.md`. If not found, inform the user and stop — do not create the note.

### Step 2: Extract Meeting Sections from Daily Note

Read the daily note once. Under `### Meetings & Discussions`, find all `#### ` headings.

Parse each heading's start time from format `#### Title - 1:30pm - 2:00pm CDT`:
- Match pattern: `(\d{1,2}:\d{2})(am|pm)` for start time
- Convert to minutes since midnight: `1:30pm` → 810 min (add 720 if pm and hour < 12; `12:xxpm` stays; `12:xxam` subtract 720)

Build a shared meeting list: `[(title, start_minutes, attendees_line, section_text), ...]` — reused by both sources below.

---

## Source A — Local Recordings

### Step A1: Scan for Local Recordings

Glob `~/notes/transcriptions/recordings/YYYY/MM/` for directories matching `recording_YYYY-MM-DD_*`.

Filter to only those where the date in the directory name equals the target date. If none found, set Source A result to:
```
📭 No local recordings found for YYYY-MM-DD.
```
and skip to Source B.

### Step A2: Parse Recording Times

For each recording directory:

1. Extract `HHMM` from the dir name: `recording_2026-04-20_1309_zoom` → `1309` → 13×60 + 9 = **789 min**
2. Optionally verify against `meeting_details.txt` — parse `Date/Time: MM/DD/YYYY HH:MM AM/PM` as a sanity check
3. If the two sources disagree by >5 minutes, use `meeting_details.txt` as the authoritative time

### Step A3: Match Recordings to Meetings

For each recording, find all sections from Step 2 where `|recording_minutes - meeting_start_minutes| ≤ 30`.

**Single match**: Proceed automatically.

**No match**: Note it in the Source A report. Create a new meeting section using the template in Step A5b.

**Multiple matches — disambiguation**:
1. Read the first 150 lines of `meeting_transcript.txt`
2. Extract speaker names (lines appearing before a `HH:MM:SS` line)
3. Compare against each candidate's `**Attendees**:` line (fuzzy first-name match)
4. If one candidate has ≥2 matching speakers, select it automatically

**⚠️ STOPPING POINT**: If still ambiguous after speaker comparison, present candidates to the user and wait for selection before proceeding.

### Step A4: Process Raw Transcript

For each matched recording, read `meeting_transcript.txt` **in full** — always process the raw transcript directly, never summarize a summary.

**Parse into dialogue turns** — raw format:
```
SpeakerName
HH:MM:SS
Text line 1
Text line 2
```
Group into turns: consecutive text lines after `HH:MM:SS` belong to the preceding speaker. Collapse to `[SpeakerName]: sentence text`. Group consecutive same-speaker turns into one block. Cap at ~6000 words — truncate from the end if longer, noting the truncation.

**Idempotency check**: Before writing, scan the meeting section for `**AI Summary (Local Recording)**`. If found, mark as "already synced" and skip.

**Analyze and extract from the raw dialogue** (in context — no Cortex needed):
- **Summary**: 2-3 sentence summary of meeting purpose and outcome
- **Key topics**: bulleted list of main subjects discussed
- **Decisions**: specific decisions or agreements reached — omit section if none
- **Pain points / signals**: customer concerns, blockers, or buying signals — omit if none or internal meeting
- **Next steps**: agreed follow-up items from the conversation
- **Action items**: all items with explicit ownership:
  - Use `[Jon]` for items assigned to Jon Bennett
  - Use `[Account/Company]` for customer commitments
  - Use the person's name for items assigned to colleagues
  - Skip meeting-attendance items (attending a call is not an action item)

### Step A5a: Merge into Existing Section

Find the matching `#### [Title]` section. Replace `**Notes**:` block:

```markdown
**Notes**:
**AI Summary (Local Recording)** *(merged at HH:MM — source: `~/notes/transcriptions/recordings/YYYY/MM/recording_YYYY-MM-DD_HHMM_TYPE/meeting_transcript.txt`)*
[2-3 sentence summary]

**Key Topics**:
- [Topic 1]
- [Topic 2]

**Decisions**:
- [Decision 1]

**Pain points/signals**: [if any — omit line if internal or none]
```

For `**Action Items**:`: replace the blank `- [ ]` placeholder with all extracted items (Jon and colleagues). Format each as `- [ ] [Owner] item`. If none, leave placeholder as-is.

Also add Jon's action items to `## Pending Action Items`:
```
- **[--]** **[Account]** Action description *(Added: MM/DD)*
```

### Step A5b: No Matching Section — Create New

```markdown
#### [Recording Title or inferred from speakers] - [HH:MMam CDT]

**Account**: [infer from dominant external domain in speaker list, or Internal if all @snowflake.com]

**Attendees**: [unique speaker names from transcript]

**Notes**:
**AI Summary (Local Recording)** *(merged at HH:MM — source: `~/notes/transcriptions/recordings/YYYY/MM/recording_YYYY-MM-DD_HHMM_TYPE/meeting_transcript.txt`)*
[2-3 sentence summary]

**Key Topics**:
- [Topic 1]

**Decisions**:
- [Decision 1]

**Pain points/signals**: [if any — omit if internal or none]

**Action Items**:
- [ ] [Owner] [item, or leave blank placeholder]
```

---

## Source B — Gong

### Step B1: Fetch Calendar Events

Use `mcp_google-worksp_list_events` with:
- `calendarId`: `"primary"`
- `timeMin`: `YYYY-MM-DDT00:00:00-05:00`
- `timeMax`: `YYYY-MM-DDT23:59:59-05:00`
- `singleEvents`: `true`, `orderBy`: `"startTime"`

**Filter** — skip events where: `status` is `cancelled`; user's `responseStatus` is `declined`, `tentative`, or `needsAction`; `start.date` exists (all-day); `summary` matches excluded types (Focus Time, OOO, Lunch, etc.).

**Fallback**: If `mcp_google-worksp_list_events` is unavailable, use the meeting sections already parsed in Step 2.

### Step B2: Query Gong Calls

```sql
SELECT
    c.CONVERSATION_KEY,
    c.TITLE,
    c.EFFECTIVE_START_DATETIME,
    c.PLANNED_END_DATETIME,
    c.CALL_SPOTLIGHT_BRIEF,
    c.CALL_SPOTLIGHT_NEXT_STEPS,
    c.CALL_URL
FROM GONG_SHARE.GONG_DATA_CLOUD.CALLS c
JOIN GONG_SHARE.GONG_DATA_CLOUD.CONVERSATION_PARTICIPANTS p
    ON c.CONVERSATION_KEY = p.CONVERSATION_KEY
WHERE DATE(CONVERT_TIMEZONE('America/Chicago', c.EFFECTIVE_START_DATETIME::TIMESTAMP_NTZ)) = '<TARGET_DATE>'
  AND p.EMAIL_ADDRESS = 'jon.bennett@snowflake.com'
  AND c.IS_DELETED = false
  AND p.IS_DELETED = false
ORDER BY c.EFFECTIVE_START_DATETIME
```

If no rows returned, set Source B result to:
```
📭 No Gong calls found for YYYY-MM-DD (ETL latency: ~4–12h; same-day calls may not yet be available).
```
and skip to the combined report.

### Step B3: Match Calendar Events to Gong Calls

For each calendar event, find a Gong call where:
- `EFFECTIVE_START_DATETIME` is within **±45 minutes** of the event's start time (primary)
- Or Gong `TITLE` contains a significant word from the event `summary` (secondary/fallback)

Build: `[(calendar_event, conversation_key), ...]`. Events with no Gong match are noted as "no transcript found."

**⚠️ STOPPING POINT**: If multiple ambiguous matches exist for any event, present them to the user and wait for selection.

### Step B4: Fetch and Flatten Raw Transcripts

For each matched `CONVERSATION_KEY`, fetch the **raw transcript rows** — this is the primary input for summarization. The `CALL_SPOTLIGHT_BRIEF` field is only a fallback when the transcript is empty or unavailable.

```sql
SELECT
    p.NAME AS speaker_name,
    p.AFFILIATION,
    flat.sentence,
    flat.segment_index,
    flat.sentence_index
FROM (
    SELECT
        t.CONVERSATION_KEY,
        f.value:speakerId::STRING AS speaker_id,
        s.value:text::STRING AS sentence,
        f.index AS segment_index,
        s.index AS sentence_index
    FROM GONG_SHARE.GONG_DATA_CLOUD.CALL_TRANSCRIPTS t,
    LATERAL FLATTEN(input => t.TRANSCRIPT) f,
    LATERAL FLATTEN(input => f.value:sentences) s
    WHERE t.CONVERSATION_KEY = '<CONVERSATION_KEY>'
      AND t.IS_DELETED = false
) flat
LEFT JOIN GONG_SHARE.GONG_DATA_CLOUD.CONVERSATION_PARTICIPANTS p
    ON flat.CONVERSATION_KEY = p.CONVERSATION_KEY
    AND flat.speaker_id = p.SPEAKER_ID::STRING
    AND p.IS_DELETED = false
ORDER BY flat.segment_index, flat.sentence_index
```

Concatenate into `[Speaker Name (Affiliation)]: sentence text`. Group consecutive same-speaker turns. Cap at ~8000 tokens — truncate from end, noting truncation. This raw dialogue is passed directly to Cortex in Step B5.

### Step B5: Summarize via Cortex

```sql
SELECT SNOWFLAKE.CORTEX.COMPLETE(
    'mistral-large2',
    CONCAT(
        'You are summarizing a Snowflake customer call transcript for an Account Field Engineer''s daily notes.\n\n',
        'Produce output in this exact format (bullet points only, no section headers):\n\n',
        'SUMMARY:\n',
        '[2-3 sentence overview of what was discussed]\n\n',
        'KEY_TOPICS:\n',
        '- [topic 1]\n',
        '- [topic 2]\n\n',
        'DECISIONS:\n',
        '- [specific decision or agreement — omit section if none]\n\n',
        'PAIN_POINTS:\n',
        '- [customer concerns, blockers, buying signals — omit section if none or internal]\n\n',
        'ACTION_ITEMS:\n',
        '- [Owner] [item — use Jon, colleague name, or Account. Omit section if none]\n\n',
        'Rules: Use plain bullet points. No markdown headers. Be concise.\n\n',
        'Transcript:\n',
        '<DIALOGUE_TEXT>'
    )
) AS summary
```

**Fallback**: Only if the raw transcript is empty/null (Step B4 returned no rows), fall back to `CALL_SPOTLIGHT_BRIEF` and `CALL_SPOTLIGHT_NEXT_STEPS` from the CALLS row. Never use the Gong summary fields when a transcript is available.

### Step B6: Merge into Daily Note

For each matched call, find the `#### [Meeting Title]` section.

**Idempotency**: If `**AI Summary (Gong)**` already appears in the section, skip it.

**If no matching section exists**, create one:

```markdown
#### [Gong Call Title] - [HH:MM - HH:MM TZ]

**Account**: [infer from title or participant affiliations]

**Type**: [Internal if all @snowflake.com; External otherwise]

**Attendees**: [participant names from CONVERSATION_PARTICIPANTS]

**Notes**:
- 

**Action Items**:
- [ ] 
```

**Populate Notes** from Cortex output:

```markdown
**Notes**:
**AI Summary (Gong)** *(merged at HH:MM — source: <CALL_URL>)*
[2-3 sentence summary]

**Key Topics**:
- [Topic 1]

**Decisions**:
- [Decision 1]

**Pain points/signals**: [if any — omit if internal or none]
```

**Populate Action Items**: replace blank placeholder with all extracted items (Jon and colleagues). Format each as `- [ ] [Owner] item`. If none, leave as-is.

**Pending Action Items**: add Jon's items to `## Pending Action Items`:
```
- **[--]** **[Account]** Action description *(Added: MM/DD)*
```

---

## Step 3: Combined Report

Present a single report covering both sources:

```
Transcript Sync — YYYY-MM-DD
══════════════════════════════

── Source A: Local Recordings ──────────────────
✅ Matched & synced:
  - [Meeting Title] → recording_YYYY-MM-DD_HHMM_zoom (H:MMpm)

⏭️ Already synced (skipped):
  - [Meeting Title]

🆕 No section matched — created new:
  - recording_YYYY-MM-DD_HHMM_zoom (H:MMpm)

📭 No local recordings found for this date.

── Source B: Gong ──────────────────────────────
✅ Matched & synced:
  - Meeting Title A → Gong: "Call Title" (HH:MM)

⏭️ No transcript found:
  - Meeting Title B

⚠️ Pending (Cortex unavailable):
  - Meeting Title C (conversation_key: xxxx)

📭 No Gong calls found (ETL latency may apply).
```

Only show rows/sections that have content — omit empty categories.

---

## Stopping Points

- ✋ **Step A3**: Ambiguous local recording-to-meeting match — wait for user selection
- ✋ **Step B3**: Ambiguous Gong/calendar match — wait for user selection
- ✋ **Step 3**: Final combined report — user reviews before any further action

---

## Troubleshooting

**Recording time off by >30 minutes**
- Meeting started late or recording started after join. User can re-run and manually confirm at the Step A3 stopping point.

**meeting_transcript.txt is empty or very short (<20 lines)**
- Summarize what exists; note the brevity.

**Speaker names don't match attendees**
- Use first-name fuzzy matching. If unclear, default to time-based match and note the uncertainty.

**Multiple recordings for the same time slot**
- Take the one with the largest `meeting_transcript.txt`. Note others as duplicates in the report.

**No meeting_details.txt present**
- Use directory name time only — this is expected for older recordings.

**No Gong calls for the date**
- Calls have ~4–12 hour ETL latency (nightly batch ~midnight UTC). Same-day calls may not yet be available; try the following morning.

**Transcript VARIANT is empty / null**
- Not all Gong calls produce transcripts. Fall back to `CALL_SPOTLIGHT_BRIEF`.

**Speaker names NULL in Gong transcript**
- Label them as "Unknown Speaker."

**Cortex summarization fails**
- Fall back to `CALL_SPOTLIGHT_BRIEF` + `CALL_SPOTLIGHT_NEXT_STEPS` from the CALLS row.

---

## Integration with Other Workflows

- **calendar-integration**: Run first to ensure meeting sections already exist in the daily note
- **transcript-processor**: Use for a single manually-specified transcript with custom formatting needs
- **note-taking**: All content follows note-taking skill conventions (action item format, section structure, markdown standards per AGENTS.md)
