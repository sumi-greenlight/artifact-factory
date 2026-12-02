---
name: weekly-competitive-scan
description: "Run a weekly competitive intelligence scan across all monitored competitors. Produces structured alerts with source URLs, severity, and implications. Use when someone says 'competitive scan,' 'what did competitors ship,' 'weekly scan,' or on a Monday schedule. Outputs feed into the factory as brief-triggering signals."
---

# Weekly Competitive Scan

Automated competitive intelligence loop. Scans all monitored competitors, produces structured alerts, and surfaces signals that may warrant a factory brief run.

## Competitors Monitored

Configure your competitor list in CLAUDE.md or a referenced file. Example format:

```
| Competitor | What to scan | Focus areas |
| --- | --- | --- |
| Competitor A | Core features, AI features, pricing | changelog, blog, announcements |
| Competitor B | New integrations, enterprise features | blog, changelog, releases |
| Competitor C | AI features, pricing changes | blog, what's new |
```

## Process

### Step 1: Scan Each Competitor

For each competitor, run 2-3 targeted web searches:
- `"{competitor name}" new features {current month} {current year}`
- `"{competitor name}" changelog {current month} {current year}`
- `"{competitor name}" AI {current year}`

Read the top results. Extract only NEW information (not previously captured).

### Step 2: Classify Each Signal

For each new signal found, classify:

```json
{
  "id": "signal-{competitor}-{date}-{n}",
  "competitor": "competitor-a",
  "date": "2026-11-29",
  "title": "Competitor A launches agent-to-agent workflow orchestration",
  "summary": "One paragraph describing what shipped and what it means",
  "sourceUrl": "https://...",
  "severity": "high|medium|low",
  "category": "feature|pricing|integration|ai|enterprise|platform",
  "implication": "One paragraph: how this affects your product specifically",
  "briefSuggested": true,
  "briefTopic": "Response to competitor agent orchestration"
}
```

**Severity guide:**
- **high** — Direct competitive threat to a core capability, pricing undercut, or feature that your customers are asking for
- **medium** — Relevant capability that doesn't directly threaten but changes the landscape
- **low** — Minor update, integration addition, or incremental improvement

**briefSuggested** is true when:
- Severity is high AND the signal relates to an area where you have no shipped response
- A customer signal cluster overlaps with this competitive move
- The signal invalidates an assumption in an existing approved brief

### Step 3: Save Signals

Save all signals to `factory/signals/competitive-{YYYY-MM-DD}.json`:

```json
{
  "scanDate": "2026-11-29",
  "signalsFound": 4,
  "highSeverity": 1,
  "mediumSeverity": 2,
  "lowSeverity": 1,
  "briefsSuggested": 1,
  "signals": [...]
}
```

### Step 4: Produce Weekly Digest

Print the digest for the PM:

```
## Competitive Scan: Week of {date}

**{n} signals found** — {high} high, {medium} medium, {low} low

### High Severity
| Competitor | Signal | Implication | Brief? |
| --- | --- | --- | --- |
| {name} | {title} | {one-line implication} | Yes: {topic} |

### Medium Severity
| Competitor | Signal | Implication |
| --- | --- | --- |
| {name} | {title} | {one-line implication} |

### Low Severity
{brief list}

---
**Suggested factory runs:**
{For each briefSuggested=true signal, print the suggested topic and why}

Say "run the factory on {topic}" to draft a brief from this signal.
```

### Step 5: Cross-Reference with Customer Signals

If `factory/signals/customer-*.json` files exist, check for overlap:
- Does a competitive signal match a customer feedback theme?
- If yes, upgrade the signal severity and add the customer evidence to the implication

## Verification Gate: Source Check

Every signal MUST have a sourceUrl that resolves to an actual page. Signals without sources are discarded, not included in the digest. This is Gate 1 (Source Citation Check) applied to competitive intelligence.

## Scheduling

Designed to run weekly on Mondays. Can also be run on-demand:
- "run competitive scan"
- "what did competitors ship this week"
- "weekly scan"

## No Shortcuts

- Never invent competitive signals. If a search returns nothing new, the digest says "No new signals this week."
- Never speculate about unannounced features. Only report what is publicly documented.
- Never inflate severity. A minor integration addition is low, not medium.
- Every signal has a source URL. No URL, no signal.
