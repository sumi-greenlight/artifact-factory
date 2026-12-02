# Mission Brief Grading Rubric — Detailed Criteria

This document contains the detailed scoring criteria for each section and quality dimension. The review skill references this for consistent, reproducible grading.

## Section-Level Scoring Detail

### 1. Objective

| Rating | Criteria |
|--------|----------|
| Strong | **Leads with the user problem** — first sentence describes a broken experience, failed workflow, or pain point. Cites specific evidence (ticket count, metric with number, direct user quote with source, behavioral data). Shows downstream consequence of inaction. Explains strategic fit and differentiation. |
| Present | States the problem clearly but evidence is assertion-based ("users find it complex" without data). No competitive differentiation angle. OR: leads with system capabilities before establishing the problem. |
| Weak | Vague problem statement. No evidence at all. Reads like a feature request or system description, not a problem definition. |

**Problem-first test:** Read only the first sentence of the Objective. Does it describe something broken, painful, or failing for the user? If instead it describes what the system has, what the architecture looks like, or what data exists — it's solution-first and cannot score Strong. System capabilities belong in Section 3 (What We're Building).

**Structure for Strong objectives:** (1) The broken experience → (2) Evidence it's real → (3) Consequence of inaction → (4) Why we're positioned to fix it.

**Common failure modes:**
- Leading with system capabilities before establishing user pain
- "Our users find X complex" without any data to prove it
- Missing the "how does this strengthen our moats" angle entirely
- Confusing the solution with the problem ("we need to build an AI builder" is a solution, not a problem)
- Describing the technical gap without showing why it matters to the user

### 2. User Goal

| Rating | Criteria |
|--------|----------|
| Strong | Clear JTBD for each persona. Written in user's voice. Specific enough to be testable. |
| Present | User stories exist but are generic or could apply to any product. |
| Weak | Written from the builder's perspective, not the user's. Or missing entirely. |

### 3. What We're Building

| Rating | Criteria |
|--------|----------|
| Strong | Clear high-level description. Key components named and explained. Non-functional requirements listed. Explicit "NOT included" list with rationale for each exclusion. |
| Present | Description exists but is vague on components or missing the NOT included list. |
| Weak | Just a feature list. No architecture thinking. No exclusions. Or contains draft artifacts (strikethrough text, TODOs). |

**Red flags:**
- Strikethrough text left in (signals unfinished editing)
- No "not included" list (signals scope hasn't been thought through)
- Draft/TODO markers anywhere in this section

### 4. Outcomes

| Rating | Criteria |
|--------|----------|
| Strong | Every metric has: (1) a clear definition, (2) a current baseline, (3) a specific target number, (4) a rationale for why that target. Includes what failure looks like with specific thresholds. |
| Present | Metrics listed but targets are vague ("increase X") or missing baselines. No failure definition. |
| Weak | Placeholder text like "check metric" or "TBD." Metrics exist but aren't verifiable. |

**Automatic grade cap:** Any placeholder text in Outcomes (e.g., "check metric", "TBD", "[insert number]") caps the overall brief at C maximum. This is the most common failure mode.

**Failure definition examples:**
- Good: "Failure signal: < 10% AI-assisted creation rate after 60 days indicates the parser isn't accurate enough."
- Bad: No mention of failure at all.

### 5. Edge Cases

| Rating | Criteria |
|--------|----------|
| Strong | 5-7+ scenarios covering: ambiguous input, invalid input, scale limits, missing dependencies, conflicting instructions, adversarial use, and system failures. Each has a concrete example and expected system behavior. |
| Present | 3-4 scenarios but missing major categories (no scale testing, no adversarial input, no dependency failures). |
| Weak | 1-2 scenarios only. Surface-level thinking. |

**Categories to check for coverage:**
- Ambiguous/unclear user input
- Invalid or impossible requests
- Scale (what if 10,000x the expected volume?)
- Missing dependencies (integration doesn't exist, field doesn't exist)
- Conflicting instructions
- Adversarial or abusive input
- Network/system failures
- Rate limiting

### 6. Verification

| Rating | Criteria |
|--------|----------|
| Strong | Specific acceptance criteria for each scenario type (simple, complex, edge). A human or agent reading this could verify "done" without further context. |
| Present | Verification exists but criteria are vague or incomplete. |
| Weak | Just "test it" or "QA review" without specifics. |

### 7. Who

| Rating | Criteria |
|--------|----------|
| Strong | Named individuals with clear roles. RACI for cross-team work. Dependencies identified. |
| Present | Names listed but roles/ownership unclear. |
| Weak | Just team names without individuals. Or missing key roles. |

### 8. Prototype

| Rating | Criteria |
|--------|----------|
| Strong | Working prototype link AND walkthrough video link. Both accessible. |
| Present | One of the two (prototype or video) but not both. |
| Weak | Broken links or no prototype at all. |

### 9. Supporters

| Rating | Criteria |
|--------|----------|
| Strong | Named individuals who have actually reviewed the brief. Their specific feedback and conditions are quoted. Mix of perspectives (technical, design, cross-functional). |
| Present | Names listed but feedback is generic or clearly templated. |
| Weak | Template placeholders. No actual conversations have happened. |
| Missing | Section doesn't exist. |

**Key principle:** "Silence is not approval." A supporters section with placeholder text is worse than no section at all, because it implies the author tried to fake alignment.

## Quality Dimension Deep Dive

### Domain Expertise & Deep Thinking

This dimension assesses whether the author actually understands the problem space or is just describing a feature. Signs of deep thinking:
- Evidence is triangulated (not just one data point)
- The competitive angle is thoughtful (not just "we're better")
- Edge cases reveal genuine understanding of failure modes
- The "not included" list shows deliberate scoping, not just "we ran out of time"

### Writing Quality

Check for:
- Strikethrough text or tracked changes left in
- Formatting inconsistencies (mixed bullet styles, inconsistent heading levels)
- Placeholder text anywhere
- Length (must be one page)
- Clarity (could a new team member understand this without context?)
- Dual-use (works as both a human doc and AI prompt)

### AI-Assisted Quality Check

This meta-dimension asks: did the author use AI to review their own brief before submitting? Signs they didn't:
- Placeholder text that any AI would flag
- Logical inconsistencies between sections (e.g., edge cases that aren't covered in verification)
- Metrics that don't connect to the stated objective
- Formatting issues that a quick review would catch

### Executive Standard

The ultimate question: would a senior leader put their name on this? This is about the gestalt — does the brief tell a coherent, evidence-based story about a problem worth solving, with a clear plan to solve it, measurable success criteria, and genuine team alignment?

## Grade Calculation Logic

```
IF any section is Missing:
  grade = max(C)
IF any Outcome has placeholder text:
  grade = max(C)
IF any quality dimension is Weak:
  grade = max(B)

ELSE:
  count Strong sections and quality dimensions
  A = all Strong+ (sections and dimensions)
  B = mostly Strong, at most 1 Acceptable dimension
  C = mix of Strong and Present, some Weak
  D = multiple Missing or Weak
  F = draft state, major sections Missing
```
