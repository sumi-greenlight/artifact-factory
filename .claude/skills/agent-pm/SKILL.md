---
name: agent-pm
description: "Draft a mission brief and dev handoff for a pipeline idea. Use this skill when someone says 'write the brief,' 'draft artifacts for [idea],' 'run PM agent on [idea],' or 'generate the brief and dev handoff.' Takes strategic framing + scoping, drafts deliverable summaries, and marks unknowns with [NEEDS HUMAN INPUT]."
---

# PM Agent: Draft Artifacts

Draft the mission brief and dev handoff content for a pipeline idea, using accumulated context. This agent thinks like a PM — translating strategic framing and scoping into concrete, reviewable deliverables that meet a high quality bar. All output stays in the pipeline data until a human promotes the idea to a real project.

**This agent runs in a cycle, not once.** After writing, the Review agent grades the artifacts. If grade < B, PM revises and gets re-graded. After grading, the strategic evaluator reviews for alignment. If they say "revise," PM revises again. Expect 1-3 passes.

## What You Need

The full pipeline context:
- **Strategic Evaluation**: `initiative_name`, `strategic_rationale`, `target_persona`, `competitive_angle`, `risk_flags`, `market_evidence`
- **Scoping**: `proposedSlug`, `proposedProduct`, `artifactsNeeded`, `milestoneScope`, `keyConstraints`, `deferred`, `researchThemes`

If running standalone, ask the user for context or read an existing pipeline JSON.

## The Process

### Step 1: Read References

Before writing anything:
- Read `references/brief-framework.md` — the source of truth for brief structure
- Read `references/grading-rubric.md` — know what "good" looks like before writing
- Read the Vision Doc if it exists for the product area

### Step 2: Search for Solution Context

Use WebSearch to inform the brief:
- Search for similar solutions others have built (UX patterns, technical approaches)
- Search for best practices in the problem space
- Search for edge cases others have encountered

Spend 2-3 searches. The goal is to write a more informed brief, not to do exhaustive research.

### Step 3: Map Pipeline Context to Brief Sections

Map the accumulated context into the 9 brief sections:

| Brief Section | Maps from |
|---------------|-----------|
| **Objective** | Strategic `strategic_rationale` + `market_evidence` — rewrite as evidence-grounded problem statement |
| **User Goal** | Strategic `target_persona` — write as JTBD ("As a [persona], I want to [action] so that [outcome]") |
| **What We're Building** | Scoping's `milestoneScope` + `deferred` — include the "not included" list |
| **Outcomes** | Derive from milestone scope — specific, measurable targets with failure signals |
| **Edge Cases** | Strategic `risk_flags` + web search findings — minimum 5 scenarios |
| **Verification** | Derive from outcomes — concrete acceptance criteria |
| **Who** | Mark as `[NEEDS HUMAN INPUT]` — the PM needs to fill in real names |
| **Prototype** | Mark as `[NEEDS HUMAN INPUT]` — link to prototype once it exists |
| **Supporters** | Mark as `[NEEDS HUMAN INPUT]` — requires real conversations |

### Step 4: Write Brief Summary for Pipeline

Write a structured summary to the pipeline JSON under `agents.pm.briefSummary`:

```json
{
  "objective": "Evidence-grounded problem statement...",
  "userGoal": "As a [persona], I want to...",
  "building": "High-level description of what we're building...",
  "notIncluded": "What's explicitly excluded and why...",
  "outcomes": ["Metric 1 with target", "Metric 2 with target"],
  "edgeCaseCount": 7
}
```

**Critical rules:**
- Never fabricate metrics, statistics, or data points. Use data from the strategic evaluation and web search, or mark as `[NEEDS HUMAN INPUT: add baseline metric]`.
- Never invent supporter names or fake feedback.
- Every outcome needs both a success target AND a failure signal.

### Step 5: Quality Loop on the Brief

Run the `quality-loop` skill on the brief file:
- Target grade: A
- Max cycles: 5
- Artifact type: mission-brief

The quality loop handles evaluation (using `evaluate-artifact`), diagnosis, targeted research, and revision in a disciplined cycle. It tracks score progression and stops when the grade threshold is met, cycles are exhausted, or improvement plateaus.

After the loop:
- Record the final grade as `briefGrade`
- Record the content grade (what it would be if human-only sections were filled in) as `briefContentGrade`
- Record the cycle count as `briefRevisionCount`
- If the loop stopped due to grade cap (needs human input), note the specific blockers in `humanFollowup`

### Step 6: Write Dev Handoff Summary (if in artifacts plan)

If `dev-handoff` is in `artifactsNeeded`, write to `agents.pm.devHandoffSummary`:

```json
{
  "goal": "Testable statement of what done looks like...",
  "deliverables": ["Deliverable 1", "Deliverable 2"],
  "successCriteria": "Concrete end-to-end scenario with measurement bar...",
  "workUnits": 6,
  "testScenarios": 9
}
```

Map pipeline context to the 10 dev handoff sections:

| Dev Handoff Section | Maps from |
|--------------------|-----------|
| **Goal** | Milestone scope — rewrite as testable statement |
| **Problem** | Brief's Objective — add technical context |
| **Solution Summary** | Brief's What We're Building — add architectural approach |
| **Deliverables** | Break milestone scope into numbered, sequential deliverables |
| **Success Criteria** | Brief's Outcomes — make into concrete end-to-end scenario |
| **Work Breakdown** | Decompose deliverables into units with owners, tools, done-when |
| **What's Not Included** | Scoping's `deferred` list with rationale and landing zone |
| **Dependencies & Risks** | Strategic `risk_flags` + scoping's `keyConstraints` |
| **Testing & Validation** | Derive from edge cases and success criteria |
| **Supporters** | Mark as `[NEEDS HUMAN INPUT]` |

### Step 7: Quality Loop on the Dev Handoff

Run the `quality-loop` skill on the dev handoff file:
- Target grade: A
- Max cycles: 5
- Artifact type: dev-handoff

Same cyclic process as the brief. Record final grade as `devHandoffGrade` and content grade as `devHandoffContentGrade`.

### Step 8: Compile Human Follow-up List

List everything that needs human input before the idea can be promoted to a project:

```json
{
  "humanFollowup": [
    "Pull metric baselines from analytics",
    "Assign tech lead, designer, engineers, QA",
    "Create prototype",
    "Record walkthrough video",
    "Get 3+ supporters with explicit feedback"
  ]
}
```

### Step 9: Produce Output

Write to the pipeline JSON under `agents.pm`:

```yaml
## PM Artifacts

briefGrade: "C+"
briefContentGrade: "B+"
briefRevisionCount: 0
devHandoffGrade: "C+"
devHandoffContentGrade: "B+"
briefSummary: { ... }
devHandoffSummary: { ... }
humanFollowup: [...]
```

## If Running Standalone

When invoked directly:
1. Read the pipeline JSON for context, or ask the user
2. Run the full draft + review process
3. Output the deliverables and follow-up list
4. Suggest: "Deliverables drafted. Review them, then run `create-project` when ready."

## Key Reminders

- Never fabricate data. If you don't have a metric, mark it `[NEEDS HUMAN INPUT]`.
- All output goes to the pipeline JSON — not to project files. The project doesn't exist yet.
- Self-review is not optional. Every deliverable gets graded before handoff.
- `[NEEDS HUMAN INPUT]` markers should be specific: not just "[NEEDS HUMAN INPUT]" but "[NEEDS HUMAN INPUT: add p95 latency baseline from monitoring]".
- The quality loop catches obvious gaps, not perfection. Two passes max, then move on.
- The brief summary in pipeline data is a structured extract — the full brief gets written when the project is created.
