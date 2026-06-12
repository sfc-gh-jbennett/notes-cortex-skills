---
name: pooled-afe-handover
description: "Generate a Knowledge Transfer Template when engaging a Pooled AFE on a Use Case. Use when: handing off to pooled AFE, knowledge transfer, engaging pooled resources. Triggers: hand off to pooled AFE, engage pooled AFE, knowledge transfer template, handover template, bring in pooled AFE, pooled AFE handover."
---

# Pooled AFE Handover Workflow

## Overview

When engaging a Pooled AFE on a Use Case that has evolved beyond OpenFlow/Iceberg/Streaming into Snowpark, Dynamic Tables, DevOps, etc., generate a structured Knowledge Transfer Template from account archive context.

## Workflow

### Step 1: Identify the Account and Use Case

Ask for the account name and Use Case if not specified.

### Step 2: Pull Context from Account Archive

Read `archived_notes_by_account/[region]/[account].md`:

- Recent meeting notes and technical discussions
- Technical environment details mentioned
- Known roadblocks and challenges
- Current milestone / POC status
- DE features already in play

### Step 3: Check `/Users/jbennett/notes/afe-notes/accounts_index.json`

Look up: Use Case ID and link, Salesforce account link, active use cases.

### Step 4: Generate Knowledge Transfer Template

**⚠️ STOP**: Present for review before user pastes into SFDC.

```markdown
## Prioritized Account Knowledge Transfer

### 1. Account & Use Case Summary

- **Account Name**: [From `/Users/jbennett/notes/afe-notes/accounts_index.json`]
- **Use Case Link**: [HD-XXXXX link from `/Users/jbennett/notes/afe-notes/accounts_index.json`]
- **Use Case Goal**: [Synthesized from archive - high level summary]
- **Current Milestone**: [e.g., Advanced Demo complete, POC environment configured]
- **DE Features in Play**: [e.g., Openflow, Snowpipe Streaming v2, Iceberg]
- **POC Plan**: [Link if exists, or "TBD"]

### 2. Need for Pooled AFE

- **Summary**: [Describe the specific moment where the use case evolved beyond PSS stack]
- **Specific DE Needs**: [e.g., Performance tuning of Dynamic Tables, CI/CD for Snowpark]

### 3. Customer Technical Environment

- **Upstream/Downstream Systems**: [e.g., S3, Kafka, Airflow]
- **Data Profiles**: [Volume, Frequency, Format if mentioned]
- **Known Roadblocks**: [e.g., Security hurdles, library dependencies, performance bottlenecks]
- **Architecture Diagrams**: [Links if available]

### 4. Action Plan & Logistics

- **Next Scheduled Meeting**: [From recent meeting notes or calendar]
- **Role of Pooled AFE in next call**: [Suggested based on context]
- **Desired Outcome**: [What we're looking for]
```

## Context Extraction Guidelines

When reading the account archive, prioritize:

- Technical architecture details (source systems, target systems, data flow)
- Data volumes and latency requirements
- Security and networking constraints
- Product gaps or limitations encountered
- Customer's business drivers and timelines
- What has already been demonstrated or proven

## Stopping Points

- ✋ Step 4: Present template for review before user copies to SFDC

## Output

Structured Knowledge Transfer Template ready for SFDC Use Case "Specialist Comments" field.
