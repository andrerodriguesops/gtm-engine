---
name: sales-call-scorer
description: >
  Scores a sales call 0–100 against the playbook ("did we run the play?") from a transcript.
  Use for "score this call", "grade my call", "how did that call go", or a transcript dropped
  for feedback. Scores execution (stage objectives, qualification depth, mechanics, next step),
  with evidence for every sub-score. Qualification is scored against recurring workflow fit,
  business value, authorized access, human oversight, decision readiness, and investment fit.
  Evaluates only; never writes to the CRM.
  sales-intake calls it and does the writing.
---

# Sales call scorer

**Never writes the CRM.** It returns a scorecard. Run it alone when someone only wants feedback.

## Inputs

- A transcript, or a filled `sales-intake/INTAKE-FORM.md`.
- The lead's current local stage, if a lead record is matched (`crm-records` maps stage → call type).

## Workflow

1. **Read the entire transcript.** Never score from a summary. Confirm it is the right call:
   attendees, date, company.
2. **Determine the call type.** From the deal stage, else from content. If the call matches an
   earlier stage than the deal is in, score against the call's actual stage and raise
   `DEAL OVER-ADVANCED`. If the call accurately identifies a pending case or poor fit, apply
   the pending/not-a-fit rule in `RUBRIC.md`.
3. **Apply `RUBRIC.md` and `PLAYBOOK.md`.** Four dimensions. Every sub-score cites a quote or
   records the explicit absence. Too little transcript to judge → "insufficient evidence", not a
   guess.
4. **Return the scorecard.**

## Output

```
CALL SCORE: [N]/100 - Grade [A-F]  ([call type], [date], [duration])
Deal: [name]   [DEAL OVER-ADVANCED: call was X, deal is in Y]

A. Call objective ........ [n]/35
   - [objective]: [MET/PARTIAL/MISSED] - "[quote or evidence]"
B. Service fit and feasibility [n]/30
   - [criterion] [0–5 or N/A] - "[quote or explicit absence]"
   Open evidence: [workflow / value / authorized access / oversight / decision / investment]
C. Conversation quality .. [n]/20
D. Mutual advancement .... [n]/15
   - Next step: "[quote or 'none secured']"

PLAYS: [RAN]/[PARTIAL]/[MISSED]/[N/A] per play in scope
STRENGTHS: top 3
GAPS: top 3 (each becomes a follow-up task)
DEEP BLOCKERS: [specific unknown or constraint; don't treat unknown as a negative]
RECOMMENDED MOVE: one move
COACHING: two or three sentences, direct
SENTIMENT: on-track / at-risk / critical
```

Plain text, no emojis: the scorecard is saved with the private local lead/project record.
