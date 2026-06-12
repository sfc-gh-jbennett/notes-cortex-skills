---
name: morning-briefing
description: "Morning productivity briefing: reads today's daily note, surfaces warehouse anomalies, pipeline hygiene risks, and top-scored action items into a Morning Briefing section. Use when: morning briefing, start of day, daily digest, what should I focus on today. Triggers: morning briefing, daily briefing, start my day, daily digest, morning summary, what do I have today."
---

# Morning Briefing Workflow

Generates a structured `## Morning Briefing` section and appends it to today's daily note. Safe to run unattended — read-only except for the append.

## Step 1: Locate Today's Note

Find today's daily note at `~/notes/afe-notes/daily_notes/YYYY-MM-DD.md` using today's date.

**Idempotency check:** If the file already contains `## Morning Briefing`, stop immediately — briefing already ran today.

## Step 2: Read Active Accounts

Read `~/notes/afe-notes/accounts_index.json`. Extract accounts where `status` is not `deep_storage` or `archived`. Build a list of account names for context.

## Step 3: Warehouse Anomaly Check

Invoke `$warehouse-consumption-anomaly` with prompt:
```
$warehouse-consumption-anomaly Check my book for anomalies and return the top 3 most severe findings as a brief bullet list.
```

Capture the result. If the skill fails or returns no anomalies, use: `- No anomalies detected`.

## Step 4: Pipeline Hygiene Check

Invoke `$opportunity-monitoring` with prompt:
```
$opportunity-monitoring Show me my opportunities that are out of compliance or stale. Return as a brief bullet list, max 5 items.
```

Capture the result. If the skill fails or returns nothing, use: `- No pipeline hygiene issues found`.

## Step 5: Surface Top Action Items

Read the `## Pending Action Items` section from today's daily note (carried over from yesterday by the automation).

Extract items that already have a score prefix `**[XX]**`. Sort descending by score. Take the top 3. If no scored items exist, take the first 3 unscored items.

## Step 6: Compose and Append

Build the following section and append it to the daily note **after the last existing `##` section** (or at the end of the file):

```markdown
## Morning Briefing

### Anomaly Watch
<anomaly bullet list from Step 3>

### Pipeline Hygiene
<hygiene bullet list from Step 4>

### Top Action Items
<top 3 action items from Step 5>
```

Confirm to the user: "Morning briefing appended to [date].md"
