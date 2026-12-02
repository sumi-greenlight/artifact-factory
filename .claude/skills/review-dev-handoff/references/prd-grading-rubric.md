# Dev Handoff Grading Rubric — Detailed Criteria

This document contains the detailed scoring criteria for each section and readiness dimension. The review skill references this for consistent, reproducible grading.

## Section-Level Scoring Detail

### 1. Goal

| Rating | Criteria |
|--------|----------|
| Strong | Testable statement. "Validate that X can do Y" or "Ship Z that does W." An engineer reads this and knows what done looks like. |
| Present | Goal exists but is a vision statement, not a testable outcome. "Build an AI experience" — what does that mean concretely? |
| Weak | Goal is buried in context paragraphs. Hard to find or extract. |

### 2. Problem

| Rating | Criteria |
|--------|----------|
| Strong | Links to evidence (research, data, Mission Brief). Adds context beyond the brief — why does this problem require this technical approach? Names the user persona explicitly. |
| Present | Problem restated from the brief without new context. User is generic ("users") without naming the persona. |
| Weak | Problem is assumed, not stated. Or described as a solution ("we need AI") instead of a problem. |

### 3. Solution Summary

| Rating | Criteria |
|--------|----------|
| Strong | Covers: what we're building, why this approach (over alternatives), key constraints/decisions, and platform choices. Specific but not an RFC. |
| Present | Describes the solution but doesn't explain why this approach. No alternatives considered. |
| Weak | Too vague to estimate or too detailed (full RFC content crammed in). |

**Key check:** Does it explain architectural choices? Why this integration approach, not another? These are decisions that need rationale. Protocol details and payload schemas belong in the RFC, not here.

### 4. Deliverables

| Rating | Criteria |
|--------|----------|
| Strong | Numbered, sequential, each independently demoable. "Deliverable 1 is done when X works." |
| Present | Deliverables listed but vague. "Build the tools" — which ones? What does done look like? |
| Weak | Feature list, not deliverables. No clear sequence or demo criteria. |

### 5. Success Criteria

| Rating | Criteria |
|--------|----------|
| Strong | A concrete end-to-end scenario with specific inputs, outputs, and observable results. "User types X, system does Y, user sees Z in the UI." |
| Present | General success statement. "Feature works as expected." Not specific enough to test. |
| Weak | No success criteria, or just a restatement of the goal. |

**Automatic grade cap:** If success criteria contains "TBD" or "to be determined," caps at C.

### 6. Work Breakdown

| Rating | Criteria |
|--------|----------|
| Strong | Work units that could become epics. Each names specific tools, APIs, or components. An engineer could estimate from this. Dependencies between units are clear. |
| Present | Work exists but at theme level ("backend work," "frontend work"). Not specific enough to estimate. |
| Weak | No breakdown, or just a task list without technical detail. |

**What to look for:**
- Are tools and APIs named with purpose?
- Are endpoints or methods referenced?
- Is it clear what's built vs what's configured?
- Do work units have implicit ordering/dependencies?

### 7. What's Not Included

| Rating | Criteria |
|--------|----------|
| Strong | Specific items deferred with rationale. Each references where it lands (phase 2, separate workstream, or never). Matches "Future iterations" from the brief. |
| Present | Has a "not included" list but items are vague or don't reference where they land. |
| Weak | No scope boundary. Or just says "everything else." |

### 8. Dependencies & Risks

| Rating | Criteria |
|--------|----------|
| Strong | Named cross-team dependencies. Technical risks with mitigation. Platform constraints documented. |
| Present | Dependencies mentioned but not named ("there may be cross-team work"). |
| Weak | No dependencies or risks section. |

**Common misses:**
- Rate limiting
- Authentication/authorization requirements
- Migration risk (can't break existing workflows)
- Data format issues
- Product risks: output is technically valid but not useful
- "TBD" in mitigation column = open decision, not a risk. Needs owner + deadline.

### 9. Testing & Validation

| Rating | Criteria |
|--------|----------|
| Strong | Specific test scenarios (not just "10 tests"). Acceptance criteria per work unit. Named tester/owner. Edge cases included. |
| Present | General testing plan ("PM tests manually"). No specific scenarios. |
| Weak | "QA will test" or nothing at all. |

### 10. Supporters

| Rating | Criteria |
|--------|----------|
| Strong | Named engineers/architects who have reviewed this document. Their feedback documented. "Jane confirmed the approach is viable. John flagged the rate limit concern." |
| Present | Names listed but no documented feedback. |
| Weak | No supporters. "Silence is not approval." |

**The handoff gate:** Someone with technical authority must have said "we can build from this." What matters is confirmed technical review, not just listed names.

## Handoff Readiness Dimensions

### Engineering Clarity

This is the most important dimension. The question: can the team start building? Note: API contracts, schemas, and sequence diagrams belong in the RFC. The dev handoff answers *what* to build and *why*, not *how*.

- Work units name specific tools, APIs, and components with purpose
- Each work unit has done criteria an engineer could verify
- Dependencies between work units are explicit
- Edge cases are covered in test scenarios, not hand-waved
- System flow shows what happens from the user's perspective (input → what happens → output)

### Scope Discipline

- Milestone boundaries are binary (in or out, not "maybe")
- Future milestones are referenced but not detailed
- Work units don't bleed across milestones
- "Not included" items map to specific future milestones

### Visual & Prototype Support

A dev handoff is a product document, not a technical spec. Visual support should help a reader *understand the experience and the flow*, not the system internals. Architecture diagrams belong in the RFC.

**What belongs in a dev handoff:**
- System flow from the user's perspective (user does X → system does Y → user sees Z)
- Conceptual prototype or design mockup showing the experience
- Walkthrough video
- Simple box-and-arrow showing *what talks to what* at a product level

**What belongs in the RFC (not the dev handoff):**
- Architecture diagrams (services, databases, message queues)
- Sequence diagrams with protocol details
- API contracts and schema definitions
- Infrastructure topology

### Traceability

The full chain should be: Vision Document → Mission Brief → Dev Handoff → Work Units → Epics → Stories

Check:
- Dev handoff links to Mission Brief
- Dev handoff links to Vision Doc (if one exists)
- Work units map to named epics
- Epics link to issue tracker
- RACI is updated for this phase

## Grade Calculation Logic

```
IF any section is Missing:
  grade = max(C)
IF success criteria has "TBD":
  grade = max(C)
IF any dimension is Weak:
  grade = max(B)
IF no supporters:
  grade = max(B)

ELSE:
  A = all Strong+ (sections and dimensions), engineer could start Monday
  B = mostly Strong, ≤1 Acceptable dimension, minor gaps fixable in kickoff
  C = mix of Strong and Present, needs another pass
  D = multiple Missing or Weak, significant rework
  F = draft state, not a handoff document
```
