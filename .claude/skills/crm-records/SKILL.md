---
name: crm-records
description: >
  The AI automation lead pipeline and record rules. Use for lead qualification, stage decisions,
  follow-up, or translating local records to a CRM after the user chooses one.
---

# Lead and project records

## Default: private local pipeline

No CRM has been chosen or connected. Until one is confirmed, the working lead record is
`leads/<slug>.md`, copied from `leads/_TEMPLATE/lead.md`. Its stage values and evidence fields
are the source of truth. The working project record is `clients/<slug>/automation-project.md`,
copied from `clients/_TEMPLATE/automation-project.md`. Both directories are Git-ignored except
for blank templates and README files.

Codex may prepare a local record or propose a stage based on sourced evidence. The user decides
qualification, outreach, booking, proposal, stage changes, and any CRM writes. Do not create or
update records in an external account unless the user asks for that specific action and a
supported connection is available.

## One record per lead; one project record after scoping begins

- Start with one lead file per person/company. Do not create duplicate records when a reply,
  booking, or new source points to the same prospect.
- Create a client/project folder once discovery moves into feasibility or proposal work and
  private artifacts need a home. Link it from the lead file.
- Keep original messages, source links/dates, decisions, and outcomes factual. Annotate a
  correction rather than rewriting history.
- Store one follow-up task in `tasks/` per concrete action. Each has one owner, due date, and
  observable done-when.

## AI automation service pipeline

| Stage | Enters when |
|---|---|
| Target idea | A potential prospect comes from an identified source or referral |
| Research needed | Source, role, or recurring workflow signal is not yet clear |
| Service-fit reviewed | Dated evidence supports a plausible workflow hypothesis and relevant role |
| Outreach approved | User reviewed the recipient, source, fit rationale, exact message, and channel |
| Contacted | User sent an approved message and recorded date/channel |
| Replied | Prospect replied; response and next owner/date are recorded |
| Qualified for discovery | Workflow, owner, desired outcome, plausible authorized access, and interest are sufficiently clear |
| Discovery booked | User shared booking option and prospect accepted a time |
| Discovery complete | Workflow, value, systems/data, exceptions, approvals, and decision path are documented |
| Scope / proposal | Feasibility is assessed and user approved proposal preparation |
| Decision | Prospect is reviewing a scoped proposal |
| Won | User confirms signed agreement and authority to start |
| Lost / not a fit | Prospect declined, opted out, or evidence shows mismatch; reason recorded |
| Nurture | Follow-up date is agreed or justified by a relevant future trigger |

Stages are proposals until the user changes them. A missing prerequisite means pending, not
qualified. A title, company size, enrichment score, form fill, or booking alone is not service
fit. Opt-outs immediately stop outreach and remain recorded for suppression.

## Required lead fields

Company/person, source URL or referral and observed date, specific workflow evidence, workflow
hypothesis clearly marked as unconfirmed, relevant role rationale, service-fit evidence by
criterion, unknowns, opt-out/suppression status, last contact and exact message, current stage,
next owner/action/date, and decision rationale.

## Optional CRM mapping

After the user selects a CRM, record its pipeline/stage IDs, object/property names, ownership,
deduplication rule, and explicit write approval here. Verify them in that live account before
relying on them. Keep the local record until the CRM workflow has been deliberately adopted.
