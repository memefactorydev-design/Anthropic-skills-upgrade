# Complete Skill Examples

## Example 1: frontend-design (Category 1 — Document Creation)

```yaml
---
name: frontend-design
description: Generates frontend design specifications from user requirements. Use when user provides wireframes, feature descriptions, or asks for "design specs", "component docs", or "design-to-code handoff".
---
```

**SKILL.md Body:**
- Clear instructions (specific, actionable)
- 3 worked examples (mockup → spec)
- Error handling (missing wireframes, unclear requirements)
- Reference to assets/design-template.md

**references/ Folder:**
- design-system.md (Figma design system spec)
- component-library.md (standard components)
- examples/ (3 good vs. bad specs)

---

## Example 2: github-workflow (Category 2 — Workflow Automation)

```yaml
---
name: github-workflow
description: Orchestrates GitHub operations: triage issues, review PRs, monitor CI. Use when user asks to "review PR", "triage issues", "check CI status", or "automate GitHub".
---
```

**SKILL.md Body:**
- Step-by-step workflow (triage → review → deploy)
- When to use (for teams managing repos)
- Error handling (permission issues, API rate limits)

**references/ Folder:**
- pr-review-checklist.md
- issue-triage-criteria.md
- ci-monitoring-guide.md

---

## Example 3: sentry-code-review (Category 3 — MCP Enhancement)

```yaml
---
name: sentry-code-review
description: Comprehensive code review using Sentry integration: checks for errors, performance issues, security vulnerabilities. Use when user uploads code, asks for "code review", or "find bugs".
---
```

**SKILL.md Body:**
- Coordinates Sentry API + code analysis
- Domain rules (security, performance, testing)
- Generates audit trail (who reviewed, when)

**references/ Folder:**
- sentry-api-guide.md
- best-practices.md
- example-reviews/ (3 real examples)

