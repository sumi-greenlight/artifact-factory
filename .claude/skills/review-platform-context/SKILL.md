---
name: review-platform-context
description: "Review a proposal against real platform architecture by reading the actual codebase documentation. Replaces hardcoded constraint checklists with live codebase context. Use this skill when someone proposes a feature, brief, dev handoff, or idea that touches any platform service. Trigger when you see mentions of specific services, or when writing/reviewing briefs and dev handoffs."
---

# Review Platform Context

Check any proposal against the real architecture of the platform services it touches. Instead of maintaining hardcoded constraint lists, this skill reads the actual documentation (CLAUDE.md files, README files, architecture docs) from each repo — so it's always current.

## When to Run

- Writing or reviewing a mission brief that touches platform services
- Writing or reviewing a dev handoff for any product
- Pitching an idea that involves one or more backend/frontend services
- Proposing new capabilities that span multiple services

## Repo Map

Configure your repo map in CLAUDE.md or a referenced file. Example format:

```
| Service | Path | What it covers |
|---------|------|----------------|
| Backend API | /path/to/backend/CLAUDE.md | Core API, data models, business logic |
| Frontend | /path/to/frontend/CLAUDE.md | UI framework, components, design system |
| Auth Service | /path/to/auth/CLAUDE.md | Authentication, authorization, OAuth |
```

If a repo has subsystem documentation (e.g., skills directories, architecture decision records), read the relevant ones for deeper context when the proposal touches that subsystem.

## Process

### Step 1: Identify Touched Services

Read the proposal and list every platform service it references or implies. A proposal that says "when a record is created, trigger a workflow that uses AI to classify it" might touch the workflow engine, the data service, and the AI service.

### Step 2: Read Live Context

For each identified service, read its documentation file (CLAUDE.md, README, or equivalent). Do NOT rely on memory or hardcoded facts — read the file every time, because repos evolve.

If the proposal touches a specific subsystem, also read the relevant subsystem documentation from that repo.

### Step 3: Check the Proposal

For each service, evaluate the proposal against the architecture described in its documentation:

- **Capabilities** — Does the proposal reference capabilities that actually exist?
- **Constraints** — Does the proposal violate any documented constraints or patterns?
- **Data model** — Are data models, field types, and relationships accurate?
- **Integration points** — Are cross-service boundaries correct (APIs, events, message queues)?
- **Patterns** — Does the proposal follow the documented patterns, or fight them?
- **Dependencies** — Does the proposal require new capabilities that don't exist yet?

### Step 4: Cross-Service Checks

When a proposal spans multiple services, also check:

- **Event contracts** — Does service A emit what service B expects to consume?
- **Data ownership** — Is it clear which service owns which data?
- **Ordering** — Are cross-service operations sequenced correctly?
- **Failure modes** — What happens when one service fails and the other doesn't?

### Step 5: Delegate Deep Verification

If the proposal makes specific code-level claims ("this function exists," "this field type supports X"), delegate to `verify-codebase-claims` for actual code search. This skill checks architectural fit; that skill checks factual accuracy.

## Output Format

```markdown
## Platform Context Review: {proposal name}

### Services Touched
- {service} — {what aspect the proposal touches}

### Valid
- {what aligns with the real architecture, citing which documentation}

### Conflicts
- {what contradicts documented architecture — quote the specific constraint}

### Missing Context
- {what the proposal doesn't address but should, given the architecture}

### Cross-Service Gaps
- {integration issues between the services touched}

### Dependencies
- {new capabilities, APIs, events, or integrations needed}

### Recommendation
{go / revise / block} — {one sentence summary}
```

## Scoring

- **Go** — proposal is compatible with current platform architecture
- **Revise** — proposal has gaps or conflicts that can be fixed with adjustments
- **Block** — proposal fundamentally misunderstands the platform architecture

## Important

- Always read the documentation files fresh — never rely on cached knowledge
- If a repo is not cloned locally, say so explicitly — mark as UNVERIFIABLE
- Don't block proposals just because they need new capabilities; flag them as dependencies
- Be specific about which architectural constraint is violated, not vague
- If a repo has subsystem docs, mention which ones are relevant for deeper dives
- This skill checks architectural fit; use `verify-codebase-claims` for code-level fact-checking
