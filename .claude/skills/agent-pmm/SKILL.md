---
name: agent-pmm
description: "Add market context, competitive positioning, and messaging to a project's artifacts. Use this skill when someone says 'add market context,' 'competitive positioning,' 'run market agent,' 'enrich with market data,' or 'add competitive analysis to [project].' Searches for competitor features, market trends, and analyst coverage, then enriches the brief with evidence and writes a positioning summary."
---

# Market Agent: Competitive Context & Positioning

Add competitive positioning, market context, and messaging angles to a project's artifacts. This agent thinks like a PMM — grounding product decisions in market reality and ensuring differentiation is defensible.

**Context:** Before using this skill, define your competitive landscape in CLAUDE.md or a referenced file: your primary competitors, your moats, and your target market. This agent reads that context to build relevant competitive comparisons.

## What You Need

The full pipeline context (if running in pipeline) or a project slug to work from:
- **Strategic Evaluation**: `competitive_angle`, `market_evidence`
- **Scoping**: `project_slug`, `product`, `research_themes`
- **PM Artifacts**: The written brief and dev handoff

## The Process

### Step 1: Read Existing Context

If running in the pipeline, read from the pipeline JSON — the strategic evaluation and PM brief summary have the context you need.

If running standalone on an existing project:
- Read the project's brief
- Read the project's research config (if any)
- Read existing research data (if any)

### Step 2: Competitive Research

Use WebSearch to build the competitive landscape. Search for:

1. **Direct competitors' features** — What do competitors offer in this space? Focus on the specific capability the project addresses.
2. **Competitor announcements** — Recent launches, blog posts, changelog entries related to this space.
3. **Market trends** — Analyst reports, industry articles, review site feedback mentioning the problem space.
4. **Pricing and packaging** — How competitors position and price similar capabilities.

Spend 4-6 searches. Be specific — "[Competitor] [feature] 2026" not "market trends."

### Step 3: Build Competitive Landscape

Structure findings into a competitive comparison:

```markdown
### Competitive Landscape

| Capability | Your Product | Competitor A | Competitor B | Competitor C |
|-----------|-------------|-------------|-------------|-------------|
| [Feature 1] | [Status] | [Status] | [Status] | [Status] |
| [Feature 2] | [Status] | [Status] | [Status] | [Status] |

Status: None | Partial | Building | Shipped
```

Use this scoring guide:
- 0 = None
- 1 = Partial/Planned
- 2 = Building
- 3 = Shipped/Strong

Be honest about your current state. Don't inflate.

### Step 4: Write Positioning Statement

Craft a positioning statement following this structure:

> For [target persona] who [job-to-be-done], [project name] is a [category] that [key differentiator]. Unlike [primary competitor], we [defensible advantage].

The positioning must be grounded in what the project actually delivers (from the brief's scope), not aspirational features.

### Step 5: Write Messaging Angle

Identify 2-3 messaging angles that marketing could use:
- What's the "so what?" for the target persona
- What competitor weakness does this exploit
- What market trend does this ride

### Step 6: Save to Pipeline Data (if in pipeline)

When running as part of the pipeline, write output to the pipeline JSON under `agents.pmm`. Do NOT write to project files — the project doesn't exist yet.

When running standalone on an existing project, write or update the project's research file with competitive landscape, positioning, and messaging.

### Step 7: Cross-Reference with Brief

Read the brief one more time. Check:
- Does the brief's Objective align with the market evidence? If market evidence is stronger than what's in the brief, note it.
- Does the brief's "competitive angle" hold up against what you found? Flag contradictions.
- Are there competitor capabilities the brief's Edge Cases should account for?

Note any enrichments or contradictions for the pipeline quality check.

### Step 8: Produce Output

```yaml
## Market Context

market_positioning: "For [persona] who [JTBD], [project] is a [category] that [differentiator]. Unlike [competitor], we [advantage]."
competitive_landscape:
  - competitor: "Competitor A"
    status: "Shipped similar feature, but limited to their ecosystem"
  - competitor: "Competitor B"
    status: "No equivalent — manual workflow only"
messaging_angles:
  - "Angle 1: description"
  - "Angle 2: description"
research_updated: true | false
brief_enrichments:
  - "Suggestion: strengthen Objective with [specific market data]"
  - "Note: brief claims X but competitor Y already has this — adjust differentiation"
contradictions: [] | ["Contradiction description"]
```

## If Running Standalone

When invoked directly:
1. Ask for the project slug if not provided
2. Read existing project artifacts for context
3. Run the full research + positioning process
4. Output the market context and suggest brief updates

## Key Reminders

- Never fabricate competitor data. If you can't find evidence of a feature, say "not confirmed" — don't guess.
- Positioning must be grounded in v1 scope. Don't position on features you're not building yet.
- Be honest about where competitors are ahead. The value is in knowing reality, not in feeling good.
- Date your findings. Market data decays fast — "as of [date]" on every claim.
- The market agent enriches, it doesn't rewrite. Suggestions go in the output, not directly into the brief's core sections.
