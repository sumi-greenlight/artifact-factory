---
name: convert-override
description: "Convert PM overrides into deterministic checks. Reads the override log, analyzes patterns, and proposes new verify-artifact checks or evaluate-artifact rubric adjustments. Use when someone says 'convert overrides,' 'turn overrides into checks,' or 'what have I been correcting?' Every correction becomes a deterministic check, not another line of prose."
---

# Convert Override to Check

Core principle: when you correct an agent, don't add a prose rule. Add a deterministic check that catches the problem automatically next time.

## When to Use

- After accumulating 3+ overrides (run periodically)
- When the PM notices the same correction happening repeatedly
- During early trust-building to instrument failure modes

## Process

### Step 1: Read the Override Log

Read `factory/override-log.json`.

If fewer than 3 unconverted overrides exist, print:
```
Only {n} unconverted overrides in the log. Accumulate at least 3 before converting — patterns need multiple data points.
```
And stop.

### Step 2: Analyze Patterns

Group unconverted overrides by `overrideCategory`:
- **missing-context** — Agent didn't have enough information
- **wrong-framing** — Framed for wrong audience or wrong problem
- **hallucinated-data** — Invented statistics or references
- **strategic-misalignment** — Contradicts current strategy or commitments
- **scope-issue** — Too broad, too narrow, or overlapping
- **audience-mismatch** — Written for wrong audience
- **other** — Needs manual analysis

For each category with 2+ overrides, identify the common pattern.

Print:
```
## Override Analysis

| Category | Count | Pattern | Sections affected |
| --- | --- | --- | --- |
| {category} | {count} | {pattern description} | {common sections} |
```

### Step 3: Propose Checks

For each identified pattern, propose one of three check types:

**Type A: New verify-artifact check (deterministic)**
Best for: structural issues that can be detected mechanically.
Example: "Outcomes section must contain at least one number" → add to verify-artifact Check 4 (Evidence Signals).

**Type B: New evaluate-artifact grade cap (deterministic threshold)**
Best for: quality issues that need a scoring threshold.
Example: "If no competitive differentiation mentioned, cap grade at B" → add to evaluate-artifact grade caps.

**Type C: New quality-loop diagnosis rule (targeted fix)**
Best for: recurring weak sections that need specific research patterns.
Example: "When Edge Cases scores Weak, search for '{product area} failure modes' before revising" → add to quality-loop Step 5 (Context Fetch).

For each proposed check, provide:

```
### Proposed Check: {name}

**Type:** A (verify-artifact) | B (evaluate-artifact cap) | C (quality-loop rule)
**Pattern it catches:** {description from override analysis}
**Override examples:** {list the specific overrides that would have been caught}
**Implementation:**

{Exact text to add to the relevant skill file, with the specific location}

**False positive risk:** {low/medium/high} — {explanation}
```

### Step 4: PM Decides

Present all proposed checks and ask the PM:
```
{n} checks proposed from {m} overrides. For each:
- **Accept** — I'll add it to the skill file
- **Modify** — tell me what to change
- **Skip** — not worth adding (explain why so I learn)
```

### Step 5: Implement Accepted Checks

For each accepted check:
1. Read the target skill file (verify-artifact, evaluate-artifact, or quality-loop)
2. Add the check in the specified location
3. Mark the source overrides as `"convertedToCheck": true` in override-log.json
4. Record the conversion:

Update override-log.json — for each converted override, set:
```json
{
  "convertedToCheck": true,
  "checkName": "{name of the new check}",
  "checkType": "A|B|C",
  "convertedAt": "{ISO 8601}"
}
```

Print:
```
## Checks Implemented

| Check | Type | Skill modified | Overrides resolved |
| --- | --- | --- | --- |
| {name} | {type} | {skill} | {count} |

The factory is now smarter. These patterns will be caught automatically on future runs.
```

### Step 6: Report Factory Learning Velocity

Print the overall factory learning stats:
```
## Factory Learning

- Total overrides logged: {n}
- Converted to checks: {m} ({percentage}%)
- Remaining unconverted: {n - m}
- Override rate trend: {if enough data, show trend}
- Most common override category: {category}
- Checks added this session: {count}
```

## Rules

- Never propose a check for a single override. Patterns need 2+ data points.
- Never add prose rules to skill files. Every check must be deterministic (verify-artifact), threshold-based (evaluate-artifact), or action-specific (quality-loop).
- Keep false positive risk low. A check that fires incorrectly erodes PM trust in the factory.
- The goal is fewer overrides over time. If override rate is not declining, the checks are not working.
