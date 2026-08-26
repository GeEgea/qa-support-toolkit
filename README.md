<div align="center">

# 🧪 qa-support-toolkit

### Open-source Claude AI Plugin for QA Engineering
**6 skills** · Junior & Pleno · Day-to-day execution

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-6%20ready-4f46e5)]()
[![Level](https://img.shields.io/badge/level-Junior%20%2B%20Pleno-22c55e)]()
[![Claude AI](https://img.shields.io/badge/Built%20for-Claude%20AI-orange)](https://claude.ai)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/GeEgea/qa-support-toolkit/pulls)

*Built by a QA Engineer who got tired of writing the same things from scratch every sprint.*

</div>

---

## What is this

A Claude AI plugin with **6 production-ready QA skills** for the most common daily tasks — structured bug documentation, test case writing, regression planning, exploratory testing, and status reporting.

Each skill is a pre-configured instruction set. **Install once. Use on every project.**

No prompt engineering required. No starting from scratch. Consistent, structured QA output every time.

> **This is the public edition.**
> A broader private toolkit exists — with additional skills covering advanced topics, regulated domains, and domain-specific workflows.
> Interested? → **egea.ge@gmail.com**

---

## Skills (6)

---

### 🟢 Junior

---

#### [`bug-report`](skills/bug-report/)

**What it does:** Produces structured, complete bug reports ready for Jira or any issue tracker — every time, in the same format, with nothing missing.

**Input:** Any description of unexpected behavior — a sentence, a paragraph, a screenshot reference, or a conversation.

**Output:**
- Bug title: `[Component] — [What broke] — [Context]`
- Severity: Critical / Blocker / High / Medium / Low with classification criteria
- Exact reproduction steps with URLs, test data, and user role
- Expected vs. actual behavior — clearly separated
- Environment: browser, OS, app version, environment URL
- Evidence checklist: screenshot, console log, network response, video
- Frequency, workaround, and regression notes
- Jira-ready labels: `bug`, severity, area, source

**Formats:** Jira (Summary + Description + Priority + Labels) · Markdown · Slack quick format

**Best for:** Any QA documenting bugs during test execution, or anyone on the team who found something and needs to report it properly.

---

#### [`session-summary-generator`](skills/session-summary-generator/)

**What it does:** Generates a structured QA session summary from the conversation — instead of reconstructing what happened from memory at the end of the day.

**Input:** The current conversation (scanned automatically) — bugs raised, screens tested, observations made, flows covered.

**Output:**
- Bugs raised: title and inferred severity
- Screens and flows covered
- Exploratory observations and insights
- Next steps and open action items
- Session status: In Progress / Blocked / Done

**Formats:** Paste-ready for standup · Jira comment · QA report

**Best for:** Closing any test session without losing what was found. Especially useful after exploratory or long regression sessions.

---

### 🔵 Pleno

---

#### [`test-case-generation`](skills/test-case-generation/)

**What it does:** Generates comprehensive, structured test cases from any input — user stories, acceptance criteria, feature descriptions, or plain language.

**Input:** User story, acceptance criteria, Jira issue, screenshot, or verbal description of the feature.

**Output per category:**
- **Positive (Happy Path):** core functionality, each acceptance criterion, expected user flows
- **Negative (Error Handling):** invalid inputs, unauthorized access, missing fields, timeouts
- **Edge Cases:** boundary values, empty states, concurrent operations, special characters
- **Security:** injection patterns, auth boundaries, session handling, sensitive data exposure
- **Usability:** keyboard navigation, error message clarity, loading states, responsive behavior

Each test case: ID · Title · Priority · Category · Preconditions · Numbered steps with concrete data · Expected result

**Formats:** Markdown table · Jira bulk import · CSV · Checklist

**Best for:** Sprint kickoff, new feature coverage, acceptance criteria validation.

---

#### [`regression-plan`](skills/regression-plan/)

**What it does:** Builds a targeted regression suite based on what actually changed — not "test everything" or "test nothing."

**Input:** List of changed modules, merged PRs, resolved stories, dependency or config changes.

**Output:**
- Change map: direct and indirect blast radius per change
- Impact matrix: changed area → affected features → risk level
- Tiered regression suite:
  - **Tier 1 — Smoke (~15 min):** app loads, login, core navigation, critical E2E
  - **Tier 2 — Critical Path (~1–2h):** revenue flows, directly impacted features
  - **Tier 3 — Expanded (~4–8h):** indirect areas, cross-feature interactions
  - **Tier 4 — Full (~1–2 days):** complete coverage, all roles, all browsers
- Time-based recommendation: what to run with 1h / half day / full day available
- GO / NO-GO recommendation template

**Best for:** Every sprint release, hotfixes, dependency upgrades.

---

#### [`exploratory-testing`](skills/exploratory-testing/)

**What it does:** Structures exploratory testing sessions using Session-Based Test Management (SBTM) — disciplined, reportable, and traceable.

**Input:** Feature or area to explore, time available, specific concerns, what's already covered by scripted tests.

**Output:**
- Test charter: `Explore [target] with [resources] to discover [risks]`
- Time allocation: setup, testing, investigation, reporting
- Guided tours selected per session: Feature Tour · Landmark Tour · Saboteur Tour · Bad Neighborhood Tour · and others
- Session notes template: running log with timestamps, bugs found, questions, areas not covered
- Session debrief: coverage, results, next session recommendation
- Each bug found gets a structured report via `bug-report`

**Best for:** New features before scripted tests exist, areas with recurring bugs, time-boxed risk investigation.

---

#### [`weekly-status-report`](skills/weekly-status-report/)

**What it does:** Compiles QA activity into a polished, audience-appropriate status update — without reconstructing the week from memory.

**Input:** Session summaries, Jira data (if connected), or description of the week's activity.

**Output calibrated to audience:**
- **QA / Internal:** full detail — every bug, every session, technical specifics, process notes
- **Engineering leadership:** escape rate, cycle time, risk areas, automation progress, blockers
- **Product / business:** release readiness, customer-impacting findings, timeline impact, plain-language risks

Structure: Summary → Key Metrics → Highlights → In Progress → Blockers → Next Steps

**Formats:** Slack / email · Formatted document · Slide-ready bullets

**Best for:** Every Friday. Stakeholder communication. Sprint retrospectives. Release cycles.

---

## Example output

> **skill:** `test-case-generation` · **input:** login with email and password

```
TC-001 | Successful login with valid credentials
Precondition: Registered user with confirmed email
Steps:
  1. Navigate to /login
  2. Enter valid email and password → Click "Sign in"
Expected: Redirect to dashboard · session token created · last login updated

TC-002 | Login with unregistered email
Expected: Generic error "Invalid credentials" — no field-level disclosure (security)

TC-003 | Password boundary — 1 character
Expected: Client-side validation error before submission

TC-004 | SQL injection in email field → input: admin'--
Expected: Input sanitized · no database error exposed
```

---

## Install

### Option A — Full plugin (recommended)
1. Download this repository as `.zip`
2. Keep `.claude-plugin/` and `skills/` at the root
3. Claude.ai → **Customize → Plugins → "+" → upload .zip**

### Option B — Individual skills
1. Open any skill folder → copy `SKILL.md`
2. Claude.ai → **Customize → Skills → New skill** → paste

---

## Repository structure

```
qa-support-toolkit/
├── .claude-plugin/
├── skills/
│   ├── bug-report/
│   │   └── SKILL.md
│   ├── test-case-generation/
│   │   └── SKILL.md
│   ├── regression-plan/
│   │   └── SKILL.md
│   ├── exploratory-testing/
│   │   └── SKILL.md
│   ├── weekly-status-report/
│   │   └── SKILL.md
│   └── session-summary-generator/
│       └── SKILL.md
├── LICENSE
└── README.md
```

---

## More skills available

> This repository covers the most common day-to-day QA tasks.
> A broader private toolkit exists — additional skills for advanced topics, regulated domains, API testing, test automation, log analysis, accessibility, and more.
>
> Built on demand, configured for your team's context.
> 📩 **egea.ge@gmail.com**

---

## Author

<div align="center">

**Geovana Egea**

*Quality Engineering Lead | AI Evaluation & QA Automation | WCAG · Fintech · Product*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Geovana%20Egea-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/geovana-egea/)
[![Email](https://img.shields.io/badge/Email-egea.ge%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:egea.ge@gmail.com)

</div>

---

<div align="center">

MIT License · Free to use, fork and adapt with attribution

*If this toolkit saved you time, leave a ⭐ — it helps others find it.*

</div>
