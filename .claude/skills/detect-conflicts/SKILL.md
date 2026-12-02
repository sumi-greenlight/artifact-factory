---
name: detect-conflicts
description: "Gate 4 of the artifact factory. Cross-references new artifacts against the portfolio decision index to catch contradictions, scope overlaps, timeline conflicts, and dependency violations before they reach the PM. Use when someone says 'check for conflicts,' 'does this contradict anything,' or automatically as part of run-artifact-factory."
---

# Detect Conflicts (Gate 4)

The highest-priority verification gate. Without it, the factory can produce artifacts that contradict approved decisions, overlap with in-flight projects, or promise timelines that conflict with engineering capacity.

## When to Run

- Automatically on every artifact that passes through run-artifact-factory (after quality loop, before PM review)
- Manually: "check for conflicts in this brief"
- When approving a brief: the approval step registers decisions in the index

## Process

### Step 1: Build/Update the Decision Index

Read `factory/decisions.json`. If it's empty or stale, rebuild it by scanning all approved artifacts:

**Sources to scan:**
- `briefs/*.md` — approved briefs
- `visions/*.md` — approved vision docs
- `dev-ready-artifacts/*.md` — approved dev handoffs
- Any project-specific artifact directories

For each approved artifact, extract and index:

```json
{
  "artifactId": "feature-name",
  "artifactType": "brief",
  "title": "Feature Name",
  "status": "draft",
  "approvedAt": null,
  "commitments": [
    {
      "type": "capability",
      "description": "3-tier error classification at the engine level",
      "scope": "Backend engine",
      "dependencies": ["backend-service"]
    },
    {
      "type": "architecture",
      "description": "New status value for partial completion",
      "scope": "Run status model"
    },
    {
      "type": "timeline",
      "description": "Phase 1 deliverable — ships before Phase 2 and Phase 3",
      "sequencing": ["phase-2-feature", "phase-3-feature"]
    }
  ],
  "exclusions": [
    "UI surfaces (badges, table redesign)",
    "AI agent tools",
    "Self-healing capability"
  ],
  "dependencies": ["backend-service"],
  "engineers": ["Engineer Name"]
}
```

Write the updated index back to `factory/decisions.json`.

### Step 2: Check for Conflicts

Compare the new artifact against every entry in the decision index. Check for 5 conflict types:

**Conflict Type 1: Scope Overlap**
Does the new artifact promise to build something that another artifact already covers?
- Compare "What We're Building" sections
- Compare commitment descriptions
- Check if the new artifact's scope intersects with another's scope or exclusions
- Flag: "New artifact builds X, but Y already covers this in {artifact}"

**Conflict Type 2: Contradiction**
Does the new artifact make a claim that directly contradicts an approved decision?
- Compare architectural decisions (e.g., "use workflow engine" vs "use a cron job")
- Compare data models (e.g., different status values for the same enum)
- Compare strategy positions
- Flag: "New artifact says X, but {artifact} decided Y"

**Conflict Type 3: Timeline Conflict**
Does the new artifact require something that isn't built yet, or promise a timeline that conflicts with dependencies?
- Check if the new artifact depends on uncommitted capabilities
- Check if it promises delivery before its prerequisites
- Check sequencing against existing phase ordering
- Flag: "New artifact requires X, which is committed in {artifact} but not yet shipped"

**Conflict Type 4: Resource Conflict**
Does the new artifact require the same engineer or team that's already committed to another in-flight artifact?
- Compare "Who" sections — same engineer in multiple concurrent briefs
- Flag: "{Engineer} is listed on both {artifact A} and {artifact B}"

**Conflict Type 5: Exclusion Violation**
Does the new artifact build something that another artifact explicitly excluded?
- Compare new artifact's scope against other artifacts' "Not Included" lists
- If artifact A excluded "health badges" and new artifact B builds health badges as part of a different scope, that's fine
- But if artifact B claims it's part of the same project scope, that's a conflict
- Flag: "New artifact includes X, which {artifact} explicitly excluded from its scope"

### Step 3: Produce Conflict Report

```json
{
  "artifactChecked": "new-brief-title",
  "timestamp": "2026-11-29T17:00:00Z",
  "conflictsFound": 2,
  "conflicts": [
    {
      "type": "resource-conflict",
      "severity": "medium",
      "newArtifact": "new-brief-title",
      "conflictsWith": "existing-feature",
      "description": "Both artifacts list the same engineer as the lead",
      "resolution": "Sequence deliveries or assign different engineers"
    },
    {
      "type": "timeline-conflict",
      "severity": "high",
      "newArtifact": "new-brief-title",
      "conflictsWith": "prerequisite-feature",
      "description": "New artifact requires prerequisite data but Phase 1 hasn't shipped yet",
      "resolution": "Mark as a hard dependency or defer until Phase 1 ships"
    }
  ]
}
```

### Step 4: Print for PM

```
## Conflict Check: {artifact title}

**{n} conflicts found** against {m} artifacts in the portfolio

### Conflicts
| Type | Severity | Conflicts with | Issue | Resolution |
| --- | --- | --- | --- | --- |
| {type} | {severity} | {artifact} | {one-line description} | {suggested resolution} |

### No Conflicts With
{list of checked artifacts that have no conflicts — proves thoroughness}
```

If zero conflicts: `No conflicts found against {m} portfolio artifacts. Clear to proceed.`

### Step 5: Register Decisions on Approval

When run-artifact-factory approves an artifact, detect-conflicts extracts its commitments and adds them to the decision index. This keeps the index current as new artifacts are approved.

## Severity Guide

- **high** — Direct contradiction or hard dependency violation. Cannot proceed without resolution.
- **medium** — Resource conflict or scope overlap that needs sequencing but isn't blocking.
- **low** — Soft overlap or exclusion edge case. Worth noting but doesn't block.

## No Shortcuts

- Never skip checking against an artifact because "it's a different product area." Cross-cutting conflicts (shared engineers, shared infrastructure) are the most dangerous.
- Never resolve conflicts automatically. Surface them to the PM with options.
- Always check the full portfolio, not just recent artifacts.
