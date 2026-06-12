---
name: win-reports
description: "Generate quarterly Win Reports for Use Cases that reached Won stage. Use when: quarterly win reports, updating win deck, generating win slides. Triggers: quarterly win reports, generate win reports, win deck update, FY27 win reports, update win deck."
---

# Win Report Quarterly Workflow

## Overview

Every quarter, submit 2 Win Reports for Use Cases that moved to Won stage (Stage 4-7) with a Decision Date in that quarter. Uses the "AFE-DE-Win-Report" CoCo Skill to auto-generate slides.

## Workflow

### Step 1: Identify Eligible Use Cases

1. Scan `/Users/jbennett/notes/afe-notes/accounts_index.json` and account archives for Use Cases that reached Won stage this quarter
2. Filter to Use Cases where Jon was personally involved
3. Prioritize Use Cases with strong technical stories and reference architecture value

### Step 2: Select 2 Win Reports

Selection criteria:

- Prefer diversity in features (e.g., one OpenFlow, one Streaming or Iceberg)
- Prefer diversity in customer segments/industries
- Prefer Use Cases with clear business impact metrics

**⚠️ STOP**: Present candidate list for user to select/approve.

### Step 3: Generate Win Reports

For each selected Win Report:

1. Gather the Use Case Number from SFDC
2. Run the "AFE-DE-Win-Report" CoCo Skill with inputs: Use Case Number + "Jon Bennett"
3. The skill generates 3 HTML slides + PPTX file locally
4. Review generated content for accuracy against account archives

### Step 4: Add to Win Deck

1. Add slides to FY27 AFE DE Win Reports Reference Architectures deck
2. Include Speaker Notes (makes content searchable)

### Step 5: Track in Quarterly Accomplishments

Add Win Reports to the quarterly accomplishments file under the appropriate section.

## Quarterly Timeline

- **Week 1 of new quarter**: Identify eligible Use Cases from prior quarter
- **Week 2**: Generate Win Reports using CoCo Skill, review content
- **Week 3**: Add to Win Deck and share with team

## Integration

When generating quarterly accomplishments or weekly summaries at quarter-end, automatically check:

- Were 2 Win Reports submitted this quarter?
- If not, flag as an outstanding deliverable

## Stopping Points

- ✋ Step 2: Present candidate list for selection
- ✋ Step 3: Review generated content for accuracy

## Output

2 Win Report slide decks added to the FY27 Win Deck, tracked in quarterly accomplishments.
