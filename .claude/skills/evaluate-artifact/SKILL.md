---
name: evaluate-artifact
description: "Grade a mission brief or dev handoff against the quality rubric. Produces a machine-readable JSON scorecard with section scores, quality dimensions, grade caps, overall grade, and diagnosis of gaps. Use when someone says 'grade this brief,' 'evaluate this artifact,' 'score this,' 'how good is this brief,' or as part of the quality-loop cycle."
---

# Evaluate Artifact

Grade a mission brief or dev handoff against the quality rubric. Output is a structured JSON scorecard — not prose, not a pep talk, not suggestions. A scorecard.

**Your job is to be the toughest, most honest evaluator.** A B is a B. Don't soften it. Don't say "almost an A." The PM needs to know exactly where the artifact stands so the quality loop can fix it.

## How to Run

Input: artifact file path + artifact type (mission-brief or dev-handoff)

## The Process

### Step 1: Read References

Before scoring anything:
1. Read the appropriate rubric:
   - Mission brief: `.claude/skills/review-mission-brief/references/grading-rubric.md`
   - Dev handoff: `.claude/skills/review-dev-handoff/references/prd-grading-rubric.md`
2. Read the scorecard schema: `.claude/skills/quality-loop/references/scorecard-schema.md`

### Step 2: Read the Artifact

Read the artifact file. Parse frontmatter and body.

### Step 3: Score Every Section

For each section defined in the scorecard schema for this artifact type:

1. **Find the section** in the artifact. If it doesn't exist → Missing (score 0).
2. **Rate against rubric criteria.** Use the detailed criteria table for each section. Be literal:
   - Does the Objective cite specific evidence with numbers? If not, it's not Strong.
   - Does Outcomes have baselines AND targets AND failure signals? All three or it's not Strong.
   - Are edge cases 5-7+ across multiple categories? Count them.
   - Are supporters named with actual quoted feedback? Not templated?
3. **Assign rating:** Strong (90), Present (65), Weak (35), Missing (0)
4. **Document strengths** — what's working (be specific, cite the text)
5. **Document gaps** — what's missing or insufficient (be specific)
6. **Write fix** — one concrete action to improve this section

**Common traps to avoid:**
- Don't give Strong for "sounds professional." Strong requires specific evidence, data, and completeness per rubric.
- Don't conflate effort with quality. A long section can still be Weak if it's generic.
- Sections marked `[NEEDS HUMAN INPUT]` are rated on their non-human-input content. If the ONLY content is `[NEEDS HUMAN INPUT]`, it's Missing. If there's substantive content plus a human input marker, rate the substantive content.

### Step 4: Score Quality/Readiness Dimensions

**Mission Brief — 4 dimensions:**
- **Domain Expertise & Deep Thinking:** Evidence triangulated? Competitive angle thoughtful? Edge cases reveal genuine understanding? NOT included list is deliberate?
- **Writing Quality:** No strikethrough/placeholder text? Consistent formatting? One page? Clear to a new team member?
- **AI-Assisted Quality Check:** Did the author catch logical inconsistencies? Metrics connect to objective? Edge cases covered in verification?
- **Executive Standard:** Would a senior leader put their name on this? Coherent evidence-based story?

**Dev Handoff — 4 dimensions:**
- **Engineering Clarity:** Can an engineer read this and build it without questions?
- **Scope Discipline:** In/out boundaries razor sharp?
- **Visual & Prototype Support:** Prototype + walkthrough + system flow present?
- **Traceability:** Full chain Vision → Brief → Handoff → Work Units → Epics?

### Step 5: Check Grade Caps

Scan for cap triggers BEFORE computing the grade:

**Mission Brief caps:**
- Scan all sections: any rated Missing? → cap at C
- Scan Outcomes section text for: "TBD", "check metric", "[insert", "placeholder", "to be determined" → cap at C
- Scan dimensions: any rated Weak? → cap at B

**Dev Handoff caps:**
- Scan all sections: any rated Missing? → cap at C
- Scan Work Breakdown and Success Criteria for "TBD" → cap at C
- Scan dimensions: any rated Weak? → cap at B
- Check Supporters section: no named supporters? → cap at B

### Step 6: Compute Overall Grade

1. Average all section scores → sections_avg
2. Average all dimension scores → dimensions_avg
3. Overall score = (sections_avg * 0.7) + (dimensions_avg * 0.3)
4. Map score to grade using the grade scale
5. Apply grade caps — final grade = min(calculated grade, cap grade)

### Step 7: Diagnose

Produce the diagnosis block:

1. **weakestSections** — bottom 3 sections by score
2. **primaryBlocker** — the single most impactful thing holding the grade back. If a grade cap is active, that's the blocker.
3. **missingContext** — for each weak section, what SPECIFIC information would improve it? Not "needs more evidence" but "needs adoption rate baseline from analytics for Outcomes targets."
4. **suggestedActions** — concrete next steps:
   - `type: "search"` — web search with specific query + reason
   - `type: "read"` — read a file in the repo + reason
   - `type: "human"` — needs human input + what specifically

### Step 8: Output Scorecard

Print the full JSON scorecard per the schema. Then print a human-readable summary:

```
## Scorecard: {artifact title}

**Grade: {finalGrade}** (score: {overallScore}/100)
{if capped: "Capped at {cappedGrade} — {cap reason}"}

### Sections
| Section | Rating | Score | Key Gap |
|---------|--------|-------|---------|
| Objective | Strong | 90 | — |
| User Goal | Present | 65 | Generic goal, not persona-specific |
| ... | ... | ... | ... |

### Dimensions
| Dimension | Rating | Score |
|-----------|--------|-------|
| Domain Expertise | Strong | 85 |
| ... | ... | ... |

### Primary Blocker
{primaryBlocker}

### To Improve
1. {suggestedAction 1}
2. {suggestedAction 2}
3. {suggestedAction 3}
```

## Key Rules

- **Be honest.** The scorecard is useless if it's inflated. Grade exactly what the rubric says.
- **Be specific.** "Weak outcomes" is not a diagnosis. "Outcomes targets are vague — says 'increase adoption' without a number, baseline, or failure signal" is.
- **Grade caps are hard rules.** A missing section means C max. No exceptions, no "but the rest is really good."
- **Score the artifact as it is, not as it could be.** Don't give credit for potential.
- **Diagnose for the loop.** Your diagnosis feeds the quality loop's next cycle. The more specific your suggested actions, the better the revision will be.
