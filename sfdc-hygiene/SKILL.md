---
name: sfdc-hygiene
description: "Verify SFDC Use Cases are properly configured per FY27 Annual Plan. Use when: checking Use Case setup, running SFDC hygiene audits, verifying team membership and tags. Triggers: SFDC hygiene check, check Use Case setup, SFDC checklist, Use Case hygiene, use case team audit, check my use case teams, DE tag audit."
---

# SFDC Hygiene Workflow

## Overview

Ensures SFDC Use Cases are properly configured per FY27 Annual Plan requirements. Run when starting a new engagement or during weekly reviews.

## Workflow

### Step 1: Identify Active Use Cases

- Read `/Users/jbennett/notes/afe-notes/accounts_index.json` for all active accounts
- Query `SALES.RAVEN.SDA_USE_CASE_VIEW` for current use case data
- Filter to Use Cases where `USE_CASE_STATUS` is NOT "Not In Pursuit"
- Filter to Use Cases with DE tags in `PRIORITIZED_FEATURE`

### Step 2: Run Checklist for Each Active Use Case

**1. Use Case Team Membership**:

- [ ] Added yourself with Team Role = "SE - Workload FCTO"
- [ ] For Acquisitions: Also added to Opportunity Use Case team for Cap1 Opportunities without a Use Case
- Check via `FIVETRAN.SALESFORCE.USE_CASE_TEAM_C` where `USER_C IN ('005VI00000fP81BYAS', '005VI00000ZaTDqYAN')`

**2. Prioritized Features Tagged**:

- [ ] Appropriate "DE - xxxxx" features added
- PSS-Aligned focus features: "DE - Openflow", "DE - Snowpipe Streaming", "DE - Iceberg"
- Other DE features: "DE - Snowpark", "DE - Dynamic Tables", "DE - DevOps"

**3. MEDDPICC Fields** (during qualification):

- [ ] **M**etrics: Business impact / success criteria documented
- [ ] **E**conomic Buyer: Identified and documented
- [ ] **D**ecision Criteria: Technical and business criteria captured
- [ ] **D**ecision Process: Steps to decision documented
- [ ] **P**aper Process: Procurement/legal process identified
- [ ] **I**dentify Pain: Business pain clearly articulated
- [ ] **C**hampion: Internal champion identified
- [ ] **C**ompetition: Competitive landscape documented

**4. Specialist Comments**: Up to date (see `friday-sfdc-update` skill)

**5. Prioritized Account Tag**: For accounts on the quarterly focus list, verify "FY27 DE Top Account" tag is applied (coordinate with Mike Yeakle if needed)

**⚠️ STOP**: Present audit results.

### Step 3: Present Results

```markdown
## SFDC Hygiene Audit Results

### ✅ Passing ([N])

| Account | Use Case | Team | Features | Comments |
|---------|----------|------|----------|----------|

### ⚠️ Issues Found ([N])

| Account | Use Case | Issue | Fix |
|---------|----------|-------|-----|
| [Name]  | [UC]     | Missing team membership | Add with role "SE - Workload FCTO" |
| [Name]  | [UC]     | No DE feature tags | Add "DE - Openflow" |
```

## When to Run

- **New engagement**: Full checklist when first engaging on a Use Case
- **Weekly (Friday)**: Quick check during Friday SFDC update
- **Quarterly**: Full audit of all active Use Cases at quarter boundaries

## Integration

- **Account Gap Filing**: When filing a gap, also verify Prioritized Features and Specialist Comments
- **Evening Planning**: Friday wrap-up includes reminder to check team membership and features

## Stopping Points

- ✋ Step 2: Present audit results before user takes action

## Output

Audit report of SFDC Use Case configuration status with specific fix actions.
