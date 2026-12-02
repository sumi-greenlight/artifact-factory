# Artifact Factory

A generic, company-neutral artifact factory for product management. Produces graded PM artifacts (mission briefs, vision docs, dev handoffs) through a disciplined pipeline: draft → verify → evaluate → quality loop → multi-agent review → grade persistence.

## How It Works

The factory is a set of Claude Code skills that chain together:

```
run-artifact-factory (orchestrator)
  → agent-pm (drafts the artifact)
  → verify-artifact (11 deterministic checks)
  → detect-conflicts (Gate 4 — portfolio cross-ref)
  → verify-codebase-claims (Gate 5 — hallucination detection)
  → review-platform-context (architecture fit check)
  → evaluate-artifact (rubric grading)
  → quality-loop (revise until grade threshold met)
  → agent-cpo (strategic evaluation)
  → agent-pmm (market context & positioning)
  → convert-override (learns from PM corrections)
  → weekly-competitive-scan (competitive intelligence)
```

## Setup for Your Organization

Before using the factory, configure your context in this file or referenced files:

### 1. Organization Context
Define your product, target users, competitors, and strategic moats. The agent skills read this context to tailor their evaluations.

### 2. Repo Map (for review-platform-context and verify-codebase-claims)
Map your services to their local repo paths:

```
| Service | Path | What it covers |
|---------|------|----------------|
| Backend | /path/to/backend/CLAUDE.md | Core API, data models |
| Frontend | /path/to/frontend/CLAUDE.md | UI framework, components |
```

### 3. Competitor List (for weekly-competitive-scan)
List the competitors you want to monitor:

```
| Competitor | Focus areas |
|-----------|-------------|
| Competitor A | Features, pricing, AI |
| Competitor B | Integrations, enterprise |
```

## Directory Structure

```
factory/              # Factory working directory
  grades.json         # Grade history for all factory runs
  decisions.json      # Portfolio decision index
  override-log.json   # PM override log (feeds convert-override)
  signals/            # Competitive and customer signals
  {run-id}/           # Per-run archives (draft, artifact, review)
briefs/               # Approved mission briefs
visions/              # Approved vision docs
dev-ready-artifacts/  # Approved dev handoffs
```

## Core Principles

1. **Every claim must have a source.** No invented data.
2. **Every section must have real content.** No placeholders.
3. **Every engineering reference must be grounded in actual code.**
4. **The quality loop runs fully.** No skipping verification.
5. **Every override is logged.** No silent corrections.
6. **PM voice: succinct, impactful, executive-readable.** No filler.
