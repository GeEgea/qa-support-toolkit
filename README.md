<div align="center">

# 🧪 qa-support-toolkit

### Open-source Claude AI plugin for QA Engineering
**13 skills** · Junior & Pleno level · Day-to-day execution

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-13%20ready-4f46e5)]()
[![Level](https://img.shields.io/badge/level-Junior%20%2B%20Pleno-22c55e)]()
[![Claude AI](https://img.shields.io/badge/Built%20for-Claude%20AI-orange)](https://claude.ai)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](https://github.com/GeEgea/qa-support-toolkit/pulls)

*Built by a QA Engineer who got tired of writing the same things from scratch every sprint.*

</div>

---

## What is this

A Claude AI plugin that gives your QA team **structured, reusable skills** for the most common daily tasks — test case writing, bug documentation, regression planning, release validation, and more.

Each skill is a pre-configured instruction set. **Install once. Use on every project.**

No prompt engineering required. No starting from scratch. Just consistent, structured QA output.

---

## The problem it solves

| Without this toolkit | With this toolkit |
|---|---|
| Write test cases from scratch every sprint | Generate structured cases in minutes |
| Inconsistent bug reports across the team | Jira-ready format, every time |
| Manual regression scope decisions | Risk-based plan from sprint changes |
| Friday scramble for status reports | 5-minute weekly summary generation |
| Log analysis guesswork | Root cause hypothesis with next steps |
| Test data invented on the spot | Valid, invalid and boundary values ready |

---

## Skills (13)

This package includes **9 full skills** and **4 Lite skills**.

The Lite skills cover the essential workflow for each topic. The full versions — with advanced coverage, multi-stack code generation, and domain-specific depth — are available in the **Pro package** (see below).

---

### 🟢 Junior — Full skills

---

#### [`bug-report`](skills/bug-report/)

**What it does:** Produces structured, actionable bug reports ready for Jira or any issue tracker — every time, in the same format, with nothing missing.

**Input:** Any description of unexpected behavior — a sentence, a paragraph, a screenshot reference, a conversation.

**Output:**
- Bug title following the pattern `[Component] — [What's broken] — [Context]`
- Severity classification: Critical / Blocker / High / Medium / Low — with criteria for each level
- Exact reproduction steps with specific URLs, test data, and user role
- Expected vs. actual behavior (clearly separated)
- Environment details: browser, OS, app version, environment URL
- Evidence checklist: screenshot, console log, network response, video
- Frequency, workaround, and regression notes
- Labels ready for Jira: `bug`, severity label, area, and source

**Formats:** Jira-ready (Summary + Description + Priority + Labels) · Markdown · Quick format for Slack

**Best for:** Any QA writing bugs during test execution, or anyone on the team who found something unexpected and needs to report it properly.

---

#### [`test-evidence`](skills/test-evidence/)

**What it does:** Creates professional test evidence documentation — execution logs, pass/fail summaries, traceability matrices, and test reports ready for audits, compliance review, or stakeholder sign-off.

**Input:** Test execution results (pass/fail/blocked per test case), bugs found, environment details, who tested and when. If connected to Jira, pulls execution data automatically.

**Output:**
- Executive summary: total cases, pass/fail/blocked counts, overall status
- Detailed results by feature: coverage, bugs, observations
- Traceability matrix: requirement → test case → result → bug found
- Coverage analysis: full, partial, and untested requirements explicitly listed
- Per-test-case evidence block: steps executed, observed results, artifacts attached
- Risk assessment: what wasn't tested and why, remaining risks
- GO / CONDITIONAL GO / NO-GO recommendation with justification
- Sign-off block for QA Lead, Dev Lead, and Product Owner

**Formats:** Word document · Markdown for Confluence · Spreadsheet · Jira comment

**Best for:** Projects with audit requirements, regulated domains, or any release that needs formal QA sign-off.

---

#### [`session-summary-generator`](skills/session-summary-generator/)

**What it does:** Generates a structured QA session summary from the conversation — instead of reconstructing what happened from memory at the end of the day.

**Input:** The current conversation (scanned automatically) — skills used, bugs raised, screens tested, observations made.

**Output:**
- Skills used (matched to actual skill names from the QA plugin family)
- Bugs raised: title and inferred severity
- Screens and flows mapped
- Creative insights and exploratory observations that emerged
- Next steps and action items
- Session status: Em andamento / Bloqueado / Concluído
- Project/context identification

**Formats:** Ready to paste into QA Command Center · Compact version for Slack standup · Jira comment for a specific ticket

**Best for:** Closing any QA session without losing what was found. Especially useful after exploratory sessions where notes are scattered.

---

### 🔵 Pleno — Full skills

---

#### [`test-case-generation`](skills/test-case-generation/)

**What it does:** Generates comprehensive, structured test cases from any input — user stories, requirements, PRDs, screenshots, or verbal descriptions.

**Input:** User story, acceptance criteria, feature description, Jira issue key (if connected), screenshot, or plain language explanation.

**Output per category:**
- **Positive (Happy Path):** core functionality, each acceptance criterion, expected user flows
- **Negative (Error Handling):** invalid inputs, unauthorized access, missing fields, timeouts
- **Edge Cases:** minimum/maximum values, empty states, concurrent operations, special characters, encoding
- **Security:** SQL injection, XSS, command injection, auth boundaries, session handling, sensitive data exposure
- **Usability:** keyboard navigation, screen reader compatibility, error message clarity, loading states, responsive behavior

**Each test case includes:** ID · Title · Priority · Category · Preconditions · Numbered steps with concrete data · Expected result · Test data

**Coverage summary:** count per category, estimated execution time, automation candidates flagged

**Formats:** Markdown table · Jira bulk import (subtasks with labels) · CSV/XLSX · Checklist

**Best for:** Sprint kickoff, new feature testing, acceptance criteria validation, reducing time to full test coverage.

---

#### [`regression-plan`](skills/regression-plan/)

**What it does:** Builds a targeted regression suite based on what actually changed — instead of "test everything" or "test nothing."

**Input:** List of changed modules, merged PRs, resolved stories, dependency updates, DB schema changes, config changes. If connected to Jira/GitHub, pulls automatically.

**Output:**
- Change map: what changed and the direct + indirect blast radius for each change
- Impact matrix: changed area → affected features → risk level
- Tiered regression suite:
  - **Tier 1 — Smoke (~15 min):** app loads, login, core navigation, critical E2E
  - **Tier 2 — Critical Path (~1–2h):** revenue flows, directly impacted features, integrations
  - **Tier 3 — Expanded (~4–8h):** indirectly impacted areas, cross-feature interactions, edge cases
  - **Tier 4 — Full (~1–2 days):** complete coverage, all roles, all browsers, accessibility
- Time-based recommendation: what to run with < 1h, half day, full day, or multiple days available
- Results tracking template with pass rate, regressions found, and GO/NO-GO recommendation

**Best for:** Every sprint release, hotfixes, dependency upgrades, or any change where full regression isn't feasible.

---

#### [`exploratory-testing`](skills/exploratory-testing/)

**What it does:** Structures exploratory testing sessions using Session-Based Test Management (SBTM) — disciplined and reportable, not random.

**Input:** Feature or area to explore, time available, specific concerns (recent changes, past bug patterns, complex logic), what's already covered by scripted tests.

**Output:**
- Test charter: `Explore [target] with [resources] to discover [risks]`
- Session structure: time allocation for setup, testing, investigation, and reporting
- Guided tours (2–4 selected per session):
  - Feature Tour · Landmark Tour · Money Tour · Saboteur Tour
  - Supermodel Tour · Bad Neighborhood Tour · Obsessive-Compulsive Tour · Couch Potato Tour
- Session notes template: running log with timestamps, bugs found, questions raised, areas not covered
- Session debrief: coverage, results, effectiveness assessment, next session recommendation
- Bug filing: each bug found gets structured reproduction steps via `bug-report`

**Best for:** New features before scripted tests exist, regression investigation, areas with recurring bugs, time-boxed testing with a specific risk focus.

---

#### [`bug-triage`](skills/bug-triage/)

**What it does:** Turns an unsorted pile of bugs into a prioritized, deduplicated, actionable list — the first-pass triage a QA lead does manually, automated.

**Input:** Pasted bug list, Jira JQL export, backlog dump, or mix of formal reports and informal notes.

**Output:**
- Normalized record for each bug (even informally described ones)
- Severity classification with explicit criteria per level
- Component/area grouping inferred from context
- Duplicate detection with confidence level — candidates presented for confirmation, never auto-merged
- Priority order: P1 (fix now) → P2 (this sprint) → P3 (backlog) → P4 (nice to fix)
- Priority reasoning: severity + affected users + business area + age + whether it blocks other work
- Triage report: totals, priority breakdown, component breakdown, duplicate candidates
- Bulk output: formatted for Jira import or triage meeting agenda

**Best for:** Sprint grooming, release preparation, processing a backlog of open defects, onboarding to a new project with existing bug debt.

---

#### [`localization-testing`](skills/localization-testing/)

**What it does:** Validates that a product works correctly across languages, regions, and cultural conventions — not just that text is translated.

**Input:** Locales in scope, feature or full app, type of testing (i18n readiness or l10n correctness), any special requirements (RTL languages, CJK, legal compliance per region).

**Output:**
- **i18n structural checks:** hardcoded strings, concatenation that breaks grammar, pluralization rules, encoding (UTF-8, special chars, CJK, emoji), layout flexibility for text expansion/contraction
- **RTL support:** layout mirroring, text alignment, mixed-direction handling, directional icons
- **l10n content checks:** untranslated strings, placeholder text, context-appropriate translation, consistent terminology, tone and register per locale
- **Format validation table:** date, number, currency, time format, first day of week — per locale (pt-BR, en-US, en-GB, de-DE, ja-JP and others)
- **Locale-specific data validation:** address formats, phone formats, document/ID validation per country
- **Pseudo-localization guidance:** how to wrap strings to catch hardcoded text before real translations exist
- Localization test report: structural findings · content findings · format validation · recommendation per locale

**Best for:** Multi-region product releases, features with date/currency/number display, products adding a new language, or any audit of translation consistency.

---

#### [`weekly-status-report`](skills/weekly-status-report/)

**What it does:** Compiles scattered QA activity into a polished, audience-appropriate status update — without reconstructing the week from memory.

**Input:** Session summaries, Jira data (if connected), or direct description of what happened during the period.

**Output (calibrated to audience):**
- **QA team / internal:** full detail — every bug, every session, technical specifics, process notes
- **Engineering leadership:** escape rate, cycle time impact, risk areas, automation progress, blockers needing engineering resources
- **Product / business stakeholders:** release readiness, customer-impacting issues found/prevented, timeline impact, plain-language risk summary
- Standard structure: Summary → Key Metrics → Highlights → In Progress → Blockers/Risks → Next Steps → Quality Trends (when historical data exists)

**Formats:** Chat-ready text for Slack or email · Formatted document · Slide-ready bullets for standup or review deck

**Best for:** Every Friday. Any handoff to leadership, product, or a new team member. Sprint retrospectives. Stakeholder communication during a release cycle.

---

### 🔵 Pleno — Lite skills

*These skills cover the essential workflow for each area. The full versions are available in the Pro package.*

---

#### [`api-testing-lite`](skills/api-testing-lite/)

**What it does:** Generates structured test scenarios for REST API endpoints covering essential QA coverage — happy path, error handling, basic security, and edge cases.

**Input:** Endpoint description, OpenAPI/Swagger spec excerpt, cURL command, or verbal description.

**Output:**
- Happy path: successful requests with required fields, optional fields, and response body validation
- Client errors (4xx): missing fields, invalid types, unauthorized, not found
- Security basics: unauthenticated requests, SQL injection, XSS, oversized payload
- Edge cases: empty strings, boundary values, special characters
- Each scenario with exact method, URL, headers, payload, and expected response

**What the Pro version adds:** Contract testing · Consumer-driven contracts (Pact) · Breaking change detection · Code generation for JS/TS (Supertest/Jest), Python (Requests/Pytest), and Postman collections

---

#### [`test-automation-lite`](skills/test-automation-lite/)

**What it does:** Generates basic automated test scripts for Cypress or Playwright following Page Object Model — ready to run.

**Input:** Manual test case, user story, feature description, or flow in plain language.

**Output:**
- Page Object file: selectors and action methods per page/component
- Test file: `describe` + `it` blocks with arrange/act/assert, fixture data loaded from JSON
- Fixture file: valid, invalid, and edge case test data externalized from test logic
- Selector strategy: `data-testid` first, `aria-label` second, CSS third
- Code quality: explicit waits only, independent tests, one assertion per test

**What the Pro version adds:** Selenium (Python/Java/JS) · Robot Framework · Appium · Resilience patterns with anti-pattern examples · CI/CD config for GitHub Actions and GitLab

---

#### [`log-analysis-lite`](skills/log-analysis-lite/)

**What it does:** Reads a log excerpt or stack trace and identifies what's wrong, where it started, and what to check next.

**Input:** Pasted log output or stack trace, plus context (what system, what symptom, any recent changes).

**Output:**
- Error identified: type, message, first occurrence, frequency
- Root exception isolated from wrapped/chained exceptions
- Common pattern recognition: NullPointerException, Timeout, Connection refused, OOM, 429
- Most likely cause with confidence level: High / Medium / Low
- Correlating signal: deploy time, traffic pattern, dependency change
- Recommended next steps: specific things to check, immediate mitigation, data still needed
- What to monitor going forward

**What the Pro version adds:** Structured anomaly classification (NEW / RECURRING / ESCALATING / CASCADING / NOISE) · Multi-service timeline reconstruction · Observability and structured logging improvement recommendations

---

#### [`test-data-generator-lite`](skills/test-data-generator-lite/)

**What it does:** Generates structured test values covering valid, invalid, and boundary scenarios for any field or entity — in JSON or plain text.

**Input:** Field name, type, constraints (min/max length, format, required/optional, enum values).

**Output per field:**
- Valid: minimum, typical, and maximum values
- Invalid: empty/null, wrong type, too short, too long, invalid format
- Boundary: exactly at min, exactly at max, one below, one above
- Edge cases: special characters, unicode/accents, leading/trailing whitespace, SQL injection pattern, XSS pattern

**What the Pro version adds:** SQL seed scripts with cleanup · JS factory functions and Python dataclass factories · Brazilian document validation with correct check digits (CPF, CNPJ, CEP, phone +55) · Performance/load test datasets with realistic distribution · Relational data generation with referential integrity

---

## Example output

> **skill:** `test-case-generation` · **input:** login feature with email and password

```
TC-001 | Successful login with valid credentials
Precondition: Registered user with confirmed email
Steps:
  1. Navigate to /login
  2. Enter valid email and password → Click "Sign in"
Expected: Redirect to dashboard · session token created · last login updated

TC-002 | Login with unregistered email
Expected: Generic error "Invalid credentials" — no field-level disclosure (security)

TC-003 | Password boundary — 1 character input
Expected: Client-side validation error before form submission

TC-004 | SQL injection in email field → input: admin'--
Expected: Input sanitized · no database error exposed to UI
```

*Real output. No editing.*

---

## Install

### Option A — Full plugin (recommended)
1. Clone or download this repository
2. Zip keeping `.claude-plugin/` and `skills/` at the root
3. Claude.ai → **Customize → Plugins → "+" → upload .zip**

### Option B — Individual skills
1. Open any skill folder → copy `SKILL.md` contents
2. Claude.ai → **Customize → Skills → New skill** → paste

> Skills work independently. Start with one, add more as needed.

---

## Repository structure

```
qa-support-toolkit/
├── .claude-plugin/               # Plugin manifest
├── skills/
│   ├── bug-report/               # Full skill
│   │   └── SKILL.md
│   ├── api-testing-lite/         # Lite skill — Pro version available
│   │   └── SKILL.md
│   └── ...                       # + 11 more skills
├── LICENSE
└── README.md
```

---

## Packages

| | qa-support-toolkit | Pro package |
|---|---|---|
| **Access** | Public · MIT | Private · on request |
| **Level** | Junior + Pleno | Senior + Leadership |
| **Skills** | 13 (9 full + 4 Lite) | Full versions of all Lite skills + advanced set |
| **Focus** | Daily execution | Strategy · Governance · AI Evaluation · Regulated Domains |
| **Customization** | Standard | Built around your team's stack, Jira, and domain |

> **This repository is the public layer of a larger ecosystem.**
>
> The 4 Lite skills here are functional entry points — you can use them today. The Pro package delivers the full versions with advanced coverage, domain-specific depth, and Brazilian context (CPF/CNPJ/CEP validation, BRL formatting, pt-BR locale specifics).
>
> I also maintain additional private repositories covering advanced QA topics — built and expanded according to each client's specific needs and domain.
>
> 📩 **egea.ge@gmail.com**

---

## 🇧🇷 Em português

Este repositório reúne **13 skills de QA configuradas para o Claude AI** — 9 completas e 4 no formato Lite, cobrindo as tarefas mais comuns do dia a dia de times de qualidade.

As skills Lite entregam o fluxo essencial de cada área. As versões completas — com cobertura avançada, geração de código para múltiplos frameworks e contexto para o mercado brasileiro (CPF, CNPJ, CEP, formato BRL, localidade pt-BR) — estão disponíveis no **pacote Pro**.

**Skills completas:** `bug-report` · `test-evidence` · `session-summary-generator` · `test-case-generation` · `regression-plan` · `exploratory-testing` · `bug-triage` · `localization-testing` · `weekly-status-report`

**Skills Lite:** `api-testing-lite` · `test-automation-lite` · `log-analysis-lite` · `test-data-generator-lite`

> Este repositório é a camada pública de um ecossistema maior. Mantenho repositórios privados com skills avançadas — construídas sob demanda conforme a necessidade de cada cliente e domínio.
> Precisa de algo além do que está aqui? **egea.ge@gmail.com**

---

## Author

<div align="center">

**Geovana Egea**

*Quality Engineering Lead | AI Evaluation & QA Automation | WCAG · Fintech · Product*

4+ years in regulated software projects · AI agent evaluation & testing · WCAG 2.1 AA specialist
Product Owner across fintech, legal and contract management platforms

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Geovana%20Egea-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/geovana-egea/)
[![Email](https://img.shields.io/badge/Email-egea.ge%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:egea.ge@gmail.com)

</div>

---

<div align="center">

MIT License · Free to use, fork and adapt with attribution

*If this toolkit saved you time, consider leaving a ⭐ — it helps others find it.*

</div>
