---
name: run-artifact-factory
description: "The artifact factory orchestrator. Takes a topic + context, produces a graded artifact through the full factory pipeline: draft → quality loop → multi-agent review → grade persistence → PM inbox. Use when someone says 'factory run,' 'run the factory on,' 'draft a brief for,' or provides a topic they want turned into a PM artifact."
---

# Run Artifact Factory

Single entry point for the artifact factory. Topic + context in, graded artifact with multi-agent review out.

## When to Use

- PM has a topic and wants a graded brief, vision doc, or dev handoff
- A research loop (competitive alert, customer signal cluster) has suggested a brief topic
- PM wants to re-run an existing artifact through the factory with new context

This is NOT pitch-idea. pitch-idea runs the full cycle (strategic evaluation → scoping → writing → review → market context → sign-off). run-artifact-factory is the inner loop: write → verify → evaluate → review → grade → persist.

## Inputs

The user provides:
- **Topic**: What the artifact is about
- **Artifact type**: brief (default), vision, or dev-handoff
- **Context** (optional): Competitive alerts, customer signals, strategy notes, or existing research that should inform the artifact
- **Target grade** (optional): Default B+. Can be set to A for critical artifacts.

## Research Verification Prerequisite

**Before drafting any artifact that cites research, the research itself must be verified.**

If the factory receives research as context (competitive intelligence, customer signals, market data):
1. **Check if the research was produced via a factory skill** (`collect-research`, `weekly-competitive-scan`). If yes, it's already verified — proceed.
2. **If the research was collected freehand** (e.g., manual web search compiled into a doc), it MUST be run through `verify-artifact` before being used as factory input. Check: sources cited with URLs, claims cross-referenced against existing research data, no invented statistics, competitive claims fair and dated.
3. **If the factory is updating an artifact that feeds other artifacts** (e.g., a vision doc whose competitive section is cited by briefs), the downstream artifacts must be flagged for update. Print: `Warning: updating {vision doc} — downstream artifacts ({list of briefs citing it}) may need refresh.`

If research verification fails, the factory pauses and reports the issues before drafting. Unverified research produces unverified artifacts — garbage in, garbage out.

## Signal-Triggered Runs

When a competitive alert or customer signal cluster suggests a brief topic, the PM says:
"run the factory on {topic}" — the factory checks `factory/signals/` for matching signals and auto-loads them as context.

**How signal matching works:**
1. Read the most recent `competitive-*.json` and `customer-*.json` files in `factory/signals/`
2. Find signals where `briefSuggested: true` and `briefTopic` loosely matches the requested topic
3. Load matching signals as context for the writing skill (Step 2)
4. If no signals match, proceed without signal context — the PM may provide context manually

## The Factory Process

### Step 1: Set Up the Run

Generate a factory run ID: `factory-{artifact-type}-{kebab-topic}-{YYYY-MM-DD}`

Print:
```
## Factory Run: {id}
**Topic:** {topic}
**Type:** {artifact type}
**Target grade:** {target}
**Context provided:** {yes/no, summary}
```

### Step 2: Draft the Artifact

Based on artifact type, run the appropriate writing skill. Only these three types are supported:
- **brief** → Execute `write-mission-brief` skill logic
- **vision** → Execute `write-vision-doc` skill logic
- **dev-handoff** → Execute `write-dev-handoff` skill logic

If the user requests an unsupported type, print: `Factory only produces briefs, vision docs, and dev handoffs. For {type}, use the appropriate skill directly.` and stop.

Pass all provided context into the writing skill. The writer MUST:
- Ground every claim in provided context or researched sources
- Never invent statistics, metrics, or competitive claims
- Mark gaps as `[NEEDS HUMAN INPUT: specific thing needed]`
- Frame for the target audience defined in your project context

Save the draft to: `factory/{run-id}/draft.md`

### Step 3: Quality Loop

Run the `quality-loop` skill on the draft artifact with type-specific defaults:

| Artifact type | Target grade | Max cycles |
| --- | --- | --- |
| brief | A | 5 |
| vision | A+ | 5 |
| dev-handoff | A | 5 |

If the user specified a custom target grade, use that instead. The quality loop will:
  1. VERIFY (deterministic checks) — structure, placeholders, evidence, anti-patterns, cross-refs, formatting, source citation, consistency
  2. EVALUATE (rubric grading) — section scores, dimension scores, grade caps, overall grade
  3. DIAGNOSE — weakest sections, primary blocker, missing context
  4. RESEARCH — targeted web searches or repo reads to fill gaps
  5. REVISE — rewrite only weak sections with fetched context
  6. Repeat until threshold met, max cycles, or diminishing returns

Track and print score progression:
```
Cycle 1: C+ → Cycle 2: B- → Cycle 3: B+ ✓ threshold met
```

### Step 4: Multi-Agent Review

Run all 4 agent perspectives on the artifact:

1. **Strategic perspective** (agent-cpo logic, post-artifact mode):
   - Strategic fit with product roadmap
   - Evidence strength
   - Differentiation potential
   - Risk flags

2. **PM perspective** (agent-pm review logic):
   - User experience framing
   - Readability and completeness
   - Execution feasibility

3. **Market perspective** (agent-pmm logic):
   - Competitive positioning
   - Market context accuracy
   - Messaging angles

4. **Senior PM perspective**:
   - Scope discipline
   - Organizational capacity
   - Dependencies and conflicts

Compile the review into a structured summary:
```json
{
  "reviews": {
    "cpo": { "verdict": "approve|flag|block", "flags": [], "strengths": [] },
    "pm": { "verdict": "approve|flag|block", "flags": [], "strengths": [] },
    "pmm": { "verdict": "approve|flag|block", "flags": [], "strengths": [] },
    "seniorPm": { "verdict": "approve|flag|block", "flags": [], "strengths": [] }
  },
  "consensus": "all-approve|flags-raised|blocked",
  "blockingIssues": [],
  "flaggedIssues": []
}
```

If any agent blocks: re-enter quality loop with the blocking issue as context. Max 1 re-entry.

### Step 5: Persist the Grade

Read `factory/grades.json` and append a new entry:

```json
{
  "runId": "{run-id}",
  "artifactType": "brief|vision|dev-handoff",
  "topic": "{topic}",
  "timestamp": "{ISO 8601}",
  "targetGrade": "B+",
  "finalGrade": "B+",
  "finalScore": 79,
  "qualityLoopCycles": 3,
  "scoreProgression": ["C+", "B-", "B+"],
  "reviewConsensus": "all-approve|flags-raised|blocked",
  "blockingIssues": [],
  "flaggedIssues": [],
  "verifyChecks": { "passed": 7, "total": 7 },
  "gradeCaps": [],
  "weakestSections": ["Outcomes", "Edge Cases"],
  "status": "pending-approval"
}
```

Write the entry. Save the final artifact to `factory/{run-id}/artifact.md`.
Save the review summary to `factory/{run-id}/review.json`.

### Step 6: Present to PM

Print the factory output for PM decision:

```
## Factory Output: {topic}

**Grade:** {final grade} ({final score}/100)
**Quality loop:** {cycles} cycles ({score progression})
**Verification:** {passed}/{total} checks passed
**Review consensus:** {consensus}

### Agent Review Summary
- **Strategic:** {verdict} — {one-line summary}
- **PM:** {verdict} — {one-line summary}
- **Market:** {verdict} — {one-line summary}
- **Senior PM:** {verdict} — {one-line summary}

### Flagged Issues
{list of flagged issues, if any}

### Blocking Issues
{list of blocking issues, if any}

---

**Your call:**
- **Approve** — artifact moves to the approved pile (say "approve")
- **Redirect** — send back with specific guidance (say "redirect: {your guidance}")
- **Override** — you'll edit directly; tell me what to change (say "override: {what's wrong}")
```

### Step 7: Handle PM Decision

**If Approve:**
- Update the grade entry status to `"approved"`
- Run `detect-conflicts` against the portfolio decision index. If conflicts found, present them before finalizing.
- Register the artifact's commitments in `factory/decisions.json` (via detect-conflicts Step 5)
- Copy artifact to the appropriate output directory based on type:
  - brief → `briefs/{topic-slug}.md`
  - dev-handoff → `dev-ready-artifacts/{topic-slug}.md`
  - vision → `visions/{topic-slug}.md`
- The factory archive stays at `factory/{run-id}/artifact.md`
- **Fire downstream generation** (for briefs only):
  - Run `write-gtm-plan` with the approved brief as input → saves to `factory/{run-id}/gtm-plan.md`
  - Run `write-dev-handoff` (if no dev handoff exists yet) with codebase grounding → saves to `factory/{run-id}/dev-handoff.md`
  - Run `verify-codebase-claims` on the dev handoff to validate engineering claims
  - Run `verify-artifact` Check 9 (Consistency Gate) on downstream artifacts against the source brief
- Print: `Approved. Artifact saved to {production path}. Factory archive at factory/{run-id}/`
- Print: `Run "write retro for {topic}" in 30 days to close the learning loop.`

**If Redirect:**
- Update the grade entry status to `"redirected"`
- Log the redirect reason
- Re-enter Step 2 with the PM's guidance as additional context
- Run through Steps 3-6 again
- Increment the grade entry with the new run data

**If Override:**
- Update the grade entry status to `"overridden"`
- Log the override to `factory/override-log.json`:

```json
{
  "runId": "{run-id}",
  "timestamp": "{ISO 8601}",
  "artifactType": "brief",
  "topic": "{topic}",
  "finalGrade": "B+",
  "overrideReason": "{PM's stated reason}",
  "overrideCategory": "{categorize: missing-context | wrong-framing | hallucinated-data | strategic-misalignment | scope-issue | audience-mismatch | other}",
  "sectionsAffected": ["{which sections the PM changed}"],
  "convertedToCheck": false
}
```

- Apply the PM's changes to the artifact
- Print: `Override logged. Reason: {reason}. Run /convert-override to generate a new deterministic check from this.`

## No Shortcuts

This skill follows the artifact factory operating principles:
- Every claim must have a source. No invented data.
- Every section must have real content. No placeholders.
- Every engineering reference must be grounded in actual code.
- The quality loop runs fully. No skipping verification.
- Every override is logged. No silent corrections.
- PM voice: succinct, impactful, executive-readable. No filler.
