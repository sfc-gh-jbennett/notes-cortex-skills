---
name: transcript-processor
description: "Process raw meeting transcripts into structured daily note sections. Extracts attendees, key topics, decisions made, and action items from Zoom or Teams transcripts. Use when: processing transcripts, extracting meeting notes from recordings, transcript cleanup, meeting summary from recording. Triggers: process transcript, extract meeting notes, transcript processor, process recording, meeting transcript, zoom transcript, teams transcript."
---

# Transcript Processor Workflow

Converts a raw meeting transcript file into a structured markdown meeting section and appends it to the appropriate daily note.

## Step 1: Identify the Transcript

You will be given a transcript file path (e.g. `~/notes/transcriptions/recordings/2026/04/meeting.txt`).

If no path is provided, scan `~/notes/transcriptions/recordings/` for `.txt` or `.vtt` files modified in the last 24 hours that do not have a corresponding `.processed` marker file. Present the list to the user and ask which to process. If exactly one unprocessed file exists, proceed automatically.

## Step 2: Read and Clean the Transcript

Read the transcript file. If it is a `.vtt` file (WebVTT), strip the timestamp lines (`00:00:00.000 --> 00:00:05.000`) and keep only the speaker/text lines.

If a cleaned version exists (same filename with `_clean` suffix), use that instead.

## Step 3: Extract Meeting Metadata

From the transcript content, identify:
- **Meeting title** — from filename or first lines of content
- **Date** — from filename (e.g. `2026-04-13_customer-call.txt`) or transcript header
- **Attendees / Speakers** — extract unique speaker names from the transcript
- **Duration** — estimate from transcript length or timestamps if present

## Step 4: AI Extraction

Analyze the transcript and extract:

1. **Summary** — 2-3 sentences covering the meeting purpose and outcome
2. **Key Topics** — bulleted list of main subjects discussed
3. **Decisions Made** — specific decisions or agreements reached
4. **Action Items** — items with explicit ownership:
   - Use `[Jon]` for items assigned to Jon Bennett
   - Use `[Account/Company]` for customer commitments
   - Use the person's name for items assigned to colleagues
   - Skip meeting-attendance items (attending a call is not an action item)

Apply the anti-pattern filter: skip any item that is just "Join X", "Attend X", "Be on X" — these are calendar events, not deliverables.

## Step 5: Format as Meeting Section

Format the extracted content as:

```markdown
#### [Meeting Title] - [Time if known]
**Account**: [Account name or Internal]
**Attendees**: [Speaker list]
**Summary**: [2-3 sentence summary]

**Key Topics**:
- [Topic 1]
- [Topic 2]

**Decisions**:
- [Decision 1]

**Action Items**:
- [ ] [Jon] [Action item]
- [ ] [Colleague] [Action item]
```

## Step 6: Append to Daily Note

Determine the target date from the transcript filename or metadata.

Find the daily note at `~/notes/afe-notes/daily_notes/YYYY-MM-DD.md`.

Look for an existing meeting heading that matches the meeting title. If found, append the structured content below it. If not found, append the full section under `### Meetings & Discussions`.

**Idempotency:** Check if the meeting title already appears in the note. If so, skip with a message: "Meeting notes already exist for [title] in [date].md"

## Step 7: Write Processed Marker

Create an empty file `<transcript_path>.processed` to mark this transcript as done. This prevents the hourly runner from reprocessing it.

Confirm to the user: "Transcript processed and appended to [date].md — [N] action items extracted."
