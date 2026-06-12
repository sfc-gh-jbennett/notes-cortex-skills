---
name: calendar-integration
description: "Sync Google Calendar events to daily notes, generate focus time blocks, and create Focus Time calendar events. Use when: syncing calendar, adding meetings to notes, generating focus blocks, creating focus events, checking calendar events, fixing calendar auth. Triggers: sync calendar, calendar sync, add meetings, meeting templates, focus blocks, focus time, calendar events, check my calendar, plan my day calendar, process pending context, create focus events, sync focus blocks."
---

# Calendar Integration

Google Calendar sync using CalDAV (primary) with Google Workspace MCP as fallback. Cortex-powered meeting context summarization. Normally runs as part of evening planning automation but can be triggered manually.

## Architecture

- **Primary**: CalDAV Python scripts (`calendar_sync.py`, `focus_block_generator.py`) — App Password auth
- **Fallback**: Google Workspace MCP (`google-workspace` server, OAuth) — if CalDAV fails
- **Event filtering**: Skips cancelled, declined, tentative, needsAction, all-day, and excluded event types
- **Cortex context**: Summarizes meeting descriptions via `SNOWFLAKE.CORTEX.COMPLETE` (queues when VPN is down)
- **Focus blocks**: Analyzes calendar gaps + priorities to suggest focus time blocks
- **Focus event sync**: Creates Google Calendar Focus Time events from generated blocks (auto-declines conflicts)

## Script Location

```
/Users/jbennett/notes/afe-note-generator/scripts/calendar_operations/
  calendar_sync.py         # Fetch events + insert meeting templates
  focus_block_generator.py # Generate focus blocks + sync to calendar
  calendar_auth.py         # CalDAV auth test
```

**Invocation pattern** — set PYTHONPATH to the scripts root:
```bash
PYTHONPATH=/Users/jbennett/notes/afe-note-generator/scripts \
  python3 /Users/jbennett/notes/afe-note-generator/scripts/calendar_operations/<script>.py [args]
```

## Commands

### Sync Calendar Events to Daily Note

**Primary (CalDAV):**
```bash
PYTHONPATH=/Users/jbennett/notes/afe-note-generator/scripts \
  python3 /Users/jbennett/notes/afe-note-generator/scripts/calendar_operations/calendar_sync.py \
  --date YYYY-MM-DD \
  [--daily-note /path/to/note.md]
```

The script handles all fetching, filtering, template generation, Cortex context, and note insertion automatically.

**Fallback (MCP)** — use only if CalDAV fails (auth error, missing package):

Use `mcp_google-worksp_list_events`:
- `calendarId`: `"primary"`
- `timeMin`: start of target day in ISO 8601 (e.g. `2026-04-14T00:00:00-05:00`)
- `timeMax`: end of target day in ISO 8601 (e.g. `2026-04-14T23:59:59-05:00`)
- `singleEvents`: `true`
- `orderBy`: `"startTime"`

**Filter results** — skip events where:
- `status` is `cancelled`
- The user's attendee entry has `responseStatus` of `declined`, `tentative`, or `needsAction`
- `start.date` exists (all-day event)
- `summary` matches any entry in `excluded_event_types` from config (Focus Time, OOO, Lunch, etc.)

**For each accepted event, generate a meeting template:**

```markdown
#### [Event Summary] - [Start Time] CDT

**Account**: [see inference rules below]

**Type**: [External if any non-@snowflake.com attendee; Internal otherwise]

**Attendees**: [comma-separated attendee emails]

**Context**: <!-- PENDING_CONTEXT:[Event_Summary_slug] -->

**Notes**:
-

**Action Items**:
- [ ]
```

**Account inference rules:**
- **External meeting**: infer from title patterns first (`"Account - Meeting"`, `"Account<>Snowflake"`), then external attendee email domain, then description domain. Leave blank if nothing matches.
- **Internal meeting**: check title against account names/aliases in `accounts_index.json`. Fall back to `"Internal"` for true internal meetings (1:1s, standups).

Insert templates under `<!-- Meeting templates auto-generated from Google Calendar -->`. Skip if `####` heading with same title already exists.

### Generate Focus Time Blocks

**Primary (CalDAV):**
```bash
PYTHONPATH=/Users/jbennett/notes/afe-note-generator/scripts \
  python3 /Users/jbennett/notes/afe-note-generator/scripts/calendar_operations/focus_block_generator.py \
  --date YYYY-MM-DD \
  [--daily-note /path/to/note.md]
```

**Fallback (Manual):** After fetching events, calculate 9am–5pm CT gaps (15+ min), read `## 📅 Today's Focus` and `## 📋 Pending Action Items` from the note, then use `SNOWFLAKE.CORTEX.COMPLETE` to recommend focus block assignments. Format per the template in `evening-wrapup` Step 12.

### Sync Focus Blocks to Google Calendar

**Primary (CalDAV):**
```bash
PYTHONPATH=/Users/jbennett/notes/afe-note-generator/scripts \
  python3 /Users/jbennett/notes/afe-note-generator/scripts/calendar_operations/focus_block_generator.py \
  --date YYYY-MM-DD \
  --create-events \
  [--dry-run]
```

Script is idempotent — deletes existing `Focus:` events for the date before creating new ones.

**Fallback (MCP)** — if CalDAV fails, use `mcp_google-worksp_create_event` for each block:
- `calendarId`: `"primary"`
- `summary`: `"Focus: [Block Title]"`
- `start`: `{ "dateTime": "[ISO 8601]", "timeZone": "America/Chicago" }`
- `end`: `{ "dateTime": "[ISO 8601]", "timeZone": "America/Chicago" }`
- `eventType`: `"focusTime"`
- `description`: task list from the focus block

**Idempotency (MCP fallback)**: List existing `"Focus:"` events with `mcp_google-worksp_list_events`, delete each with `mcp_google-worksp_delete_event`, then create.

## Workflow

### Manual Sync (Most Common)

1. **Determine target date** — ask user if not specified (default: tomorrow for calendar sync, today for focus blocks)
2. **Verify daily note exists** at `/Users/jbennett/notes/afe-notes/daily_notes/YYYY-MM-DD.md`
   - If not, create it first using the daily note generator or template
3. **Run CalDAV calendar sync** script with `--date` and `--daily-note` flags
   - If CalDAV fails → fall back to MCP method (see Commands above)
4. **Run focus block generator** if user also wants focus time suggestions
5. **Report results** — number of events synced, any filtering notes

### Re-sync After Calendar Changes

1. Duplicate detection prevents re-insertion — skip if `####` heading with same title already exists
2. To force re-sync: remove meeting templates section between `<!-- Meeting templates auto-generated from Google Calendar -->` markers, then re-run
3. For focus blocks: remove `### Suggested Focus Time Blocks` section, then re-run

### Process Pending Context Queue

When VPN was down during initial sync:

1. **Check queue**: Read `/Users/jbennett/notes/afe-note-generator/config/pending_calendar_context.json`
2. **Process**: Re-run `calendar_sync.py` with VPN connected — script automatically backfills `<!-- PENDING_CONTEXT:... -->` placeholders in recent daily notes (last 8 days)

## Configuration

- **Config**: `/Users/jbennett/notes/afe-note-generator/config/calendar_config.json`
- **Template**: `/Users/jbennett/notes/afe-note-generator/config/calendar_config.template.json`
- **Pending queue**: `/Users/jbennett/notes/afe-note-generator/config/pending_calendar_context.json`

### Key Config Fields

| Field | Purpose |
|-------|---------|
| `timezone` | Event timezone (default: America/Chicago) |
| `excluded_event_types` | Event titles to skip (Out of Office, Focus Time, etc.) |
| `include_all_day_events` | Whether to include all-day events (default: false) |
| `focus_events.enabled` | Enable creating Focus Time calendar events (default: true) |
| `focus_events.event_type` | Calendar event type: focusTime or default |
| `focus_events.title_prefix` | Prefix for event titles (default: Focus:) |
| `cortex.enabled` | Enable Cortex context summarization |
| `cortex.model` | LLM model for summarization (default: mistral-large2) |
| `cortex.connection_name` | Snowflake connection for Cortex (default: demo) |

## Troubleshooting

- **CalDAV auth error**: Run `calendar_auth.py` (same PYTHONPATH pattern) to test connection. If it fails, check App Password in config or fall back to MCP.
- **Missing caldav package**: `pip install caldav pytz` or use MCP fallback.
- **No events found**: Check `excluded_event_types` in config. Events must be accepted. All-day events excluded by default.
- **"Meeting templates already exist"**: Duplicate detection prevents re-insertion. Remove existing templates from the note to re-sync (see Re-sync workflow).
- **Cortex context missing**: VPN must be connected. Check `pending_calendar_context.json` for queued items.
- **Focus blocks fallback**: When VPN is down, generates simple gap-based blocks without Cortex.
- **Focus events not auto-declining**: Ensure `eventType` is `focusTime`. Regular events won't auto-decline.
- **Daily note not found**: Create the note first. Calendar sync does not create daily notes.
- **MCP auth issue**: Re-run `node ~/.snowflake/cortex/.mcp-servers/google-workspace/dist/bin/cli.js --auth`

## Integration with Other Workflows

- **Evening wrapup** (Steps 11-13): Uses calendar tools as part of tomorrow planning
- **Daily automation**: Morning LaunchAgent uses `calendar_sync.py` and `focus_block_generator.py`
- **Email integration**: Operates independently but both write to the same daily note sections
