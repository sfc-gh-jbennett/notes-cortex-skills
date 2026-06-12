---
name: email-integration
description: "Automated email processing system that syncs Gmail communications with daily notes. Use when: syncing emails, processing emails, checking email, merging meeting summaries. Triggers: sync emails, process emails, check my email, update from email, merge meeting summaries."
---

# Email Integration

Two modes: **interactive queries** use the Google Workspace MCP for direct Gmail access in agent sessions. **Full automation** uses Python scripts (runs hourly via LaunchAgent — unchanged).

## Interactive Queries (Agent Sessions)

For ad-hoc email lookups during a session, use MCP tools directly — no Python required:

| Need | Tool |
|------|------|
| Recent unread emails | `mcp_google-worksp_list_emails` (labelIds: `["INBOX", "UNREAD"]`) |
| Search by keyword/sender | `mcp_google-worksp_search_emails` (query: `"from:customer@example.com"`) |
| Read a specific email | `mcp_google-worksp_read_email` (messageId from list result) |
| Find meeting follow-ups | `mcp_google-worksp_search_emails` (query: `"subject:follow-up after:YYYY/MM/DD"`) |

For context enrichment during evening wrap-up or note review, use `mcp_google-worksp_search_emails` to pull emails related to a specific account or meeting before updating notes.

## Automation Commands

```bash
# Automation management
/Users/jbennett/notes/afe-note-generator/scripts/email_integration/manage_email_automation.sh start|stop|status

# Manual sync
python3 /Users/jbennett/notes/afe-note-generator/scripts/email_integration/email_sync.py

# Verbose manual sync
python3 /Users/jbennett/notes/afe-note-generator/scripts/email_integration/email_sync.py --verbose
```

## What the Scripts Handle Automatically

- Gmail IMAP fetch with duplicate detection via state tracking
- Email classification: customer, internal, AI meeting summaries
- Account matching against `/Users/jbennett/notes/afe-notes/accounts_index.json`
- AI summarization via Cortex LLM
- Conservative action item extraction (ownership-aware)
- Meeting summary merge (preserves manual notes, appends AI summary)
- Insert into daily note sections with duplicate detection

## Configuration

- **Email config**: `/Users/jbennett/notes/afe-note-generator/config/email_config.json`
- **State file**: `/Users/jbennett/notes/afe-note-generator/config/email_state.json`
- **Logs**: `/Users/jbennett/notes/afe-note-generator/logs/email_integration.log`

## Troubleshooting

- **IMAP connection failure**: Check app password in system keychain (`gmail-app-password`)
- **Meeting summary not merged**: Check logs for match score — may need to lower `fuzzy_threshold` in config
- **Account not matched**: Add aliases or email domains to account entry in `/Users/jbennett/notes/afe-notes/accounts_index.json`
- **Emails not appearing**: Run `status` command to verify automation is running; check `email_state.json` for `last_processed` timestamp
- **Duplicate emails**: State file tracks processed message IDs — delete `email_state.json` to reprocess (will re-fetch all)

## Integration with Evening Planning

During daily wrap-up, review email-generated content in daily notes:

- Verify action items extracted correctly
- New email-extracted items are added with `**[--]**` unscored placeholder — they'll be scored during the next scoring pass
- Move important items to Tomorrow's Priorities
- Account notes archived automatically by `/Users/jbennett/notes/afe-note-generator/scripts/daily_operations/account_notes_extractor.py`
