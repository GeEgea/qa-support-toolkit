---
name: weekly-status-report
description: Generate a QA status update for stakeholders by compiling recent activity — sessions logged, bugs found/resolved, tests executed, blockers, and next steps — into a report tailored to the audience. Use when the user asks for a "weekly status", "QA update", "status report", "stakeholder update", "what did QA do this week", "sprint QA summary", or needs to compile scattered activity into a shareable update for leadership, product, or the team.
---

# Weekly Status Report

Compile scattered QA activity — session logs, Jira data, conversation history — into a polished, audience-appropriate status update, instead of manually reconstructing the week from memory.

## Process

### 1. Gather the source data

Pull from whatever is available:
- Session summaries (from the QA Command Center or conversation history)
- Jira/tracker data (bugs created, resolved, tests executed) if connected
- Direct input from the user about what happened this period

If data is incomplete, ask the user to fill specific gaps rather than fabricating activity — be explicit about what's confirmed vs. what needs the user's input.

### 2. Determine the audience

The same underlying activity gets framed differently depending on who's reading:

```
For QA team / internal:
  Full detail — every bug, every session, technical specifics,
  process notes, tooling issues

For engineering leadership:
  Focus on: escape rate, cycle time impact, risk areas, automation
  progress, blockers that need engineering resources

For product / business stakeholders:
  Focus on: release readiness, customer-impacting issues found/prevented,
  timeline impact, plain-language risk summary — minimal jargon
```

Ask which audience if not specified, or default to a balanced version that works for a general stakeholder update.

### 3. Structure the report

```
QA STATUS UPDATE — [Week of / Sprint name]

SUMMARY
[2-3 sentence high-level takeaway — the single most important thing
 this audience needs to know]

KEY METRICS
  Bugs found: [N] (Critical: _, High: _, Medium: _, Low: _)
  Bugs resolved: [N]
  Test sessions/cycles completed: [N]
  Test cases executed: [N] (Pass: _, Fail: _)
  [Escape rate / other metrics if data available]

HIGHLIGHTS
  · [Notable finding, prevented issue, or completed milestone]
  · [Notable finding, prevented issue, or completed milestone]

IN PROGRESS
  · [What's actively being worked on]

BLOCKERS / RISKS
  · [Anything blocking QA progress or posing release risk]
  · [What's needed to unblock, if known]

NEXT STEPS
  · [What's planned for next period]

[For engineering/leadership audience, optionally add:]
QUALITY TRENDS
  [Brief note on trend direction if enough historical data exists —
   improving, stable, or declining, with the driving factor]
```

### 4. Tone calibration

```
Internal/technical: direct, uses QA terminology freely, includes ticket
  numbers and specifics

Leadership: leads with business impact, avoids unexplained jargon,
  quantifies where possible ("caught 12 bugs before release, including
  2 that would have affected checkout")

Product/business: plain language, focuses on user impact and timeline,
  avoids technical root-cause detail unless directly relevant to a
  decision they need to make
```

### 5. Handle sparse data gracefully

If the period had limited activity or data is thin:
```
- State plainly what's known and what isn't, rather than padding the
  report with vague filler
- If most of the week was spent on one deep investigation (e.g., a
  single complex bug's root cause analysis), let the report reflect
  that concentration honestly rather than forcing a broad-looking summary
```

### 6. Output format

Deliver as:
- **Chat-ready text** — for pasting into Slack, email, or a meeting doc
- **Formatted document** — Word or markdown for a more formal report
- **Slide-ready bullets** — condensed points if this feeds into a standup or review deck

## Guidelines

- Never invent activity or metrics — every number in the report should trace back to actual data provided or confirmed by the user
- Lead with the takeaway, not the data — a stakeholder should understand the state of quality in the first sentence, not have to infer it from a metrics table
- Calibrate jargon to the audience deliberately — the same report language for engineering and for a business stakeholder is a sign the report wasn't actually tailored
- If there's a real risk or blocker, don't bury it in the middle — surface it clearly, this is often the most actionable part of the report for leadership
- Keep it scannable — status reports get skimmed, not read line by line; use short bullets over dense paragraphs
- When historical data allows a trend observation, include it — a single week's snapshot is less useful than "this is the third week bugs have trended down"
