---
name: exploratory-testing
description: Design structured exploratory testing sessions using Session-Based Test Management (SBTM) — test charters with mission, focus area, timebox, and guiding questions. Use when the user asks for "exploratory testing", "test charter", "session-based testing", "what should I explore", "unscripted testing plan", "creative testing ideas", or wants to find bugs that scripted test cases wouldn't catch.
---

# Exploratory Testing (Session-Based)

Structured freedom — testing that's creative and unscripted, but still disciplined, timeboxed, and reportable. Session-Based Test Management (SBTM) is the industry standard for making exploratory testing rigorous instead of random.

## Process

### 1. Understand the target

- What feature/area needs exploration?
- Is this pre-release exploration, post-release investigation, or general risk-based coverage?
- What's already covered by scripted tests? (exploratory should focus where scripts don't reach)
- How much time is available? (sessions are typically 60-120 minutes)
- Any specific concerns driving this session? (recent changes, past bugs, complex logic)

### 2. Write the charter

Every session starts with a charter — a short, focused mission statement:

```
CHARTER FORMAT:
Explore [target] with [resources] to discover [information/risks]

Examples:
- "Explore the checkout flow with different payment methods and network
  conditions to discover error handling gaps"
- "Explore the user profile editor with unusual input combinations to
  discover validation and data integrity issues"
- "Explore the new notification system with rapid concurrent actions to
  discover race conditions"
```

A good charter is specific enough to guide focus but open enough to allow discovery. Avoid charters that are actually just scripted test cases in disguise.

### 3. Define session structure

```
SESSION PLAN

Charter: [mission statement]
Duration: [60 / 90 / 120 minutes]
Tester: [name]
Area: [feature/module]
Build/Environment: [version, URL]

Time allocation:
  Setup:        5-10 min  (environment prep, understanding current state)
  Testing:      40-70% of session  (active exploration)
  Bug investigation: 20-40% of session  (when something looks wrong, dig in)
  Reporting:    10-15 min  (session notes, bugs filed)
```

### 4. Generate guiding questions (tours)

Provide "tourist" perspectives to structure the exploration — different lenses that reveal different bug categories:

**The Feature Tour** — exercise every function, every button, every path
```
- What does every interactive element do?
- What happens with each valid input variant?
- What's the happy path, and what are the alternate valid paths?
```

**The Landmark Tour** — focus on the most important/risky areas
```
- What are the 3 most business-critical actions in this area?
- What would be catastrophic if broken? Start there.
```

**The Money Tour** — focus on what generates revenue or has legal/compliance weight
```
- Where does money, personal data, or compliance-sensitive info flow?
- What happens if a transaction is interrupted mid-flow?
```

**The Saboteur Tour** — actively try to break things
```
- What if I go backward in the flow? (browser back button, revisit old state)
- What if I do things out of order?
- What if I submit the same action twice rapidly (double-click, double-submit)?
- What if I have multiple tabs/sessions open simultaneously?
```

**The Supermodel Tour** — test only what's visible, ignore the "ugly" internals
```
- Does everything LOOK right? Alignment, spacing, loading states, transitions?
- What happens on different screen sizes and zoom levels?
```

**The Bad Neighborhood Tour** — go where bugs tend to cluster
```
- Where have bugs been found before in this area or similar features?
- What's the most recently changed/refactored code here?
```

**The Obsessive-Compulsive Tour** — repeat the same action many times
```
- What happens if I do this action 10 times in a row?
- Does anything degrade, duplicate, or leak with repetition?
```

**The Couch Potato Tour** — do the absolute minimum
```
- What if the user does nothing? Times out? Abandons mid-flow?
- What's the laziest possible interaction with this feature?
```

Select 2-4 tours most relevant to the charter and target area, don't try to use all of them in one session.

### 5. Session notes template

Provide a lightweight template for capturing findings during the session:

```
SESSION NOTES

Charter: [mission]
Start time: [time]

Notes: [running log of what was tried, what was observed]
  [timestamp] Tried X → observed Y
  [timestamp] Tried X with variation Z → observed W (interesting!)

Bugs found:
  1. [Brief description] — Severity: [X] — [ticket link if filed]
  2. ...

Questions raised: [things that need clarification from PM/dev — not bugs,
                    but ambiguous behavior worth asking about]

Areas not covered: [what you didn't get to, for future sessions]

Risk areas identified: [places that felt fragile even if no bug was found —
                         worth flagging for future test coverage]
```

### 6. Session debrief

After the session, summarize:

```
SESSION DEBRIEF

Charter: [mission]
Duration: [actual time spent]
Coverage: [what was actually explored vs. planned]

Results:
  Bugs found: X (Critical: _, High: _, Medium: _, Low: _)
  Risk areas flagged: X
  Open questions: X

Effectiveness: [was the charter well-scoped? too broad? too narrow?]
Next session recommendation: [what to explore next based on this session]
```

### 7. Bug filing from exploration

For each bug found during the session, use the structured bug report format (title, severity, repro steps, expected vs actual) — exploratory testing finds the bug, but it still needs to be reported with the same rigor as a scripted test failure.

## Guidelines

- Exploratory testing is not "unstructured" — it's structured around charters and tours, not scripts
- Timebox strictly — a session that runs long loses focus and produces weaker notes
- Take notes DURING the session, not after — memory of exact repro steps fades fast
- One charter per session — resist scope creep mid-session (note new ideas for a future charter instead)
- Exploratory testing complements scripted tests, it doesn't replace them — use it where scripts are weak: usability, unusual combinations, real-world chaos
- The best exploratory testers alternate between "doing" and "reflecting" — pause periodically to ask "what have I NOT tried yet?"
- Charter quality matters more than tour selection — a vague charter produces vague results regardless of which tours you use
- After several sessions on the same area, look for patterns — recurring bug types often reveal a root cause worth investigating separately
