---
name: verify-artifact
description: "Run deterministic checks on a mission brief or dev handoff before subjective evaluation. Catches structural issues, placeholders, anti-patterns, and broken references mechanically — no judgment needed. Use when someone says 'verify this brief,' 'check this artifact,' 'pre-check,' or automatically as the first step of quality-loop before evaluate-artifact runs."
---

# Verify Artifact: Deterministic Pre-Check

Run mechanical, pass/fail checks on a mission brief or dev handoff. These checks require zero judgment — they either pass or fail. This catches the stuff that shouldn't need an LLM to evaluate: missing sections, placeholder text, broken links, anti-patterns.

**Philosophy:** Every check here is a "lint rule" for PM artifacts. If it fails, the artifact has a structural defect that must be fixed before subjective grading is worth running. Don't waste tokens on evaluate-artifact when there's a `[TBD]` sitting in Outcomes.

## How to Run

Input:
- **Artifact path** — the file to verify
- **Artifact type** — `mission-brief` or `dev-handoff` (auto-detected from frontmatter `stage` field if present)

## The Checks

Run all 11 checks. Each produces a binary PASS/FAIL with specific details on failure.

### Check 1: Frontmatter Schema

Read the YAML frontmatter and validate required fields exist and have correct types.

**Mission Brief required fields:**
| Field | Type | Validation |
|-------|------|-----------|
| `id` | string | non-empty |
| `title` | string | non-empty |
| `status` | string | one of: `draft`, `review`, `approved`, `shipped` |
| `scope` | string | non-empty, not a placeholder |
| `dependencies` | array | must be array (can be empty) |
| `tags` | array | at least 1 tag |

**Dev Handoff required fields:**
| Field | Type | Validation |
|-------|------|-----------|
| `id` | string | non-empty |
| `title` | string | non-empty |
| `status` | string | one of: `draft`, `review`, `approved`, `shipped` |
| `scope` | string | non-empty, not a placeholder |
| `dependencies` | array | must be array (can be empty) |
| `tags` | array | at least 1 tag |
| `visionDoc` | string | non-empty path |

**Output:**
```
PASS: All required frontmatter fields present and valid
FAIL: Missing fields: [scope, dependencies]. Invalid: [status = "wip" — must be draft|review|approved|shipped]
```

### Check 2: Section Completeness

Scan for required H2 headings (## N. Section Name pattern). Check that each heading has content below it (not just whitespace or a single placeholder line).

**Mission Brief required sections (9):**
1. Objective
2. User Goal
3. What We're Building
4. Outcomes
5. Edge Cases
6. Verification
7. Who
8. Prototype
9. Supporters

**Dev Handoff required sections (10):**
1. Goal
2. Problem
3. Solution Summary
4. Deliverables
5. Success Criteria
6. Work Breakdown
7. What's Not Included
8. Dependencies & Risks
9. Testing & Validation
10. Supporters

**How to match:** Look for `## ` headings. Match by keyword — `## 1. Objective` and `## Objective` both match "Objective". A section is "empty" if the content between this heading and the next heading (or EOF) is fewer than 20 non-whitespace characters.

**Output:**
```
PASS: 9/9 sections present with content
FAIL: 7/9 sections present. Missing: [Prototype, Supporters]. Empty: [Verification — heading exists but no content]
```

### Check 3: Placeholder Detection

Scan the entire document body (not frontmatter) for placeholder patterns. Zero tolerance — any match is a FAIL.

**Patterns to scan for (case-insensitive):**
- `TBD`
- `TODO`
- `[insert`
- `[placeholder`
- `[Name]`
- `[date]`
- `[number]`
- `[metric]`
- `[feedback]`
- `[link]`
- `to be determined`
- `check metric`
- `lorem ipsum`
- `xxx`
- `___` (3+ underscores as a fill-in-the-blank)

**Exceptions — do NOT flag these:**
- Inside code blocks (``` fenced blocks)
- The literal text `[NEEDS HUMAN INPUT: ...]` — this is a valid marker from the quality loop, not a placeholder
- Inside quoted examples showing what NOT to do (lines that start with `**Bad**:`)

**Output:**
```
PASS: No placeholders found
FAIL: 3 placeholders found:
  - Line 41: "adoption rate target (TBD)" — in Outcomes section
  - Line 67: "[insert competitor name]" — in Objective section
  - Line 89: "[Name] — [feedback]" — in Supporters section
```

### Check 4: Evidence Signals

Heuristic checks that key sections contain measurable, evidence-grounded content. These are proxies, not perfect — but they catch the most common failure modes.

**Mission Brief checks:**

| Section | Check | How |
|---------|-------|-----|
| Objective | Contains at least 1 number, percentage, or metric | Scan for patterns: digits followed by `%`, `K`, `M`, numbers with context words like "tickets", "users", "days", "hours" |
| Objective | First sentence is problem-first, not system-first | Scan first sentence for system words: `gRPC`, `API`, `endpoint`, `data model`, `backend`, `database`, `schema`, `deployment`, `service`, `microservice`. If any found → FAIL with "Objective leads with system architecture, not user problem" |
| Outcomes | Contains at least 2 measurable targets | Scan for number+unit patterns (e.g., `30%`, `200ms`, `< 10%`, `>= 5`) — need at least 2 |
| Outcomes | Contains a failure signal | Scan for: `failure signal`, `failure:`, `if this doesn't work`, `fail`, `doesn't meet`, `falls below`, `drops below` |
| Edge Cases | At least 5 scenarios | Count items: H3 headings, numbered list items, or bold-prefixed items within the Edge Cases section |

**Dev Handoff checks:**

| Section | Check | How |
|---------|-------|-----|
| Goal | Contains a testable statement | Scan for action verbs: `validate`, `ship`, `deliver`, `enable`, `build`, `prove` |
| Success Criteria | Contains a concrete scenario | Scan for user-action language: `user`, `types`, `clicks`, `sees`, `receives`, `triggers` — need at least 2 |
| Work Breakdown | Contains specific technical references | Scan for: tool names, API references, function names, or component names — need at least 3 |
| Deliverables | At least 3 deliverables | Count numbered list items or H3 headings within the section |

**Output:**
```
PASS: All evidence checks passed
FAIL: 2 evidence gaps:
  - Objective: No numbers, percentages, or metrics found — needs specific evidence
  - Outcomes: No failure signal found — add "Failure signal: ..." statement
```

### Check 5: Anti-Pattern Detection

Scan for known anti-patterns that indicate slop or escape-hatch reasoning.

**Patterns to flag:**

| Anti-Pattern | Detection | Why it's bad |
|-------------|-----------|-------------|
| Comment slop | Lines starting with `<!-- ` that contain justifications: `workaround`, `temporary`, `for now`, `revisit`, `tech debt` | Agent escape hatch — hiding known problems in comments |
| Strikethrough text | `~~deleted text~~` anywhere in body | Unfinished editing left in the artifact |
| Duplicate sections | Same H2 heading appears more than once | Copy-paste error or agent confusion |
| Empty links | `[text]()` or `[text](#)` or `[](url)` | Broken references |
| Filler hedging | Sentences starting with: `It's worth noting that`, `It should be noted`, `Arguably`, `It goes without saying` | Padding that adds no content |
| Scope creep signals | Phrases: `we could also`, `nice to have`, `stretch goal`, `bonus`, `if time allows` in the main building section (NOT in "Not Included") | Ambiguous scope — these belong in "Not Included" with explicit deferral |

**Output:**
```
PASS: No anti-patterns detected
FAIL: 2 anti-patterns found:
  - Line 34: Strikethrough text "~~old approach~~" — remove or replace
  - Line 72: "we could also add analytics" in What We're Building — move to Not Included or remove
```

### Check 6: Cross-Reference Integrity

Verify that links and references in the artifact actually resolve.

**Checks:**
1. **Prototype URL** — `prototypeUrl` frontmatter field: if non-empty, must start with `http` or be a relative path that exists
2. **Vision doc link** — `visionDoc` frontmatter field: if present, the referenced file must exist relative to the artifact's directory
3. **Related projects** — `relatedProjects` frontmatter field: each project name should correspond to a sibling directory or a known project in the repo
4. **Inline links** — scan body for markdown links `[text](url)`: relative paths must resolve to existing files

**How to check relative paths:** Resolve relative to the artifact's parent directory. Use file existence check.

**Output:**
```
PASS: All cross-reference checks passed
FAIL: 2 broken references:
  - visionDoc: "../vision.md" — file not found at resolved path
  - Inline link line 45: [research doc](../../research/missing-file.md) — file not found
```

### Check 7: Formatting Hygiene

Quick structural checks that catch sloppy formatting.

**Checks:**
1. **Heading hierarchy** — no H4 (####) or deeper without a parent H3; no skipped levels (H1 → H3 without H2)
2. **Consistent list style** — if the document uses `-` for unordered lists, flag any `*` lists (or vice versa). Pick whichever appears first as the standard.
3. **Trailing whitespace sections** — sections where the content is just whitespace or newlines
4. **Frontmatter closed** — document starts with `---` and has a closing `---` before body content

**Output:**
```
PASS: Formatting checks passed
FAIL: 1 formatting issue:
  - Inconsistent list markers: document uses "-" (43 occurrences) but switches to "*" on lines 78, 82, 91
```

### Check 8: Source Citation (Gate 1)

Every factual claim — statistics, metrics, competitive intelligence, market data, user research findings — must be traceable to a source. This is Gate 1: no invented data.

**What counts as a source:**
- A URL (inline link or reference)
- A named document with a path
- A named person with context ("Jane confirmed in Nov 27 review")
- A dataset reference ("Analytics export, Nov 18, 2026: 1,000 error-filtered runs")

**What to scan:**
- Numbers in the Objective section — each number needs a traceable origin
- Competitive claims — each competitor mention needs a source
- User research findings — each user quote or behavior observation needs attribution
- Market data — percentages, growth rates, adoption figures need sources

**How to check:**
1. Extract every sentence in Objective, Outcomes, and Edge Cases that contains a number, percentage, or specific metric
2. For each, check if the same paragraph or a nearby paragraph contains a source (URL, named document, named person with context)
3. Sentences with numbers but no traceable source → FAIL

**Exceptions:**
- Targets and goals ("Target: 100%") don't need sources — they're aspirational
- Internal metrics with baseline labels ("Baseline: ~17%") are acceptable if the section explains where the baseline comes from
- Numbers inside "What We're Building" that describe proposed behavior don't need sources

**Output:**
```
PASS: All factual claims have traceable sources
FAIL: 2 unsourced claims:
  - Line 28: "10 million failures" — no source URL or document reference
  - Line 45: "Competitor X fixes 100K tasks/week" — no source URL
```

### Check 9: Consistency Gate (Downstream Artifacts)

When verifying a GTM plan or dev handoff that was generated FROM an approved brief, check that the downstream artifact is consistent with its source brief. This prevents drift between what was approved and what gets launched or built.

**Only runs when:** The artifact's frontmatter contains a `sourceBrief` field pointing to the brief it was generated from, OR the artifact is in a factory run directory alongside a brief.

**Checks:**
1. **Scope match** — the downstream artifact doesn't promise capabilities beyond what the brief's "What We're Building" section describes
2. **Outcome match** — success metrics in the downstream artifact trace back to the brief's Outcomes section (no invented vanity metrics)
3. **Exclusion respect** — the downstream artifact doesn't include items from the brief's "Not Included" list
4. **Audience match** — the downstream artifact targets the same audience as the brief

**Output:**
```
PASS: Downstream artifact consistent with source brief
FAIL: 2 consistency issues:
  - GTM plan promises "real-time health dashboard" which brief explicitly excluded
  - Dev handoff success criteria includes "50% adoption" which is not in brief outcomes
```

### Check 10: Human Readability (Inline URL Hygiene)

Vision docs, briefs, and dev handoffs are human documents first. Inline URLs in prose sections destroy readability — they break the narrative flow and make the doc look like a web scrape, not a PM artifact.

**What to scan:**
- All prose sections (Objective, User Goal, What We're Building, Outcomes, Edge Cases, Prototype, etc.)
- Look for inline markdown links: `[text](https://...)` or `([source](https://...))` patterns inside paragraph text

**What's allowed:**
- Links in frontmatter fields (prototypeUrl, demoUrl, visionDoc)
- Links in tables (source columns, reference tables)
- Links in dedicated "Sources" or "References" sections at the end of the document
- A single italic attribution line linking to a research doc
- Links in the Prototype section pointing to actual prototypes or evidence docs
- Links inside code blocks

**What fails:**
- `([source](url))` inline in prose paragraphs — move to a sources section or reference-style endnote
- Multiple `[text](url)` links scattered through narrative paragraphs — consolidate into a single attribution line or footnote section
- Any paragraph with 3+ inline links — the paragraph is a link dump, not prose

**How to fix (when the factory catches this):**
1. Strip inline URLs from prose
2. Add a single italic attribution line at the end of the section: `*Sources updated {date}. Full citations in [research doc](relative-path).*`
3. Or use reference-style links at the bottom of the document: `[1]: https://...`

**Output:**
```
PASS: No inline URLs in prose sections
FAIL: 7 inline URLs found in prose:
  - Line 90: ([source](https://...)) in competitor paragraph
  Fix: strip inline links, add attribution line pointing to research doc
```

### Check 11: Document Length

PM artifacts are human documents. If a reader can't finish it in one sitting, it hasn't been thought through enough. Enforce it.

**Word count limits (body content only — exclude frontmatter):**

| Artifact type | Target | Hard cap | Read time |
|---|---|---|---|
| Mission brief | 650-750 words | 1,000 words | 2-3 minutes |
| Vision doc | 3,000-4,000 words | 5,000 words | 10-15 minutes |
| Dev handoff | 1,500-2,000 words | 2,500 words | 5-7 minutes |

**How to count:** Strip YAML frontmatter (between `---` markers), count remaining words. Tables count — each cell's content counts as words.

**What fails (±100 word tolerance):**
- Brief over 1,100 words → FAIL. Under 1,100 is acceptable; under 1,000 is ideal.
- Vision doc over 5,100 words → FAIL.
- Dev handoff over 2,600 words → FAIL.

**How to fix (when the factory catches this):**
1. Competitive context: one sentence per competitor positioning + one attribution line to research doc. Don't reproduce the research inside the brief.
2. Edge cases: table rows with 1-2 sentence responses, not paragraphs.
3. What We're Building: scope description + deliverables. Competitive comparison belongs in a research doc, not inline.
4. Outcomes: table only — no prose between rows.
5. The principle: **richer but shorter.** Every sentence earns its place. If cutting a sentence doesn't lose meaning, cut it.

**Output:**
```
PASS: 847 words (target: 650-750, cap: 1,000)
FAIL: 2,523 words (cap: 1,000) — 2.5x over limit
  Fix: cut competitive context to 1-2 sentences per competitor, tighten edge cases, remove inline research
```

## Output Format

After running all 11 checks, produce a structured report:

```
## Verify: {artifact title}

**Result: {PASS | FAIL}** ({n}/11 checks passed)
**Type:** {mission-brief | dev-handoff}
**Path:** {artifact path}

| # | Check | Result | Details |
|---|-------|--------|---------|
| 1 | Frontmatter Schema | PASS | 6/6 fields valid |
| 2 | Section Completeness | FAIL | 7/9 — missing: Prototype, Supporters |
| 3 | Placeholder Detection | FAIL | 2 found (lines 41, 89) |
| 4 | Evidence Signals | PASS | All signals present |
| 5 | Anti-Patterns | PASS | None detected |
| 6 | Cross-References | FAIL | 1 broken link |
| 7 | Formatting Hygiene | PASS | Clean |
| 8 | Source Citation | PASS | All claims sourced |
| 9 | Consistency Gate | PASS | Matches source brief |
| 10 | Human Readability | PASS | No inline URLs in prose |
| 11 | Document Length | PASS | 847 words (cap: 1,000) |

### Failures (fix these first)

**[Check 2] Section Completeness:**
- Missing: Prototype — add ## 8. Prototype with link + walkthrough video
- Missing: Supporters — add ## 9. Supporters with named reviewers and their feedback

**[Check 3] Placeholder Detection:**
- Line 41: "adoption rate target (TBD)" — replace with specific number or mark as [NEEDS HUMAN INPUT: adoption rate baseline from analytics]
- Line 89: "[Name] — [feedback]" — remove template, add real supporter feedback or leave section empty with a note

**[Check 6] Cross-References:**
- visionDoc "../vision.md" not found — verify path or update frontmatter

### Blocking Grade

{YES | NO} — {reason}

If YES: "These failures would cap the artifact at grade C in evaluate-artifact. Fix before running subjective evaluation."
If NO: "All structural requirements met. Ready for evaluate-artifact."
```

Then output the machine-readable JSON:

```json
{
  "artifact": "{path}",
  "type": "{mission-brief | dev-handoff}",
  "timestamp": "{ISO 8601}",
  "passed": false,
  "checksRun": 11,
  "checksPassed": 7,
  "checks": {
    "frontmatter": { "passed": true, "fields": 6, "valid": 6 },
    "sections": { "passed": false, "found": 7, "required": 9, "missing": ["Prototype", "Supporters"], "empty": [] },
    "placeholders": { "passed": false, "count": 2, "locations": ["line 41: TBD", "line 89: [Name]"] },
    "evidence": { "passed": true, "gaps": [] },
    "antiPatterns": { "passed": true, "violations": [] },
    "crossRefs": { "passed": false, "broken": ["visionDoc: ../vision.md not found"] },
    "formatting": { "passed": true, "issues": [] },
    "sourceCitation": { "passed": true, "unsourced": [] },
    "consistency": { "passed": true, "issues": [] },
    "humanReadability": { "passed": true, "inlineUrls": 0, "locations": [] },
    "documentLength": { "passed": true, "wordCount": 847, "target": 750, "cap": 1000 }
  },
  "blockingGrade": true,
  "blockingReason": "Missing sections and placeholders cap at grade C"
}
```

## Integration with Quality Loop

When called from quality-loop, the verify step runs before evaluate-artifact:

1. **If verify PASSES** → proceed to evaluate-artifact for subjective grading
2. **If verify FAILS** → skip evaluate-artifact, go straight to REVISE with the deterministic failures as the fix list. These are mechanical fixes — the agent doesn't need to "diagnose" a missing section or a placeholder. It just needs to fix it.

This means the first 1-2 quality loop cycles handle structural issues (fast, cheap, deterministic) and later cycles handle subjective quality (slower, more tokens, judgment-based).

## Key Principles

1. **Binary, not fuzzy.** Every check is PASS or FAIL. No "mostly passes" or "close enough." That's what evaluate-artifact is for.
2. **Deterministic, not interpretive.** Two runs on the same artifact produce the same result. No LLM judgment involved in the checks themselves.
3. **Specific, not vague.** Every failure includes the line number, the offending text, and what to do about it.
4. **Cheap before expensive.** This costs a fraction of the tokens that evaluate-artifact uses. Run it first, always.
5. **Grade-cap aligned.** The checks here map directly to grade-cap triggers in the rubric. If verify fails, evaluate-artifact would cap the grade anyway — so skip it and fix the structural issues first.
