# Contributing

Thanks for your interest in improving the Artifact Factory.

## How to Contribute

1. **Fork the repo** and create a branch from `main`
2. **Make your changes** — keep skills company-neutral and generic
3. **Test your changes** by running the skills in Claude Code against a sample artifact
4. **Open a pull request** with a clear description of what changed and why

## What Makes a Good Contribution

- **New checks for verify-artifact** — if you've found a common PM artifact failure mode that can be detected mechanically, propose a new check
- **Rubric improvements** — clearer criteria, better examples, edge cases the current rubric misses
- **New agent perspectives** — additional review angles beyond CPO/PM/PMM
- **Bug fixes** — typos, broken cross-references between skills, inconsistent terminology

## Guidelines

- Keep all content **company-neutral**. No company names, product names, or internal references.
- Skills should be **opinionated but configurable**. Strong defaults, but users can override via their CLAUDE.md.
- Every check in verify-artifact must be **deterministic** — binary pass/fail, no judgment calls.
- Every claim about quality must reference the **grading rubric**. No ad-hoc standards.
- **No invented data** in examples. Use obviously fake placeholders ("Competitor A") not plausible-sounding fake data.

## Skill File Format

Each skill lives in `.claude/skills/{skill-name}/SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name
description: "One-line description for the skill registry"
---
```

Reference files go in `.claude/skills/{skill-name}/references/`.

## Questions?

Open an issue to discuss before submitting large changes.
