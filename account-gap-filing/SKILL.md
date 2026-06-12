---
name: account-gap-filing
description: "File account gaps in Vivun with context from account archives. Use when: filing product gaps, documenting account gaps, creating gap entries. Triggers: file account gap, create account gap, document account gap, open account gap, file a gap for [Account], need to file a gap."
---

# Account Gap Filing Workflow

## Workflow

### Step 1: Identify the Account

Ask for the account name if not specified in the user's request.

### Step 2: Pull Context from Account Archive

Read `archived_notes_by_account/[account].md`:

- Recent meeting notes and discussions
- Customer's goals and challenges
- Product limitations mentioned
- Business impact statements
- Existing product gap references

### Step 3: Check `/Users/jbennett/notes/afe-notes/accounts_index.json`

Look up:

- Active use cases related to this gap
- Salesforce account link
- Use case IDs for Vivun reference

### Step 4: Present Pre-filled Account Gap Summary

**⚠️ STOP**: Present the following for review before proceeding.

```markdown
## Account Gap Filing - [Account Name]

**Salesforce Account**: [Link from `/Users/jbennett/notes/afe-notes/accounts_index.json`]

**Related Use Case**: [Use Case Name] ([HD-XXXXX](link))

---

### Description

[Synthesized from archive: What the customer is trying to accomplish and what product capability is missing]

**Customer Goal**: [What they're trying to achieve]

**Missing Capability**: [What Snowflake can't currently do]

**Business Impact**: [How this affects their outcomes]

---

### Product Gap

- **Existing Gap**: [If referenced in archive, cite it; otherwise "None identified - Review Needed"]
- **Product Line**: Data Engineering
- **Suggested Gap Status**: Review Needed - Data Engineering

---

### Type

- [ ] **Account Breaker** - Cannot proceed without this capability
- [ ] **Account Challenge** - Significant friction but workarounds possible
- [ ] **Nice to Have** - Desired but not blocking

**Recommended Type**: [Based on archive context, with brief justification]

---

### Next Steps (Vivun Account Gaps)

1. Open SFDC Use Case: [Link]
2. Go to [Vivun Account Gaps](https://app.vivun.com/dashboard/list/account-gaps)
3. Click New+ and select: **[Account Name]**
4. Copy Description above into the gap description
5. Set Product Gap: [Suggested gap or "Review Needed - Data Engineering"]
6. Set Product Line: Data Engineering
7. Set Type: [Recommended type]
8. Select Use Case: [Use Case Name]
9. Click Create Gap
```

### Step 5: Post-Filing Actions

1. Add this to today's daily notes under "Product Gaps & Account Gaps"
2. Update the account archive with the gap filing reference
3. Confirm the gap type selection
4. Add a completed task to todays daily note

## Type Determination Logic

- **Account Breaker**: Customer explicitly cannot proceed; project blocked; competitive displacement risk
- **Account Challenge**: Significant pain with manual workarounds; delays but project continues; strong desire but not a blocker
- **Nice to Have**: Enhancement request; would improve experience but not impacting current work; mentioned in passing

## Context Extraction Guidelines

When reading the account archive, prioritize:

- **Technical limitations** mentioned in meetings (e.g., "Snowflake can't currently...")
- **Feature requests** from customer discussions
- **Workarounds** being used (indicates a gap exists)
- **Competitive mentions** (e.g., "Attunity can do this but...")
- **Urgency indicators** (timeline pressures, project blockers)
- **Business impact statements** (cost implications, delayed projects)

## Stopping Points

- ✋ Step 4: Present pre-filled gap summary for review
- ✋ Step 5: Confirm gap type and post-filing actions

## Output

Pre-filled Account Gap summary ready for Vivun entry.
