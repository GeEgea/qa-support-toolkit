---
name: bug-report
description: Create structured, actionable bug reports ready for Jira or any issue tracker. Includes severity classification, reproduction steps, environment details, and expected vs actual behavior. Use this skill when the user says "report a bug", "found a bug", "log this issue", "create a bug ticket", "this isn't working", describes unexpected behavior, or needs help writing a clear bug report that developers can act on immediately.
---

# Bug Report

Write bug reports that developers can reproduce and fix without back-and-forth.

## Process

### 1. Gather information

Extract from the user's description:
- What happened? (actual behavior)
- What should have happened? (expected behavior)
- How to reproduce it? (exact steps)
- Where did it happen? (URL, screen, API endpoint)
- When did it start? (always, after a deploy, intermittent)
- Who is affected? (all users, specific role, specific browser)
- Any visual evidence? (screenshots, recordings, console logs)

### 2. Classify severity

| Severity | Criteria | Examples |
|----------|----------|---------|
| **Critical** | System down, data loss, security breach, no workaround | Login broken for all users, payments processing twice, data exposed publicly |
| **Blocker** | Core feature unusable, blocks other testing/work | Cannot complete checkout, form submission fails silently |
| **High** | Major feature impaired, workaround exists but painful | Search returns wrong results, export generates corrupted file |
| **Medium** | Feature partially working, acceptable workaround exists | Sorting doesn't persist after page refresh, date picker wrong format |
| **Low** | Cosmetic, minor inconvenience, edge case | Misaligned button on one breakpoint, typo in tooltip |

### 3. Structure the report

```
Title: [Component] - [What's broken] - [Context]
  Example: "Checkout - Payment fails silently when using saved card - Production"

Severity: [Critical | Blocker | High | Medium | Low]
Priority: [P1 | P2 | P3 | P4]
Component: [Module/Feature area]
Environment: [Browser, OS, device, environment URL, app version]
Affected Version: [Release version or commit hash]
Reporter: [Name]

## Description
[1-2 sentences: what is broken and the business impact]

## Steps to Reproduce
1. [Specific action — include URLs, test data, user role]
2. [Next step — be precise: "click the blue 'Submit' button", not "submit the form"]
3. [Continue until the bug manifests]

## Expected Result
[What should happen according to the spec or common sense]

## Actual Result
[What actually happens — include error messages verbatim]

## Evidence
- Screenshot: [attached]
- Console log: [attached or pasted]
- Network response: [status code, response body if relevant]
- Video: [link if available]

## Additional Context
- Frequency: [Always | Intermittent (X out of Y attempts) | One-time]
- Workaround: [Describe if one exists, or "None"]
- Regression: [Was this working before? If yes, since when did it break?]
- Related issues: [Links to related bugs or stories]
```

### 4. Labels and metadata

Apply consistent labels:
- `bug`
- Severity label: `critical`, `blocker`, `high`, `medium`, `low`
- Area: `frontend`, `backend`, `api`, `mobile`, `infrastructure`
- Source: `qa-testing`, `regression`, `exploratory`, `production`, `user-reported`

### 5. Output

Generate the report in the user's preferred format:
- **Jira-ready** — structured with Summary, Description (formatted), Priority, Labels, Components
- **Markdown** — for pasting into any tracker
- **Quick format** — condensed version for Slack/chat reporting

If connected to Jira, offer to create the ticket directly.

## Guidelines

- One bug per report — never combine multiple issues
- Reproduction steps must be exact: specific URLs, specific test data, specific clicks
- Always include environment details — "it doesn't work" is incomplete without context
- Distinguish between cosmetic, functional, and data bugs
- Include what you've already tried/ruled out to save developer investigation time
- If the bug is intermittent, note the reproduction rate (e.g., "fails 3 out of 5 attempts")
- Attach evidence — a screenshot is worth a thousand words
- If the user describes multiple bugs at once, split them into separate reports
