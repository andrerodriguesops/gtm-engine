---
name: sales-intake
description: >
  Process AI automation inquiry or discovery notes: assess workflow fit, score a call, update the
  private local lead/project record, create follow-up tasks, and draft a factual response.
---

# Inquiry and call intake

Read `AGENTS.md`, `company-context`, `product-context`, `sales-playbook`, `sales-call-scorer`,
and `crm-records` first. The default mode is interactive and local. No CRM, transcript, email,
or calendar integration is configured. Do not run unattended or write to an external service.

## Inputs

A lead record in `leads/<slug>.md`, a transcript or user-completed
`INTAKE-FORM.md`, and optionally the project's private `automation-project.md`. A transcript may
be sensitive; keep it in the private local record or use the user's approved private storage.
If the relevant lead/project is unclear, ask which record before editing.

## Process

1. **Read the full supplied evidence.** Distinguish prospect statements, sourced facts, and
   hypotheses. Do not rely on an abstract summary when a transcript is available.
2. **Identify the call purpose.** Inquiry review, workflow discovery, solution review, proposal,
   pending, or not a fit. Score only what actually occurred using `sales-call-scorer/RUBRIC.md`.
3. **Update the private local record.** Add a dated call entry to the lead record or project
   record. Preserve prior notes. Record the current service-fit state, decision and rationale,
   and only the next step actually agreed. Do not move a stage automatically.
4. **Create local tasks for agreed actions or material evidence gaps.** Each task needs one
   owner, a due date (ask if not known), and a done-when. Do not invent deadlines.
5. **Draft a follow-up only when useful.** Use the prospect's words and verified capabilities;
   include the agreed next step. Keep claims and prices within `product-context` and
   `commercial.md`. The user reviews and sends it.
6. **For discovery calls, update the workflow map and open feasibility questions** in
   `clients/<slug>/automation-project.md` if that project record exists. If it does not, propose
   creating it once scoping begins.

## External systems

If a CRM or mail connection is added later, first show the exact proposed record changes or
message. Proceed only after the user expressly approves that specific external write or send.
This skill itself never sends messages, books meetings, enrolls prospects, changes CRM stages,
or enables production automations.

## Output

```text
[company] — [call purpose] — [grade] [score]/100
DECISION: [suitable / pending / not a fit] — [evidence]
WHAT WE LEARNED: [workflow, impact, systems, authorization, exceptions, people]
OPEN QUESTIONS / RISKS: [known unknowns and constraints]
NEXT: [owner, action, date or “date not agreed”]
LOCAL RECORD: [path updated or proposed]
TASKS: [created or none]
FOLLOW-UP: [draft or none; never sent]
```

Plain text; do not label an unknown as a negative or claim that a system integration is verified.
