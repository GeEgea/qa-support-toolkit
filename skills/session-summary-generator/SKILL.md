---
name: session-summary-generator
description: Automatically draft a structured session summary at the end of a QA conversation — skills used, bugs raised, screens/flows mapped, creative insights, next steps, and status — formatted ready to paste into the QA Command Center or any tracking tool. Use this skill at the natural end of any conversation where QA work was done (test cases created, bugs discussed, requirements reviewed, automation written, etc.), or when the user asks to "summarize this session", "wrap up", "generate the session log", "what did we do today", or "prep this for the command center".
---

# Session Summary Generator

Close the loop on manual logging. Instead of the user reconstructing what happened from memory, generate the structured summary directly from the conversation.

## Process

### 1. Recognize when to offer this

Proactively offer a session summary when:
- The conversation is winding down after substantive QA work (multiple skills used, or one skill used in depth)
- The user explicitly asks for a wrap-up, summary, or session log
- The user mentions the QA Command Center, "registrar sessão", or logging activity

Don't offer it for single quick questions or when no meaningful QA work happened.

### 2. Reconstruct the session from the conversation

Scan back through the conversation and extract:

**Skills used**
```
Identify every distinct QA skill invoked (test-case-generation, bug-report,
qa-strategy, root-cause-analysis, etc.) — match against the actual skill
names from the QA plugin family, not just generic descriptions of what happened.
```

**Bugs raised**
```
Any defect, issue, or unexpected behavior discussed or documented during
the conversation — whether formally written as a bug report or just
mentioned in passing ("ah, isso não funciona quando..."). Extract:
  - Title (concise, action-oriented)
  - Severity (infer from context if not stated: critical/high/medium/low)
```

**Screens / flows mapped**
```
Any UI screens, user flows, features, or components that were discussed,
tested, or documented by name. Deduplicate and normalize naming
(e.g., "tela de login" and "login screen" → one entry).
```

**Creative insights / ideas**
```
Any exploratory idea, unconventional test scenario, process improvement
suggestion, or "what if" that emerged during the conversation — even if
it wasn't the main topic. These are often throwaway lines the user
wouldn't think to log manually but that have real value.
```

**Next steps**
```
Any action item, follow-up, or "still need to do X" that was stated or
implied. Include both testing-related next steps (execute these cases,
run regression on Y) and process next steps (share with the team, get
sign-off from Z).
```

**Status**
```
Infer overall session status:
  "Em andamento" — work is ongoing, more to do
  "Bloqueado" — something is blocking progress (note what)
  "Concluído" — the task discussed reached a natural conclusion
```

**Project / context**
```
Identify which project this relates to, if mentioned or inferable from
context (client name, product area, ticket references).
```

### 3. Present the summary for confirmation

Never assume the extraction is perfect — present it back to the user as a draft, clearly labeled, and easy to correct:

```
📋 RESUMO DA SESSÃO (revise antes de registrar)

Projeto: [inferred project]
Status: [inferred status]

Skills usadas:
  · [skill-name-1]
  · [skill-name-2]

Bugs levantados:
  · [bug title] — [severity]

Telas/fluxos mapeados: [comma-separated list]

Ideias e insights:
  · [insight 1]
  · [insight 2]

Próximas etapas:
  · [next step 1]
  · [next step 2]

Notas: [any other relevant context]

─────────────────────────────
Confere? Posso ajustar qualquer campo antes de você colar na Central.
```

### 4. Format for direct use

Offer the output in whichever format helps the user act fastest:

- **Ready to paste** — plain text blocks matching each field in the QA Command Center form, so the user can copy each section directly
- **Compact version** — a 2-3 sentence summary for a quick Slack update or standup note
- **Jira comment format** — if the session relates to a specific ticket, format as a structured comment

### 5. Handle multi-session or long conversations

If the conversation covered clearly distinct pieces of work (e.g., morning was test case generation for Feature A, afternoon was bug triage for Feature B), offer to split into separate session summaries rather than merging into one, since they likely belong to different entries.

## Guidelines

- Never fabricate content — only summarize what was actually discussed or produced in the conversation
- If a field has nothing to report (no bugs discussed, no screens mapped), state that plainly rather than forcing an entry
- Bias toward extracting more candidate items and letting the user trim, rather than under-extracting and missing something they'd want logged
- Keep the summary factual and neutral in tone — this is a record, not a narrative
- If the conversation was purely exploratory/brainstorming with no concrete QA output, say so rather than manufacturing a formal-sounding summary
- Always offer this as a proposal to confirm, never auto-log without the user seeing it first — the user should always have final say before anything is considered "recorded"
