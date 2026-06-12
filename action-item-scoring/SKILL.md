---
name: action-item-scoring
description: "Score and prioritize pending action items using a weighted rubric. Use when: prioritizing action items, scoring tasks, ranking to-dos, deciding what to work on next, triaging backlog. Triggers: score action items, prioritize items, rank my tasks, triage backlog, what should I work on, priority scoring."
---

# Action Item Scoring

Score all Pending Action Items (customer + internal) using a weighted 0–100 rubric to objectively prioritize work.

## Scoring Rubric

### Dimensions & Weights

| Dimension | Weight | What It Measures |
|---|---|---|
| **Urgency** | 30% | Time pressure: deadlines, item age, SLAs |
| **Customer Impact** | 30% | Revenue risk, relationship health, deal stage |
| **Team Impact** | 20% | Blocking colleagues, org visibility, leadership asks |
| **Effort (inverted)** | 20% | Quick wins score higher; heavy lifts score lower |

### Urgency (U: 0–10)

| Score | Criteria |
|---|---|
| 10 | Overdue or deadline today/tomorrow |
| 8 | Deadline this week; item > 3 weeks old |
| 6 | Deadline next week; item 2–3 weeks old |
| 4 | No hard deadline; item 1–2 weeks old |
| 2 | Soft timeline; item < 1 week old |
| 0 | No deadline, no time sensitivity |

### Customer Impact (C: 0–10)

| Score | Criteria |
|---|---|
| 10 | Active escalation / SEV1 / deal at risk |
| 8 | Customer blocked; POC/eval in progress |
| 6 | Customer waiting on deliverable; active use case |
| 4 | Proactive follow-up; relationship maintenance |
| 2 | Internal prep for future customer engagement |
| 0 | No customer connection (pure internal) |

### Team Impact (T: 0–10)

| Score | Criteria |
|---|---|
| 10 | Blocking multiple teammates or leadership ask |
| 8 | Blocking one person; high org visibility |
| 6 | Expected deliverable for team (perf review, SFDC hygiene) |
| 4 | Enablement content others will use |
| 2 | Nice-to-have for team; low visibility |
| 0 | Solo task, no dependencies |

### Effort — Inverted (E: 0–10)

| Score | Criteria |
|---|---|
| 10 | < 15 min (quick reply, SFDC validation click) |
| 8 | 15–30 min (short research, file a gap) |
| 6 | 30–60 min (targeted research, prep) |
| 4 | 1–2 hours (demo prep, deep analysis) |
| 2 | 2–4 hours (complex POC, multi-step) |
| 0 | 4+ hours / multi-day effort |

### Formula

```
Score = (U × 3) + (C × 3) + (T × 2) + (E × 2)
```

Max = 100.

### Priority Tiers

| Tier | Score | Action |
|---|---|---|
| **P0 — Critical** | 80–100 | Do today, first thing |
| **P1 — High** | 60–79 | Do this week, high priority |
| **P2 — Medium** | 40–59 | Schedule this week or next |
| **P3 — Low** | 20–39 | Backlog — do when time allows |
| **P4 — Park** | 0–19 | Revisit in 2+ weeks or drop |

## Workflow

### Step 1: Locate Today's Note

Read the current daily note. Identify the `## 📋 Pending Action Items` section with both:
- `### Customer Action Items`
- `### Internal/Enablement Items`

### Step 2: Filter Out Non-Actionable Items

Before scoring, remove items that are **calendar events disguised as action items**. These inflate scores and clutter the backlog.

**Remove items matching these patterns:**
- "Join [meeting/call/standup/sync]"
- "Attend [meeting/session/workshop]"
- "Be on the [call/bridge]"
- Any item where the only action is **being present** at a scheduled event

**The test**: Does this item produce a deliverable or require work beyond showing up? If not, remove it from Pending Action Items entirely. Do not score it.

**Flag removed items** to the user: "Removed X meeting-attendance items that aren't real action items."

### Step 3: Score Each Item

For every item in both sections:

1. Parse the `*(Added: MM/DD)*` date to calculate item age from today
2. Assign U, C, T, E scores using the rubric above
3. Compute: `Score = (U × 3) + (C × 3) + (T × 2) + (E × 2)`
4. Assign tier (P0–P4)

**Heuristics for common AFE item types:**

| Item Type | Typical U | Typical C | Typical T | Typical E |
|---|---|---|---|---|
| SFDC validation task | 4–6 | 4 | 6 | 10 |
| Customer follow-up email | 4–6 | 6 | 2 | 8 |
| Escalated case monitoring | 8 | 10 | 6 | 8 |
| Demo prep | 6–8 | 6–8 | 2 | 4 |
| Product gap filing | 4 | 4 | 4 | 8 |
| Enablement video/demo recording | 2 | 0–2 | 4 | 2 |
| Perf review / self-assessment | varies | 0 | 6–8 | 4 |
| Architecture review prep | 6 | 8 | 4 | 4 |

### Step 3: Present Scored Results

Present a sorted table (highest score first):

```markdown
### Scored Action Items — [DATE]

| # | Score | Tier | Item | U | C | T | E |
|---|---|---|---|---|---|---|---|
| 1 | 84 | P0 | [OAM Quant] Monitor escalated case | 8 | 10 | 6 | 8 |
| 2 | 64 | P1 | [CenterPoint] Node scaling analysis | 6 | 8 | 4 | 4 |
| ... | | | | | | | |
```

After the table, provide:
- **P0 items**: Flag as "do today"
- **Quick wins**: Items with E ≥ 8 and Score ≥ 40 — good for filling 15–30 min gaps
- **Stale items**: Items > 4 weeks old regardless of score — flag for review (complete, delegate, or drop)

**⚠️ STOP**: Present scored table for user review before any reordering.

### Step 4: Write Scores Inline and Sort

Rewrite the `## 📋 Pending Action Items` section:

1. **Prepend score** to each item using the canonical format
2. **Sort by score** (highest first) within each subsection

**Canonical scored format:**

```markdown
- **[84]** **[OAM Quant]** Monitor Case#01290513 — escalated *(Added: 03/16)*
- **[64]** **[CenterPoint]** Node scaling analysis *(Added: 02/27)*
```

**For newly added items** (not yet scored): use `**[--]**` as placeholder:

```markdown
- **[--]** **[Motorola Solutions]** Check sandbox environment availability *(Added: 03/25)*
```

**Sort order**: Highest score first. Unscored `[--]` items go at the bottom of their subsection.

**⚠️ STOP**: Present updated section for approval before writing to file.

### Step 5: Update Scores on Existing Items (Re-scoring)

When re-scoring items that already have inline scores:

1. Replace the old `**[XX]**` prefix with the new score
2. Re-sort by new scores
3. Flag any items whose score changed significantly (±15 points)

## Stopping Points

- ✋ After Step 3: Present scored table for review
- ✋ After Step 4: Present reordered section before writing to file
- ✋ If any items are ambiguous (unclear deadline, unknown customer status): ask user

## Output

- Sorted, scored action items with inline `**[XX]**` prefix in daily note
- Tier assignments (P0–P4)
- Quick win and stale item callouts
