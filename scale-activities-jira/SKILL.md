---
name: scale-activities-jira
description: "Track scale activities (demos, blogs, reference architectures, field enablement) in Jira project 'Data Engineering AFEs'. Use when: creating Jira tickets for scale work, logging scale activities, tracking enablement in Jira. Triggers: create scale jira, log scale activity, track enablement in jira, scale activity jira, move to jira backlog."
---

# Scale Activities Jira Workflow

## Overview

All scale activities (demos, blogs, reference architectures, field enablement, recordings) should be tracked in Jira project "Data Engineering AFEs" per the FY27 Annual Plan.

## Workflow

### Step 1: Identify Scale-Eligible Items

Scan Pending Action Items → Internal/Enablement section for:

- Demo creation tasks (e.g., "MySQL CDC Demo", "Kafka to Iceberg with OpenFlow")
- Video recording tasks
- Reference architecture documentation
- Field enablement content
- Blog posts or pitch decks

### Step 2: Prepare Jira Ticket Details

For each item:

```markdown
**Summary**: [Clear title of the scale activity]
**Project**: Data Engineering AFEs
**Type**: [Asset or Field Enablement]
**Description**: [What will be created and its purpose]
**Business Sponsor**: [PM, Enablement, DevRel, or Innovation Showcase contact]
**Target Delivery Date**: [Estimated completion]
**Status**: [Backlog / In Progress / Done]
```

**⚠️ STOP**: Present ticket details for review before creating.

### Step 3: Track in Pending Action Items

When items from Internal/Enablement backlog are moved to Jira:

- Add Jira ticket number after the score: `- **[32]** [JIRA-XXX] Task description *(Added: MM/DD)*`
- When Jira ticket is closed, mark the Pending Action Item as complete with strikethrough

### Step 4: Close Jira Tickets

When closing a ticket, ensure:

- Link to the asset (blog, document, deck, recording) is included
- Status is updated to Done
- Business Sponsor field is populated

## Scale Activity Types

- **Assets**: Blogs, Pitch Decks, Reference Architectures, Demos, Quickstarts, HoLs
- **Field Enablement**: Office Hours, DEmystified, DE College, Recordings

## Integration with Monthly Scale Meeting

Before the Monthly AFE DE Team Scale Meeting:

- Review Jira backlog for unassigned items
- Update status on in-progress items
- Prepare to share completed items

## Stopping Points

- ✋ Step 2: Present ticket details for review

## Output

Jira tickets created in "Data Engineering AFEs" project, linked to Pending Action Items.
