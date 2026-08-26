<div align="center">

# 🧪 qa-toolkit-lite

### Claude AI Skills for QA Engineering — Lite Edition
**4 skills** · Entry-point coverage · Day-to-day execution

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/skills-4%20ready-4f46e5)]()
[![Edition](https://img.shields.io/badge/edition-Lite-22c55e)]()
[![Claude AI](https://img.shields.io/badge/Built%20for-Claude%20AI-orange)](https://claude.ai)

*Part of the [qa-support-toolkit](https://github.com/GeEgea/qa-support-toolkit) ecosystem.*

</div>

---

## What is this

A Claude AI plugin with **4 entry-point QA skills** covering API testing, test automation scripting, log analysis, and test data generation.

Each skill is a pre-configured instruction set. **Install once. Use on every project.**

> **This is the Lite edition.**
> A more complete version of this toolkit exists — with deeper coverage, advanced techniques, and domain-specific skills not listed here.
> Interested? → **egea.ge@gmail.com**

---

## Skills (4)

---

### [`api-testing-lite`](skills/api-testing-lite/)

**What it does:** Generates structured test scenarios for REST API endpoints — covering the essential coverage any QA needs before shipping.

**Input:** Endpoint description, OpenAPI/Swagger spec excerpt, cURL command, or verbal description.

**Output:**
- Happy path: successful requests with required fields, optional fields included, response body validated
- Client errors (4xx): missing required fields, invalid data types, unauthorized access, not found
- Security basics: unauthenticated request, SQL injection in string parameters, XSS payload, oversized payload
- Edge cases: empty strings, boundary values, special characters and unicode

Each scenario includes exact method, URL, headers, payload, and expected response — ready to execute.

**Best for:** Before shipping any API endpoint. Reducing the time to write the first round of REST test scenarios from scratch.

---

### [`test-automation-lite`](skills/test-automation-lite/)

**What it does:** Generates basic automated test scripts for Cypress or Playwright following Page Object Model structure — ready to run.

**Input:** Manual test case, user story, feature description, or flow in plain language. Framework preference (Cypress or Playwright).

**Output:**
- Page Object file: selectors using `data-testid` / `aria-label` / CSS strategy — with action methods per component
- Test file: `describe` + `it` blocks following arrange / act / assert — one assertion per test
- Fixture file: valid, invalid, and edge case test data externalized from test logic in JSON
- Selector guidance: flags missing `data-testid` attributes for the dev to add

Code quality standards applied: explicit waits only, independent tests, readable test names as sentences.

**Best for:** Converting manual test cases into automation. Getting a working Page Object scaffold quickly without writing boilerplate.

---

### [`log-analysis-lite`](skills/log-analysis-lite/)

**What it does:** Reads a log excerpt or stack trace and identifies what's wrong, where it started, and what to investigate next.

**Input:** Pasted log output or stack trace. Context helps: what system, what symptom triggered the review, any recent deploys or changes.

**Output:**
- Error identified: type, message, first occurrence, frequency
- Root exception isolated from wrapped or chained exceptions
- Common pattern recognition: NullPointerException, Timeout, Connection refused, Out of Memory, 429 Too Many Requests
- Most likely cause with explicit confidence level: High / Medium / Low
- Correlating signal noted as a lead — not presented as confirmed cause
- Recommended next steps: specific things to check to confirm or rule out the hypothesis, immediate mitigation if applicable
- What to monitor going forward

**Best for:** Production incidents with no clear error message. Cutting through 3,000-line logs to find what actually matters.

---

### [`test-data-generator-lite`](skills/test-data-generator-lite/)

**What it does:** Generates structured test values covering valid, invalid, and boundary scenarios for any field or entity — in JSON or plain text.

**Input:** Field name, type, and constraints — min/max length or value, format rules, required or optional, enum values if applicable.

**Output per field:**
- Valid: minimum viable value · typical realistic value · maximum allowed value
- Invalid: empty / null · wrong type · too short · too long · invalid format
- Boundary: exactly at minimum · exactly at maximum · one below · one above
- Edge cases: special characters `!@#$%^&*()` · unicode and accents `José Müller` · leading/trailing whitespace · SQL injection pattern · XSS pattern · 500+ character string

All values are concrete — actual strings and numbers, not descriptions of what to use.

**Best for:** Covering field validation before it goes to production. Replacing "I'll test with a few values" with systematic coverage.

---

## Example output

> **skill:** `test-data-generator-lite` · **input:** email field, required, max 255 characters

```
FIELD: email | TYPE: string | CONSTRAINTS: required · max 255 chars · RFC 5322 format

VALID
  ✓ Minimum:   a@b.co
  ✓ Typical:   user@example.com
  ✓ Maximum:   [238-char local part]@example.com

INVALID
  ✗ Empty:          (empty string)
  ✗ Null:           null
  ✗ No @:           userexample.com
  ✗ No domain:      user@
  ✗ Too long:       [256-char string]

BOUNDARY
  ⚠ At max (255):   [255-char valid email]
  ⚠ Above max (256): [256-char string]

EDGE CASES
  ⚡ Special chars:  user+tag@example.com (valid) · user@exam ple.com (invalid)
  ⚡ Unicode:        usuário@exemplo.com.br
  ⚡ Whitespace:     " user@example.com " (leading/trailing)
  ⚡ Injection:      '; DROP TABLE users; --
  ⚡ XSS:           <script>alert('x')</script>
```

---

## Install

### Option A — Plugin (recommended)
1. Download this repository as `.zip`
2. Keep `.claude-plugin/` and `skills/` at the root of the zip
3. Claude.ai → **Customize → Plugins → "+" → upload .zip**

### Option B — Individual skills
1. Open any skill folder → copy `SKILL.md` contents
2. Claude.ai → **Customize → Skills → New skill** → paste

> Skills work independently. Start with one, add more as needed.

---

## Repository structure

```
qa-toolkit-lite/
├── .claude-plugin/               # Plugin manifest
├── skills/
│   ├── api-testing-lite/
│   │   └── SKILL.md              # Install this
│   ├── test-automation-lite/
│   │   └── SKILL.md
│   ├── log-analysis-lite/
│   │   └── SKILL.md
│   └── test-data-generator-lite/
│       └── SKILL.md
├── LICENSE
└── README.md
```

---

## Want more?

> This is the Lite edition — covering essential entry-point workflows for each area.
>
> A more complete version of this toolkit exists, with deeper coverage and skills not available here.
>
> 📩 **egea.ge@gmail.com**
>
> **https://www.linkedin.com/in/geovana-egea/**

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

*If this toolkit saved you time, consider leaving a ⭐*

</div>
