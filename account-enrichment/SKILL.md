---
name: account-enrichment
description: "Enrich accounts_index.json with SFDC data from daily note meetings. Use when: enriching accounts, updating account info, looking up accounts, syncing account data. Triggers: enrich accounts, update account info, account lookup, enrich accounts from meetings, lookup meeting accounts, sync account data."
---

# Account Enrichment Workflow

## Overview

Parses meeting headers from today's daily note, identifies accounts, queries SFDC for account and use case information, and creates or updates entries in `/Users/jbennett/notes/afe-notes/accounts_index.json`. Designed to run independently — not tied to daily wrap-up.

## Workflow

### Step 1: Parse Daily Note for Account References

- Scan meeting header lines matching `#### [Account/Title] - [Time]` patterns
- Extract `**Account**:` fields from within meeting sections
- Extract `**[Account Name]**` references from Today's Focus and Pending Action Items
- Deduplicate the account list

### Step 2: Match Against `/Users/jbennett/notes/afe-notes/accounts_index.json`

Categorize into:

- **Existing accounts**: Already in the index — will be enriched/updated
- **New accounts**: Not in the index — will be created

### Step 3: Query SFDC

**Primary source**: `SALES.RAVEN.SDA_USE_CASE_VIEW`

```sql
SELECT ACCOUNT_NAME, SALESFORCE_ACCOUNT_ID, USE_CASE_NAME, USE_CASE_ID,
       USE_CASE_STAGE, USE_CASE_STATUS, PRIORITIZED_FEATURE, REGION,
       SUB_REGION, DISTRICT, OWNER_NAME, OWNER_EMAIL
FROM SALES.RAVEN.SDA_USE_CASE_VIEW
WHERE ACCOUNT_NAME ILIKE '%<account_name>%'
  AND USE_CASE_STATUS != 'Not In Pursuit'
```

**Fallback**: `FIVETRAN.SALESFORCE.ACCOUNT` where `NAME ILIKE '%<account_name>%' AND _FIVETRAN_DELETED = FALSE`

**Team membership**: `FIVETRAN.SALESFORCE.USE_CASE_TEAM_C` — check `USER_C IN ('005VI00000fP81BYAS', '005VI00000ZaTDqYAN') AND _FIVETRAN_DELETED = FALSE`

### Step 4: Update Existing Accounts

- Update use case entries with current stage, status, prioritized_feature
- Update jon_on_team and needs_team_add flags
- Add any new use cases discovered
- Update salesforce_account_link if empty
- Preserve existing fields not sourced from SFDC (aliases, email_domains, notes, account_docs)

### Step 5: Auto-Create New Accounts

Generate key (lowercase, underscores for spaces) and populate:

```json
{
  "display_name": "[ACCOUNT_NAME from SFDC]",
  "aliases": ["[lowercase variant]"],
  "email_domains": [],
  "salesforce_account_link": "https://snowforce.lightning.force.com/lightning/r/Account/[SALESFORCE_ACCOUNT_ID]/view",
  "use_cases": [{
    "name": "[USE_CASE_NAME]",
    "id": "[USE_CASE_ID]",
    "link": "https://snowforce.lightning.force.com/lightning/r/vh__Deliverable__c/[USE_CASE_ID]/view",
    "status": "active",
    "stage": "[USE_CASE_STAGE]",
    "prioritized_feature": "[PRIORITIZED_FEATURE]",
    "jon_on_team": true/false,
    "needs_team_add": true/false
  }],
  "account_docs": [],
  "notes": "[Brief context from meeting header]",
  "region": "[REGION or SUB_REGION]"
}
```

For accounts not found in SFDC, create a minimal stub with empty use_cases and note "New account — not yet found in SFDC. Verify account name."

**⚠️ STOP**: Present summary for review.

### Step 6: Present Summary

```markdown
## Account Enrichment Summary

### Updated Accounts ([N])

| Account | Use Cases | Stage | Jon on Team | Changes |
|---------|-----------|-------|-------------|---------|
| [Name]  | [UC Name] | [Stage] | ✅ / ❌ | [What changed] |

### New Accounts Created ([N])

| Account | SFDC Match | Use Cases Found | Action Needed |
|---------|------------|-----------------|---------------|
| [Name]  | ✅ / ❌   | [Count]         | [e.g., Add email domains, verify name] |

### Not Found in SFDC ([N])

| Account (from meeting) | Suggested Search | Action |
|------------------------|------------------|--------|
| [Name]                 | [Fuzzy match suggestions] | Verify account name and retry |
```

### Post-Enrichment Actions

1. Save updated `/Users/jbennett/notes/afe-notes/accounts_index.json`
2. For new accounts with `needs_team_add: true`, remind user to add to SFDC Use Case team with role "SE - Workload FCTO"
3. For accounts not found in SFDC, suggest verifying the account name
4. **Do NOT** run archive update scripts — that happens during daily wrap-up only

## Fuzzy Matching Guidelines

- **Try common variations**: Remove "The", "Inc", "LLC", "Corp"; try abbreviations
- **Search with partial name**: Use the most distinctive word
- **Check FIVETRAN.SALESFORCE.ACCOUNT** as broader search
- **Present near-matches**: Show candidates for user confirmation
- **Never auto-link an ambiguous match**: If multiple match, present options and ask

## Link Formats

- **Salesforce Account**: `https://snowforce.lightning.force.com/lightning/r/Account/[SALESFORCE_ACCOUNT_ID]/view`
- **Use Case**: `https://snowforce.lightning.force.com/lightning/r/vh__Deliverable__c/[USE_CASE_ID]/view`

## Stopping Points

- ✋ Step 5: Present summary before saving changes

## Output

Updated `/Users/jbennett/notes/afe-notes/accounts_index.json` with enriched account and use case data from SFDC.
