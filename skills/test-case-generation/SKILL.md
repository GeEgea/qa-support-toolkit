---
name: test-case-generation
description: Generate structured test cases from requirements, user stories, or feature descriptions. Produces positive, negative, edge case, security, and usability scenarios ready for Jira import or manual execution. Use this skill whenever the user asks to "create test cases", "write tests for", "generate scenarios", "test this feature", "what should I test", mentions acceptance criteria, or describes a feature that needs QA coverage — even if they don't explicitly say "test cases".
---

# Test Case Generation

Generate comprehensive, structured test cases from any input — user stories, requirements, PRDs, screenshots, or verbal descriptions.

## Process

### 1. Understand the scope

Before generating, clarify:
- What is the feature or functionality?
- What are the acceptance criteria (if any)?
- What is the target platform (web, mobile, API)?
- Are there integrations or dependencies?
- What user roles/permissions are involved?

If the user provides a Jira issue key or URL and a tracker is connected, pull the issue details automatically. If they paste text or upload a file, extract requirements from it.

### 2. Generate test cases by category

Organize test cases into these categories, in this order:

**Positive (Happy Path)**
- Core functionality working as specified
- Each acceptance criterion validated
- Expected user flows completed successfully

**Negative (Error Handling)**
- Invalid inputs (empty, wrong type, boundary overflow)
- Unauthorized access attempts
- Missing required fields
- System unavailable / timeout scenarios

**Edge Cases (Boundary & Corner)**
- Minimum and maximum values
- Empty states and first-use scenarios
- Concurrent operations
- Large data volumes
- Special characters and encoding (UTF-8, emojis, RTL text)

**Security**
- Input injection (SQL, XSS, command injection)
- Authentication and authorization boundaries
- Session handling (expiration, concurrent sessions)
- Sensitive data exposure
- CSRF protection

**Usability**
- Keyboard navigation and tab order
- Screen reader compatibility
- Error message clarity
- Loading states and feedback
- Responsive behavior across breakpoints

### 3. Structure each test case

Every test case must include:

```
ID: [PREFIX]-[CATEGORY]-[NUMBER]
Title: [Action-oriented summary]
Priority: Critical | High | Medium | Low
Category: Positive | Negative | Edge | Security | Usability
Preconditions: [Setup required before execution]
Steps:
  1. [Specific action with concrete data]
  2. [Next action]
  3. [Continue...]
Expected Result: [Observable, verifiable outcome]
Test Data: [Specific values to use, if applicable]
```

### 4. Output format

Ask the user which format they prefer:

- **Markdown table** — for quick review in chat
- **Jira-ready** — structured for bulk import as subtasks (include Summary, Description, Priority, Labels)
- **Spreadsheet** — CSV/XLSX with columns for each field
- **Checklist** — simplified format for manual execution

### 5. Coverage matrix

After generating, provide a brief coverage summary:

```
Coverage Summary:
- Positive scenarios: X cases
- Negative scenarios: X cases
- Edge cases: X cases
- Security scenarios: X cases
- Usability scenarios: X cases
- Total: X cases
- Estimated execution time: ~X hours (manual)
```

## Guidelines

- Use concrete test data, never "enter valid data" — specify the actual value
- Each test case must be independently executable
- Steps must be specific enough for someone unfamiliar with the feature
- Group related tests logically for efficient execution
- Flag tests that are candidates for automation with a tag `[automatable]`
- If the feature involves multiple user roles, generate role-specific test cases
- Consider state transitions: what happens before, during, and after the action
- Always include at least one test for the "do nothing" path (user opens and closes without acting)

## When connected to Jira

- Pull story details, acceptance criteria, and linked issues automatically
- Create test cases as subtasks under the story
- Apply consistent labels: `qa`, `test-case`, and the category (e.g., `edge-case`)
- Link related test cases to each other
