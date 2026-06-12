---
name: topic-research
description: "Research unfamiliar topics and compile findings into daily notes. Use when: learning a new technology, investigating a concept, researching a product, or exploring a topic for the first time. Triggers: research, learn about, what is, investigate, explore topic, deep dive, study, look into, familiarize."
---

# Topic Research Assistant

Research unfamiliar topics using Snowflake documentation, internal company knowledge (Glean), public web sources, and internal code repositories. Compile findings into the current day's daily note under the Learning & Research section.

## File Paths

- **Daily Notes**: `/Users/jbennett/notes/afe-notes/daily_notes/[YYYY-MM-DD].md`
- **Section Target**: `### Learning & Research` (under `## Notes & Insights`)
- **Secondary Target**: `## Questions to Explore` (for unresolved questions)

## Workflow

### Step 1: Identify the Research Topic

**Goal:** Clarify what the user wants to learn and why.

**Actions:**

1. **Parse** the user's request to extract:
   - **Topic**: The subject to research (e.g., "VStream API", "Iceberg REST catalog", "Kafka Connect SMTs")
   - **Context**: Why they need this (e.g., customer engagement, technical assessment, enablement)
   - **Account** (if applicable): Which customer engagement this relates to

2. **If the topic or context is unclear**, ask the user:
   - What specific aspect of this topic are you most interested in?
   - Is this for a specific customer engagement or general knowledge?

3. **If an account is identified**, note the exact account name (matching `accounts_index.json` naming). This will be added to the research brief so the archiver routes it to the correct account archive.

**Output:** Clear topic statement, research context, and account name (if applicable).

### Step 2: Multi-Source Research

**Goal:** Gather information from all available sources in parallel.

**Actions:**

Run the following searches **in parallel** (batch tool calls):

1. **Snowflake Documentation** (`snowflake_product_docs`):
   - Search for the topic and closely related terms
   - Look for architecture docs, quickstarts, and feature references
   - Check for GA/preview/roadmap status if it's a Snowflake feature

2. **Glean Search** (`mcp_glean_search` / `mcp_glean_chat`):
   - Search for internal knowledge: field guides, engineering docs, Slack discussions
   - Look for prior customer engagements with the same topic
   - Check for internal best practices or known limitations

3. **Web Search** (`web_search`):
   - Search for the topic with current year context
   - Look for official documentation, blog posts, and architecture overviews
   - Find comparisons, benchmarks, or community discussions

4. **Codebase Search** (`mcp_glean_code_search`):
   - Search for internal implementations or examples
   - Look for relevant connectors, integrations, or reference architectures

**After searches complete:**

5. **Read** the most relevant results using `web_fetch` or `mcp_glean_read_document` for deeper context on the top 2-3 sources.

**Output:** Raw research findings from all sources.

### Step 3: Synthesize and Organize

**Goal:** Compile findings into a structured research brief.

**Actions:**

1. **Organize** findings into this structure:

```markdown
#### [Topic Name] — [Brief Context]

**Account:** [Account Name] *(include this line ONLY if research is for a specific account — use the exact account name from accounts_index.json so the archiver routes this to the correct account archive file)*

- **What it is**: 1-2 sentence definition/explanation
- **How it works**: Key architectural or technical details (3-5 bullets)
- **Relevance to Snowflake/OpenFlow**: How this relates to our ecosystem
- **Current status**: GA, preview, third-party, roadmap, etc.
- **Key takeaways**: 2-3 actionable insights for the user's context
- **Sources**: Links to the most useful references consulted

**Open Questions:**
- [Any unresolved questions discovered during research]
```

2. **Adapt depth** based on available information:
   - If the topic is well-documented, include comparisons and tradeoffs
   - If the topic is niche, note gaps in available information
   - If customer-relevant, include specific implications for their use case

**Output:** Formatted research brief ready for insertion.

### Step 4: Present Findings for Review

**Goal:** Get user approval before writing to the daily note.

**Actions:**

1. **Present** the compiled research brief to the user
2. **Highlight** any open questions or areas where information was limited

**MANDATORY STOPPING POINT**: Wait for user to review findings.

The user may:
- **Approve** → Proceed to Step 5
- **Request changes** → Revise the brief and re-present
- **Ask for deeper research** → Return to Step 2 with refined queries
- **Add their own context** → Incorporate and proceed

### Step 5: Write to Daily Note

**Goal:** Insert the research into today's daily note.

**Actions:**

1. **Read** today's daily note to find the `### Learning & Research` section
2. **Insert** the research brief under `### Learning & Research`
   - Place after any existing content in the section
   - Maintain blank lines around headings per markdown standards
3. **If open questions exist**, add them to `## Questions to Explore`:
   - Format: `- [question emoji] [Question text]`
   - Place after any existing questions
4. **Confirm** to the user what was added and where

**Output:** Updated daily note with research findings.

## Stopping Points

- Step 1 (if topic is unclear): Ask for clarification before researching
- Step 4 (mandatory): Present findings for review before writing to note

**Resume rule:** Upon user approval, proceed directly to Step 5 without re-asking.

## Error Handling

- **No Snowflake docs found**: Note this explicitly — the topic may not be a Snowflake feature
- **Glean returns no results**: Skip internal knowledge section, note that no prior art was found internally
- **Web search returns outdated info**: Flag the date of sources and note potential staleness
- **Topic is too broad**: Ask the user to narrow scope before proceeding with research

## Output

Research brief added to today's daily note under `### Learning & Research`, with any open questions added to `## Questions to Explore`.

## Success Criteria

- Research covers at least 2 of the 4 source types
- Brief follows the standard structure (What/How/Relevance/Status/Takeaways)
- Content is written to the correct section of today's daily note
- Open questions are captured in Questions to Explore
- Sources are cited with links
