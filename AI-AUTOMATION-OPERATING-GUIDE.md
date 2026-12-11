# AI automation services — operating guide

This is how I run my AI automation business system in Codex before connecting external apps. I
use private local lead and project records, and I keep control of qualification, messages,
credentials, production access, and client acceptance.

## One-time setup

1. Open the repository root in Codex so it can read `AGENTS.md`.
2. Continue `SETUP.md` to confirm service boundaries, initial workflow niche, buyer, proof,
   capacity, security practices, terms, and tools. The facts currently confirmed are AI
   automation services, Make.com and Claude experience as reported by the user, LinkedIn and
   cold outreach as desired channels, and project-specific pricing after discovery.
3. Keep this public repo for generic system material. Completed leads, client details, transcripts,
   proposals, and delivery records belong in ignored local `leads/`, `clients/`, and `tasks/`
   records or a separate private repository.
4. Do not configure the inherited CRM, email, booking, Slack, enrichment, DocuSign, invoice, or
   webhook examples until the user chooses those systems and reviews access, costs, permissions,
   and behavior.

## Run one prospect from signal to decision

### 1. Capture and review

Create a private lead record by copying `leads/_TEMPLATE/lead.md`. In Codex, ask:

> Review this lead for my AI automation service. Use only the evidence in the lead record and any sources I provide. Identify the workflow hypothesis, evidence, role relevance, unknowns, and one next question. Do not contact them or assume fit.

Record source URL/date, public evidence, workflow hypothesis, and uncertainty. Keep the status `Research needed` if the process is only a guess.

### 2. Qualify before booking

Ask Codex:

> Apply my AI automation qualification gate to this lead. Separate known, partial, unknown, and contradicted evidence for workflow recurrence/owner, current steps and volume, impact/outcome, systems and authorized access, exceptions and human oversight, decision process/timing, and willingness to scope an investment. Recommend suitable for discovery, pending, or not a fit, with evidence.

Share a booking link only after a person approves a suitable lead. Missing data means ask a focused question and keep it pending. Do not book based only on job title, company size, a score, or a form submission.

### 3. Approve and send outreach yourself

Ask Codex to draft one tailored message based on the recorded evidence. Review the person, source, opt-out/suppression status, channel rules, recipient location, exact message, and follow-up plan. The user sends LinkedIn messages manually. For cold email, use a chosen provider and approved compliance process; the repo does not send it. Record the exact text and date.

Stop on any decline, opt-out, or do-not-contact request. Record the suppression so the person is not contacted again.

### 4. Prepare and run workflow discovery

Before the call, ask:

> Prepare an AI automation workflow-discovery brief for this lead. List confirmed facts, source/date, the meeting outcome, and prioritized questions. Do not invent company or technical facts.

On the call, capture the real process: trigger, steps, systems, volume, handoffs, exceptions, rework, human judgment, data sensitivity, access authority, baseline, desired outcome, owner, decision path, timing, and investment discussion if appropriate. Use `.claude/skills/sales-playbook/SKILL.md` and `sales-call-scorer/RUBRIC.md`.

After the call, save notes in a private record and ask:

> Process these AI automation discovery notes. Score the conversation against the current rubric, separate evidence from unknowns, identify feasibility risks, draft a factual follow-up, and propose next actions with owners and dates. Do not send messages, change stages, or claim capabilities.

### 5. Create the project record and assess feasibility

When scoping begins, copy `clients/_TEMPLATE/automation-project.md` into `clients/<slug>/`. Ask Codex:

> Update this AI automation project record from the supplied discovery notes. Do not fill unknowns by assumption. Map the workflow and list systems, authorization, data, sensitive information, model use, human approvals, failure cases, manual fallback, rollback, and open decisions. Identify anything that blocks a truthful feasibility decision.

Check actual Make.com modules, Claude/API access, account plans, data permissions, client authorization, security requirements, and delivery capacity. If a critical dependency is unknown, label feasibility pending. Do not access production or client data based on a proposal alone.

### 6. Prepare a proposal

Use `clients/_TEMPLATE/proposal.md`, `product-context`, and `commercial.md`. Ask:

> Draft a scoped AI automation proposal from this project record. Include only verified capabilities, deliverables, exclusions, dependencies, success measures, testing, human review, failure handling, schedule assumptions, handoff, support, and the approved project quote. Leave unresolved fields visibly open. Do not send it.

The user confirms capacity, price, payment terms, and every technical/security statement. Contractual terms need the appropriate legal review. Only after the user approves and the client signs/authorizes work does the project enter build.

### 7. Build, test, launch, and hand off

Follow `.claude/skills/service-delivery/SKILL.md` and complete the private `automation-project.md`. Use test environments and minimized test data. Record normal, invalid, duplicate, ambiguous/model, approval, permission, timeout/rate-limit, retry, alert, fallback, and rollback tests. Critical failures or untested cases block production launch.

The user and authorized client process owner approve any production change. Observe initial runs, reconcile results, document operator steps and limitations, and confirm support only as included in the signed scope.

### 8. Close and learn

Record acceptance, handoff, open support items, and final outcome. Capture measured outcomes only with a named source, method, owner, and date; get permission before using client information or results as public proof. Update the generic service canon only when the user confirms a durable business fact, never by copying client confidential data into it.

## What works now and what requires configuration

The manual research, qualification, discovery, scoring, scoping, proposal drafting, delivery planning, and handoff flow works from local records in Codex without app connections. Automated CRM writes, email/campaign sending, calendar booking, enrichment, call recording, Make scenarios, webhooks, e-signature, and invoicing are not active. Configure them only after the user chooses the platform and approves its specific permissions and workflow.
