---
name: regression-plan
description: Build a regression test plan based on what changed — map code changes to affected features, prioritize critical paths, and generate an optimized regression suite. Use this skill when the user asks about "regression testing", "regression suite", "what could break", "impact analysis", "what to retest", "regression plan", is preparing a regression cycle, or needs to figure out which existing features might be affected by recent changes.
---

# Regression Plan

Identify what could break from recent changes and build a targeted regression suite.

## Process

### 1. Map the changes

Understand what changed:
- Which modules/components were modified?
- Were there dependency updates?
- Database schema changes?
- API contract changes?
- Configuration or environment changes?
- Third-party integration updates?

If connected to GitHub, pull recent PRs and diffs. If connected to Jira, pull resolved stories and bugs for the release.

### 2. Impact analysis

For each change, map the blast radius:

```
Change: [what was modified]
Direct Impact: [features that use this code directly]
Indirect Impact: [features that depend on the directly impacted features]
Data Impact: [data flows that pass through the changed area]
Integration Impact: [external systems that interact with the changed area]
```

Create an impact matrix:

| Changed Area | Directly Affected Features | Indirectly Affected | Risk Level |
|-------------|---------------------------|--------------------| -----------|
| Auth module | Login, registration, password reset | All authenticated flows | Critical |
| Payment API | Checkout, refunds | Order history, reports | Critical |
| User profile UI | Profile page, settings | Header (name display) | Medium |

### 3. Build the regression suite

Organize tests by priority tier:

**Tier 1 — Smoke (always run, ~15 min)**
- Application loads
- Login/logout works
- Core navigation functional
- Key API health checks pass
- Critical business flow completes end-to-end

**Tier 2 — Critical Path (~1-2 hours)**
- All user journeys that generate revenue or handle sensitive data
- Features directly impacted by the changes
- Integration points with external systems
- Data integrity validations

**Tier 3 — Expanded (~4-8 hours)**
- Features indirectly impacted by changes
- Cross-feature interactions
- Permission-based scenarios
- Edge cases on modified features
- Performance-sensitive operations

**Tier 4 — Full (~1-2 days)**
- Complete feature coverage
- All user role combinations
- All supported browsers/devices
- Accessibility regression
- Localization (if applicable)

### 4. Optimize for time

When time is limited, provide a recommendation:

- **< 1 hour available**: Tier 1 only + highest-risk items from Tier 2
- **Half day**: Tiers 1 + 2
- **Full day**: Tiers 1 + 2 + 3
- **Multiple days**: Full regression (all tiers)

For each tier, list the specific test cases to execute, estimated time, and who should run them.

### 5. Track regression results

Provide a results tracking template:

```
Regression Cycle: [release/version]
Date: [execution date]
Executed by: [tester(s)]
Tier: [which tiers were executed]

Summary:
- Total cases: ___
- Passed: ___
- Failed: ___
- Blocked: ___
- Not executed: ___
- Pass rate: ___%

Regressions Found:
1. [Description] — Severity: [X] — Ticket: [link]
2. [Description] — Severity: [X] — Ticket: [link]

Recommendation: [GO / NO-GO with justification]
```

## Guidelines

- Not everything needs regression testing every time — prioritize based on actual change impact
- Smoke tests should be fast enough to run on every deploy
- If the same areas keep breaking, they need better automated test coverage
- Track regression defect trends — recurring regressions signal architectural issues
- A regression plan is a living document — update it as the product evolves
- Consider data dependencies: a database migration can affect features that weren't touched in code
- Flag "fragile" areas that historically break — these always go in Tier 2 regardless of whether they were directly changed
