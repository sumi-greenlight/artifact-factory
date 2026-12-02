---
name: verify-codebase-claims
description: "Verify that engineering claims in PM artifacts match the actual codebase. Gate 5 (Hallucination Detection) of the artifact factory. Catches invented APIs, deprecated references, wrong service names, and assumed capabilities. Use when someone says 'verify codebase claims,' 'check engineering accuracy,' or automatically as part of the factory pipeline for artifacts that reference codebases."
---

# Verify Codebase Claims

Gate 5 of the artifact factory. Every engineering-adjacent claim in a PM artifact is validated against the actual source code. This prevents the most dangerous kind of hallucination: confidently describing capabilities that don't exist.

## When to Run

- Automatically on any brief or dev-handoff that references codebases
- Manually when reviewing a technical proposal: "verify codebase claims in this brief"
- As part of run-artifact-factory Step 3 (quality loop) when engineering claims are present

## Process

### Step 1: Extract Claims

Read the artifact and extract every statement that makes a claim about existing code, APIs, services, or capabilities. Claims to extract:

| Claim type | Example | What to verify |
| --- | --- | --- |
| Service exists | "The retry logic handles 429s" | Does the retry logic exist? Does it handle 429s? |
| API/method exists | "GetRunIntelligence API endpoint" | Does this endpoint exist in the codebase? |
| Behavior assertion | "Data accumulates across steps" | Is this how the data flow actually works? |
| Pattern reference | "filterMissingInputs routes errors" | Does this function exist? Does it do what's described? |
| Component exists | "The DataInspector component" | Does this UI component exist? |
| Workflow pattern | "Workflows handle retry with backoff" | Is this the actual retry pattern? |
| Data model | "CompletedWithErrors status" | Does this status value exist in the enum? |
| Configuration | "RetryPolicy on the task config" | Does this config field exist on the model? |

### Step 2: Verify Each Claim

For each extracted claim:

1. **Identify the repo** — Which codebase is this claim about? Use the repo map defined in your project's CLAUDE.md or configuration.

2. **Search for evidence** — Use Grep/Glob to find the referenced code:
   - Function names: search for the exact function name
   - APIs: search for the endpoint or method name
   - Models: search for the struct or type definition
   - Components: search for the component class or selector
   - Enum values: search for the specific value

3. **Classify the result:**
   - **VERIFIED** — Claim matches code. Record the file path and line number.
   - **INACCURATE** — Code exists but claim misrepresents it (wrong behavior, wrong parameters, wrong scope)
   - **NOT FOUND** — No matching code found in the expected repo
   - **DEPRECATED** — Code exists but is marked deprecated or in a legacy path
   - **UNVERIFIABLE** — Repo not available locally or claim is too vague to verify

### Step 3: Produce Verification Report

```json
{
  "artifactPath": "briefs/feature-name.md",
  "totalClaims": 12,
  "verified": 9,
  "inaccurate": 1,
  "notFound": 1,
  "deprecated": 0,
  "unverifiable": 1,
  "claims": [
    {
      "claim": "filterMissingInputs routes errors to fallback path",
      "section": "What We're Building",
      "line": 71,
      "repo": "backend",
      "result": "VERIFIED",
      "evidence": "backend/internal/workflow/helpers.go:563-572",
      "note": "Function exists, routes missing inputs to fallback path"
    },
    {
      "claim": "CompletedWithErrors status value",
      "section": "What We're Building",
      "line": 52,
      "repo": "backend",
      "result": "NOT FOUND",
      "evidence": null,
      "note": "This status value does not exist yet — it is a PROPOSED new value, not existing code. The brief correctly proposes adding it."
    }
  ]
}
```

### Step 4: Distinguish Existing vs Proposed

Critical distinction: some claims describe what EXISTS and some describe what will be BUILT. The brief should make this clear.

- If a claim describes existing code → it must be VERIFIED or flagged
- If a claim describes proposed new code → mark as PROPOSED (not a hallucination)
- If a claim ambiguously implies something exists when it doesn't → flag as INACCURATE with the note "implies existing but code not found — clarify as proposed"

### Step 5: Print Results

```
## Codebase Verification: {artifact name}

**{verified}/{total} claims verified** — {inaccurate} inaccurate, {notFound} not found, {unverifiable} unverifiable

### Issues Found
| Claim | Section | Result | Detail |
| --- | --- | --- | --- |
| {claim} | {section} | INACCURATE | {what's wrong} |
| {claim} | {section} | NOT FOUND | {what was expected vs reality} |

### Verified Claims
{list of verified claims with file:line evidence}
```

If all claims verify: `All {n} codebase claims verified. No hallucinations detected.`

## Severity

- **INACCURATE** claims are HIGH severity — the artifact says something wrong about existing code
- **NOT FOUND** for existing-code claims is HIGH severity — the artifact references code that doesn't exist
- **NOT FOUND** for proposed-code claims is ACCEPTABLE — just ensure the brief marks them as proposed
- **DEPRECATED** is MEDIUM severity — the artifact references code that may be removed

## No Shortcuts

- Never assume code exists without searching for it
- Never mark a claim as VERIFIED without finding the actual file and line
- Never skip a claim because it "sounds right" — verify every one
- If a repo is not available locally, say so explicitly — do not guess
