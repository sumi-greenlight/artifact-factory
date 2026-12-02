---
name: quality-loop
description: "Run the cyclic quality loop on an artifact — evaluate, diagnose, research, revise, re-evaluate until the grade threshold is met or guardrails trigger. Use when someone says 'quality loop on [artifact],' 'improve this brief,' 'get this to grade A,' 'loop on this,' or called automatically by pitch-idea and agent-pm after initial drafts."
---

# Quality Loop: Cyclic Artifact Improvement

Run a cyclic evaluate → diagnose → research → revise → re-evaluate loop on an artifact until it meets the target grade, hits max cycles, or plateaus.

**This is the engine.** It replaces all ad-hoc review loops with a single, disciplined cycle that tracks score progression and stops intelligently.

## How to Run

Input:
- **Artifact path** — the file to improve
- **Artifact type** — `mission-brief` or `dev-handoff`
- **Target grade** — default `A` (configurable: A+, A, B+, B)
- **Max cycles** — default `5`

## The Cycle

```
    ┌─────────────────┐
    │    EVALUATE      │ ← Run evaluate-artifact skill
    │    (scorecard)   │   Produces JSON scorecard
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  CHECK GATES     │ ← Threshold? Max cycles? Plateau?
    │                  │   Grade cap stuck?
    └────────┬────────┘
             │
        Stop? ──── Yes ──→ Output final result
             │
             No
             │
             ▼
    ┌─────────────────┐
    │   DIAGNOSE       │ ← From scorecard: what's weakest?
    │                  │   What specific context is missing?
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │  CONTEXT FETCH   │ ← WebSearch, read repo files,
    │                  │   pull data — targeted, not broad
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │    REVISE        │ ← Rewrite ONLY weak sections
    │                  │   Preserve strong sections
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │      LOG         │ ← Record cycle data
    │                  │   Update score progression
    └────────┬────────┘
             │
             └──── Loop back to EVALUATE
```

## The Process

### Step 1: Initialize

```
Print:
## Quality Loop: Starting

**Artifact:** {path}
**Type:** {type}
**Target grade:** {target}
**Max cycles:** {max}
```

Set cycle counter to 0. Initialize empty score progression array.

### Step 2a: VERIFY (deterministic)

Run the `verify-artifact` skill on the current artifact. This runs mechanical pass/fail checks: frontmatter schema, section completeness, placeholder detection, evidence signals, anti-pattern detection, cross-reference integrity, formatting hygiene, source citation, and consistency gate.

**If verify FAILS:**
- Print the verify report (which checks failed, line numbers, what to fix)
- Skip Step 2b (evaluate-artifact) — don't waste tokens on subjective grading when structural issues exist
- Go straight to Step 4 (DIAGNOSE) using the verify failures as the diagnosis. These are mechanical fixes, not judgment calls.
- The "primary blocker" is always the first failing check.

**If verify PASSES:**
- Print: `### Verify: PASS — proceeding to subjective evaluation`
- Continue to Step 2b.

### Step 2b: EVALUATE (subjective)

Run the `evaluate-artifact` skill on the current artifact. This produces a JSON scorecard with:
- Section scores
- Dimension scores
- Grade caps
- Overall grade + score
- Diagnosis (weakest sections, missing context, suggested actions)

Print the scorecard summary table.

### Step 3: CHECK GATES

Check stopping conditions in this order:

**Gate 1 — Threshold met:**
If `finalGrade >= targetGrade` → STOP with reason `threshold_met`.
```
Print:
### Grade {finalGrade} meets target {targetGrade}
Cycles: {count} | Score progression: {scores}
```

**Gate 2 — Grade cap stuck:**
If the grade cap is active AND the cap is caused by something that needs human input (missing supporters, missing prototype, missing team names) AND the uncapped grade already meets the target → STOP with reason `grade_cap_stuck`.
```
Print:
### Grade capped at {cappedGrade} — needs human input
Uncapped grade: {calculatedGrade} (meets target)
Blocker: {cap reason}
Action needed: {specific human action}
```
This prevents wasting cycles on things the AI can't fix.

**Gate 3 — Max cycles:**
If cycle count >= max cycles → STOP with reason `max_cycles`.
```
Print:
### Max cycles reached ({max})
Best grade: {best grade across all cycles}
Current grade: {finalGrade}
Still weak: {weakest sections}
Stuck because: {diagnosis.primaryBlocker}
```

**Gate 4 — Diminishing returns:**
If score progression has 3+ entries AND the last 2 improvements are both < 2 points → STOP with reason `diminishing_returns`.
```
Print:
### Plateau detected
Score progression: {scores}
Last 2 improvements: +{delta1}, +{delta2}
Likely ceiling: {current grade}
What's blocking further improvement: {diagnosis.primaryBlocker}
```

If no gate triggers → continue to DIAGNOSE.

### Step 4: DIAGNOSE

Read the scorecard's diagnosis block. Identify:

1. **Primary blocker** — the single thing that would move the grade the most
2. **Fix priority** — rank weak sections by impact:
   - Grade-cap triggers first (these prevent any improvement)
   - Then lowest-scoring sections
   - Then weakest dimensions
3. **Context needed** — from the diagnosis, identify exactly what to fetch:
   - What searches to run (use suggested queries from scorecard)
   - What repo files to read (research docs, existing artifacts, data files)
   - What codebase context to check (if technical feasibility is weak)

```
Print:
### Cycle {n}: Diagnosis

**Primary blocker:** {blocker}
**Fix priority:**
1. {section} ({rating}, {score}) — {fix action}
2. {section} ({rating}, {score}) — {fix action}
3. {section} ({rating}, {score}) — {fix action}

**Fetching context for:**
- {action 1}
- {action 2}
```

**Important:** Limit to 3 sections per cycle. Don't try to fix everything at once. Fix the most impactful gaps first.

### Step 5: CONTEXT FETCH

Execute the suggested actions from the diagnosis:

**For `search` actions:**
- Run WebSearch with the specific query
- Extract relevant evidence: data points, competitor info, industry benchmarks
- Note the source for citation in the revised artifact

**For `read` actions:**
- Read the specified repo file
- Extract relevant context: data, patterns, prior decisions
- Note what's useful for the revision

**For `human` actions:**
- DO NOT attempt to fill in human-required sections (supporters, prototype links, team names)
- Log them as blockers for the escalation report
- Focus revision effort on sections that CAN be improved

**Context budget:** Maximum 3 searches + 3 file reads per cycle. More than that means the diagnosis wasn't specific enough.

### Step 6: REVISE

Rewrite the weak sections using the new context:

1. **Read the current artifact**
2. **For each section in the fix priority (max 3 per cycle):**
   - Read the rubric criteria for that section (what does Strong look like?)
   - Rewrite the section using the fetched context
   - Ground claims in evidence — cite data, sources, specifics
   - Aim for Strong rating, not just "better than before"
3. **Preserve strong sections** — do NOT rewrite sections rated Strong. They're done.
4. **Write the revised artifact** back to the same file path

**Revision rules:**
- Every claim must be grounded in evidence from the context fetch or prior research
- Never fabricate data. If you didn't find it, mark as `[NEEDS HUMAN INPUT: specific thing needed]`
- Keep the brief to one page (mission briefs only)
- Maintain consistency between sections — if you change the Objective, check that Outcomes still align

### Step 7: LOG

Record the cycle data:

```
Print:
### Cycle {n}: Complete

**Sections revised:** {list}
**Context used:** {searches + reads}
**Previous score:** {prev} → **New score:** {pending evaluation}
```

Append to score progression. Increment cycle counter. Loop back to Step 2 (EVALUATE).

## Output Format

When the loop stops (any gate), print the final report:

```
## Quality Loop: Complete

**Artifact:** {path}
**Final grade:** {grade} (score: {score}/100)
**Cycles:** {count}
**Stopped:** {reason}

### Score Progression
| Cycle | Grade | Score | Delta | Sections Revised |
|-------|-------|-------|-------|-----------------|
| 1 | C+ | 58 | — | — (initial) |
| 2 | B | 72 | +14 | outcomes, objective |
| 3 | A- | 86 | +14 | userGoal, edgeCases |

### What Improved
- Objective: Weak → Strong (added competitor data + usage evidence)
- Outcomes: Weak → Strong (added baseline metrics + failure signals)
- User Goal: Present → Strong (rewritten with persona-specific goal)

### Still Weak (if any)
- Supporters: Missing — [NEEDS HUMAN INPUT: get 3+ named supporters with feedback]
- Prototype: Missing — [NEEDS HUMAN INPUT: create prototype + walkthrough]

### Reasoning Trail
{Per-cycle summary: what was diagnosed, what was fetched, what was revised, what improved}
```

## Configurable Defaults

| Artifact Type | Default Target | Default Max Cycles |
|---------------|---------------|-------------------|
| Mission Brief | A | 5 |
| Dev Handoff | A | 5 |
| Vision Doc | A+ | 5 |
| Epic | B | 3 |
| Research Summary | B | 3 |

Override with explicit arguments: "quality loop on X targeting B+ max 3 cycles"

## Key Principles

1. **Evaluate separately from revise.** The evaluator (evaluate-artifact) and the reviser are different steps. The evaluator must be honest; the reviser must be responsive.
2. **Fix the biggest gaps first.** Don't spread effort across all sections. 3 sections per cycle, highest impact first.
3. **Grade caps are the priority.** If a cap is active, fix the cap trigger first — nothing else matters until the cap is lifted.
4. **Stop intelligently.** Don't waste cycles when improvement has plateaued or when the blocker needs human input.
5. **Track everything.** Score progression, diagnosis, context fetched, sections revised — the reasoning trail is as valuable as the final artifact.
6. **Context fetch is targeted, not broad.** Each search/read has a specific reason tied to a specific gap in a specific section.
