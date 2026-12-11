---
name: sales-playbook
description: >
  The sales conversation from qualification to signature: what each call is for, the questions,
  objection handling with scripted answers, and pricing. Use for any sales call prep or debrief,
  "what do I say when they ask X", qualifying a lead, objections, or a pricing conversation.
  references/commercial.md is the ONLY home for prices; read it before quoting any figure.
---

# Sales playbook

## Read first

- `references/commercial.md` — what we sell and what it costs. Quote from it and nowhere else.
- `company-context` — who buys and why.
- `product-context` — what exists. Never claim beyond it.

## The service sales motion

<!-- One block per call in your motion. Keep the stage names the same as crm-records. -->

### Step 1 — Inquiry review (before offering a booking link)

- **Purpose:** decide whether the request plausibly concerns a recurring workflow that AI automation could improve.
- **Required evidence:** workflow and owner; current steps and frequency; desired outcome; systems/data and authorization path; exceptions and human checks. Budget and decision readiness can be explored without assuming a price.
- **Disposition:** qualified to discovery, pending follow-up, or not a fit with the reason recorded. A form submission, enrichment score, title, or company size alone is not qualification.
- **Win condition:** a suitable prospect has agreed to a discovery conversation about the described workflow.

### Call 1 — Workflow discovery

- **Purpose:** understand whether the workflow is valuable, feasible, and authorized to automate.
- **Win condition:** documented current process, measurable desired result, constraints, decision path, and an agreed next action.
- **Must learn:** steps, frequency/volume, time/error cost, systems/data, exceptions, human approvals, security/privacy constraints, owner, decision maker, timing, and willingness to discuss project investment.

### Step 2 — Solution review (only if discovery supports it)

- **Purpose:** explain a possible workflow design, assumptions, integrations, and human review. Use a demo only if a truthful, relevant example exists.
- **Win condition:** prospect confirms the problem/approach and agrees whether to scope a proposal.

### Step 3 — Scope and proposal

- **Purpose:** review deliverables, exclusions, dependencies, acceptance criteria, timeline, support, and a custom project quote.
- **Win condition:** the prospect understands the proposal and the decision path, owner, and timing are recorded.

### Step 4 — Decision and delivery handoff

- **Purpose:** record the buyer's decision and transfer an approved project into controlled
  delivery without losing the sales context.
- **Start condition:** the user confirms the agreement and project authorization. A verbal yes,
  unsigned proposal, or draft contract is not build authorization.
- **Handoff:** create/update the private project record, confirm client process and system owners,
  authorized accounts, data/security requirements, deliverables, acceptance criteria, schedule,
  support scope, and first milestone. Use `service-delivery` for feasibility through handoff.
- **Win condition:** responsibilities, access approval, acceptance method, and next action are
  recorded; no critical dependency is silently treated as solved.

## Objections

`references/objections.md` — each with the scripted answer.

## Pricing

No rate or package is approved yet. Never improvise a number. Build a project quote only after reviewing scope and the user's relevant experience; if those details are missing, say the quote will follow discovery and file the open decision in `NEEDS.md`. A custom deal is recorded in
`clients/<slug>/custom-offer.md` with a variance table; it never edits `commercial.md`.
