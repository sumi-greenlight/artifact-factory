# Scorecard Schema

Machine-readable JSON format for artifact evaluation. Used by `evaluate-artifact` and `quality-loop` skills.

## Rating Scale

| Rating | Score | Meaning |
|--------|-------|---------|
| Strong | 90 | Meets all rubric criteria, evidence-grounded, executive-ready |
| Present | 65 | Section exists but has gaps — generic, missing data, or vague |
| Weak | 35 | Fundamentally insufficient — feature-request level, no evidence |
| Missing | 0 | Section doesn't exist or is placeholder-only |

## Grade Scale

| Grade | Score Range | Meaning |
|-------|------------|---------|
| A | 85-100 | All sections Strong+, all dimensions Strong |
| B+ | 78-84 | Mostly Strong, 1-2 sections Present |
| B | 70-77 | Mostly Strong, minor gaps in 2-3 sections |
| C+ | 60-69 | Mix of Strong and Present, some Weak |
| C | 50-59 | Multiple Present/Weak sections |
| D | 30-49 | Multiple Weak or Missing sections |
| F | 0-29 | Draft state, major sections Missing |

## Grade Cap Rules

These override the calculated grade — check BEFORE computing the final grade:

**Mission Brief:**
- Any section rated Missing → grade capped at C
- Placeholder text in Outcomes ("TBD", "check metric", "[insert number]") → grade capped at C
- Any quality dimension rated Weak → grade capped at B

**Dev Handoff:**
- Any section rated Missing → grade capped at C
- "TBD" in Work Breakdown or Success Criteria → grade capped at C
- Any readiness dimension rated Weak → grade capped at B
- No supporters → grade capped at B

## Scorecard JSON Format

```json
{
  "artifactType": "mission-brief | dev-handoff",
  "artifactPath": "path/to/artifact.md",
  "cycle": 1,
  "timestamp": "2026-06-22T10:30:00Z",

  "sections": {
    "objective": {
      "rating": "Strong | Present | Weak | Missing",
      "score": 90,
      "strengths": ["Cites specific data", "Clear strategic fit"],
      "gaps": ["Missing competitive differentiation angle"],
      "fix": "Search for competitor approaches to this problem, add contrast"
    }
  },

  "dimensions": {
    "domainExpertise": {
      "rating": "Strong | Present | Weak",
      "score": 85,
      "notes": "Evidence is triangulated across 3 sources"
    }
  },

  "gradeCaps": {
    "active": ["placeholder_in_outcomes"],
    "cappedAt": "C",
    "details": "Outcomes section contains 'TBD' for adoption rate target"
  },

  "overallScore": 72,
  "overallGrade": "B",
  "cappedGrade": "C",
  "finalGrade": "C",

  "diagnosis": {
    "weakestSections": ["outcomes", "userGoal"],
    "primaryBlocker": "Outcomes has placeholder text — this alone caps the grade at C regardless of other improvements",
    "missingContext": [
      "Need specific adoption rate baseline from analytics for Outcomes targets",
      "User Goal is generic — need persona-specific job-to-be-done from user interviews or feedback data"
    ],
    "suggestedActions": [
      { "type": "search", "query": "automation adoption rates 2026", "reason": "Fill Outcomes baseline" },
      { "type": "search", "query": "competitor automation builder user feedback", "reason": "Strengthen competitive angle" },
      { "type": "read", "path": "research/market-analysis.md", "reason": "Pull user pain points for User Goal" }
    ]
  }
}
```

## Mission Brief Sections

Sections key → rubric section mapping:

| Key | Section | Rubric criteria source |
|-----|---------|----------------------|
| `objective` | Objective | Evidence + strategic fit + differentiation |
| `userGoal` | User Goal | Clear JTBD, user's voice, testable |
| `building` | What We're Building | Components, NFRs, explicit NOT included list |
| `outcomes` | Outcomes | Definition, baseline, target, rationale, failure signal |
| `edgeCases` | Edge Cases | 5-7+ scenarios across multiple categories |
| `verification` | Verification | Acceptance criteria per scenario type |
| `who` | Who | Named individuals, RACI, dependencies |
| `prototype` | Prototype | Prototype link + walkthrough video |
| `supporters` | Supporters | Named reviewers with actual feedback |

## Mission Brief Quality Dimensions

| Key | Dimension |
|-----|-----------|
| `domainExpertise` | Domain Expertise & Deep Thinking |
| `writingQuality` | Writing Quality |
| `aiAssistedReview` | AI-Assisted Quality Check |
| `executiveStandard` | Executive Standard |

## Dev Handoff Sections

| Key | Section |
|-----|---------|
| `goal` | Goal |
| `problem` | Problem |
| `solutionSummary` | Solution Summary |
| `deliverables` | Deliverables |
| `successCriteria` | Success Criteria |
| `workBreakdown` | Work Breakdown |
| `notIncluded` | What's Not Included |
| `dependenciesRisks` | Dependencies & Risks |
| `testingValidation` | Testing & Validation |
| `supporters` | Supporters |

## Dev Handoff Readiness Dimensions

| Key | Dimension |
|-----|-----------|
| `engineeringClarity` | Engineering Clarity |
| `scopeDiscipline` | Scope Discipline |
| `visualPrototype` | Visual & Prototype Support |
| `traceability` | Traceability |

## Score Progression Format

Tracked across cycles by the quality loop:

```json
{
  "progression": [
    { "cycle": 1, "grade": "C+", "score": 58, "cappedGrade": "C", "blockers": ["placeholder_in_outcomes"] },
    { "cycle": 2, "grade": "B+", "score": 79, "cappedGrade": null, "blockers": [] },
    { "cycle": 3, "grade": "A-", "score": 86, "cappedGrade": null, "blockers": [] }
  ],
  "improvement": [
    { "from": 1, "to": 2, "delta": 21 },
    { "from": 2, "to": 3, "delta": 7 }
  ],
  "converged": true,
  "stoppedReason": "threshold_met"
}
```

## Stopped Reasons

| Reason | Meaning |
|--------|---------|
| `threshold_met` | Grade >= target grade. Success. |
| `max_cycles` | Hit cycle limit without reaching threshold. Escalate. |
| `diminishing_returns` | Improvement < 2 points for 2 consecutive cycles. Plateau. |
| `grade_cap_stuck` | Grade cap prevents improvement — needs human input (e.g., real supporters, prototype link). Escalate with specific cap reason. |
