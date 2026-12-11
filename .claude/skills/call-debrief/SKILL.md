---
name: call-debrief
description: >
  Post-call AI automation project debrief. Use for "debrief this
  call", "what did we learn", or a transcript asking for a deal-level readout rather than a
  grade. Produces workflow evidence, value, feasibility, approval status, action items, real
  quotes, open risks, and one recommended move.
  Reuses sales-call-scorer for the execution score.
---

# AI automation call debrief

**Boundary.** `sales-call-scorer` grades the conversation. `sales-intake` updates private local
records. This skill explains what the call means for the workflow and project. It does not
re-score; it calls the scorer.

## Hard rules

- Read the entire transcript. Never debrief from a summary.
- Quotes are verbatim, with the speaker.
- Separate confirmed facts, unknowns, and actual blockers. Do not describe an unknown as failure.

## Output

```
DEBRIEF: [company] — [call type] — [date]
SUMMARY: three sentences.
WORKFLOW: trigger, current steps, tools, volume, exceptions, owner
VALUE: baseline, desired outcome, measurement (cite source)
FEASIBILITY: access, permissions, data, integration limits, human checks
WHAT LANDED: ...
ADVANCEMENT: [rating] because ...
DECISION PATH: [owner, approver, process, timing]
ACTIONS — US: [owner, item, date]  THEM: [owner, item, date]
HIGHLIGHTS: "quote" — speaker
IMPROVE: [honest, specific]
OPEN QUESTIONS: [unknowns]
BLOCKERS: [confirmed constraints only]
EXECUTION SCORE: [from sales-call-scorer]
RECOMMENDED MOVE: one move.
```
