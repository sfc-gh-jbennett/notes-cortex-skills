---
name: weekly-summary
description: "Generate weekly summary by analyzing daily notes. Use when: summarizing the week, filling weekly summary template, analyzing weekly notes. Triggers: summarize week, fill weekly summary, analyze weekly notes, complete weekly summary, AI summarize week."
---

# Weekly Summary Workflow

## Workflow

### Step 1: Identify Files

1. Locate the weekly summary file currently open or most recent in `weekly_notes/`
2. Locate the Daily Notes Reference section at the bottom of the file
3. Read all referenced daily notes (Monday through Friday)

### Step 2: Analyze Daily Notes

Focus on these areas:

**Week Overview**:

- Connect related items across multiple days to show progression
- Prioritize high-impact content and significant achievements
- Identify recurring themes or evolving situations

**Technical Insights & Learnings**:

- Synthesize important technical discoveries and "aha moments"
- Identify patterns in data engineering work (pipelines, architecture, tools)
- Note competitive insights and partner technology updates
- Document questions explored and answered throughout the week

**AFE Core Objectives Analysis**:

- **Customer Consumption Impact**: Use Case wins, go-lives, consumption drivers, advisory contributions, ACV impact
- **Product Feedback Contributions**: PM collaboration, roadmap influence, engineering input, feature adoption
- **Knowledge Scaling & Enablement**: Enablement activities, GTM content creation, external evangelism

**Operational Metrics**:

- **Product Gaps & Account Gaps**: Gaps identified during customer interactions, gap types, Vivun items needed

### Step 3: Fill Template Sections

Fill in all empty sections in the summary template with synthesized content:

1. Week Overview (2-3 sentences)
2. Key Accomplishments (bullet points)
3. Technical Insights
4. Decisions Made (with rationale)
5. Challenges Encountered (with solutions/status)
6. Next Week Priorities
7. Questions to Explore
8. Data Engineering Highlights
9. SFDC Specialist Comments (carried over verbatim from Friday's daily note)

**⚠️ STOP**: Present completed summary for review.

### Step 4: Post-Analysis Actions

1. Clean up the Daily Notes Reference section
2. Verify markdown formatting standards (blank lines around headings/lists)
3. Verify the "SFDC Specialist Comments" section was included — if Friday's note contains a "### SFDC Specialist Comments" section, copy it verbatim into the weekly summary
4. **Quarter-end check**: If last week of a quarter, remind about Win Report deliverable (2 Win Reports due — see `win-reports` skill)

## Content Processing Guidelines

- **Synthesize, don't just list**: Combine related items and find patterns
- **Prioritize impact**: Focus on items with significant business/technical impact
- **Maintain context**: Include enough background so the summary stands alone
- **Be concise but complete**: Aim for clarity and brevity
- **Extract questions**: Identify unresolved questions needing attention

## Stopping Points

- ✋ After Step 3: Present completed summary for review before finalizing

## Output

Completed weekly summary file with all sections filled, following markdown formatting standards.
