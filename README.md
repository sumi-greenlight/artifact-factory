# Artifact Factory

A disciplined, AI-powered pipeline for producing graded PM artifacts. Drop in a topic, get back a mission brief, vision doc, or dev handoff that's been verified, evaluated, and reviewed by multiple agent perspectives.

Built as [Claude Code](https://claude.com/claude-code) skills.

## What It Does

```
Topic + Context
      │
      ▼
  ┌─────────┐
  │  Draft   │  agent-pm writes the artifact
  └────┬─────┘
       ▼
  ┌─────────┐
  │ Verify   │  11 deterministic checks (structure, placeholders, evidence, sources)
  └────┬─────┘
       ▼
  ┌─────────┐
  │Evaluate  │  Rubric grading (section scores, dimensions, grade caps)
  └────┬─────┘
       ▼
  ┌─────────┐
  │ Quality  │  Revise → re-evaluate loop until grade threshold met
  │  Loop    │
  └────┬─────┘
       ▼
  ┌─────────┐
  │ Review   │  Strategic, PM, Market, Senior PM perspectives
  └────┬─────┘
       ▼
  Graded Artifact → PM approves, redirects, or overrides
```

## Skills

### Core Pipeline
| Skill | Purpose |
|-------|---------|
| `run-artifact-factory` | Orchestrator — topic in, graded artifact out |
| `verify-artifact` | 11 mechanical pass/fail checks |
| `evaluate-artifact` | Rubric-based grading with JSON scorecard |
| `quality-loop` | Cyclic improve-until-threshold engine |
| `convert-override` | Turns PM corrections into new checks |

### Agents
| Skill | Purpose |
|-------|---------|
| `agent-pm` | Drafts briefs and dev handoffs |
| `agent-cpo` | Strategic evaluation and go/no-go |
| `agent-pmm` | Market context and competitive positioning |

### Gates
| Skill | Purpose |
|-------|---------|
| `detect-conflicts` | Portfolio cross-reference (Gate 4) |
| `verify-codebase-claims` | Hallucination detection against real code (Gate 5) |
| `review-platform-context` | Architecture fit check against live repos |

### Intelligence
| Skill | Purpose |
|-------|---------|
| `weekly-competitive-scan` | Competitor monitoring with structured alerts |

## Quick Start

1. **Clone this repo** into a directory where Claude Code can access it
2. **Configure your context** in `CLAUDE.md`:
   - Your organization, product, and target users
   - Your competitor list
   - Your repo map (paths to service codebases)
3. **Run the factory**: `/run-artifact-factory` with a topic

## How Grading Works

Every artifact is scored on two axes:

**Sections** (70% weight) — each rated Strong (90), Present (65), Weak (35), or Missing (0)

**Quality Dimensions** (30% weight) — Domain Expertise, Writing Quality, AI-Assisted Review, Executive Standard

Grade caps enforce hard rules:
- Any section Missing → capped at C
- Placeholder text in Outcomes → capped at C
- Any dimension Weak → capped at B

The quality loop runs up to 5 cycles, stopping when the target grade is met, cycles are exhausted, or improvement plateaus.

## The Override Learning Loop

When you override a factory output, the correction is logged. After 3+ overrides, run `/convert-override` to analyze patterns and propose new deterministic checks. Every correction becomes a check — the factory gets smarter over time.

## Artifact Types

| Type | Target length | Sections |
|------|--------------|----------|
| **Mission Brief** | 650-750 words | 9 sections (Objective through Supporters) |
| **Dev Handoff** | 1,500-2,000 words | 10 sections (Goal through Supporters) |
| **Vision Doc** | 3,000-4,000 words | Strategic north star |

## Philosophy

- **Every claim needs a source.** No invented data, ever.
- **Deterministic before subjective.** Cheap structural checks run before expensive LLM grading.
- **Grade caps are hard rules.** A missing section means C max, no exceptions.
- **Corrections become checks.** The factory learns from every PM override.
- **Stop intelligently.** Don't waste cycles when improvement has plateaued or needs human input.

## License

MIT
