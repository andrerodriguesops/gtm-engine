# Architecture — AI automation services GTM and delivery

## Knowledge and operating records

| Layer | Location | Stores |
|---|---|---|
| Business canon | `.claude/skills/`, `docs/`, `NEEDS.md` | Confirmed service, buyer, proof, pricing rules, process gates |
| Local lead pipeline | `leads/<slug>.md` | Sourced prospect evidence, qualification, outreach approvals, next action |
| Client project record | `clients/<slug>/` | Discovery, feasibility, proposal, delivery, acceptance, and handoff evidence |
| Tasks | `tasks/` | Private follow-up work with an owner, due date, and done-when |
| Integration templates | `ops/`, `outbound/`, `close/` | Optional examples; not connected or active by default |

Business facts belong in one canon file. Client statements and outcomes stay in that client's
private record; never promote them into general proof without permission and verification.

## End-to-end service flow

```text
public signal or inquiry
  -> sourced lead record
  -> workflow-fit review and human-approved outreach
  -> discovery: map process, value, systems, data, people, and constraints
  -> feasibility: verify account access, connector/API, privacy, risks, human checks, fallback
  -> scoped proposal: deliverables, exclusions, acceptance criteria, dependencies, terms
  -> user approval + client authorization/agreement
  -> controlled build in test environment
  -> recorded tests + client process-owner acceptance
  -> authorized production launch + observation
  -> handoff, support boundaries, and measured outcome record
```

The default path runs interactively in Codex with local files and user-provided information. The
`AI-AUTOMATION-OPERATING-GUIDE.md` gives the concrete prompts and transitions. Make.com and
Claude are reported tools for automation work; no specific connector, model, account, or API is
assumed available until checked.

## External integrations

CRM, calendar, email, Slack, enrichment, call recorder, webhooks, e-signature, and invoicing are
optional. The examples in `ops/receivers/`, `outbound/`, `close/`, and `agents/` are inactive until
the user selects the services, verifies permissions and plan requirements, configures secrets in
the provider's secret store, and approves a test and stop/rollback path. No routine is scheduled
by this repository. Do not use a proposal as authorization for production access or writes.

## Decision ownership

| Action | Owner |
|---|---|
| Gather and summarize evidence; draft questions, plans, and documents | Codex, interactively |
| Approve qualification, outreach, booking, proposal, quote, and stage change | User |
| Grant system/data access and accept the solution | Authorized client owner |
| Enable production changes, external messages, or automated actions | User and authorized client owner, after scope and tests |
| Set prices, commercial policy, service capability, or proof claims | User, in the canonical source file |

## Private-data boundary

Completed records under `leads/`, `clients/`, and `tasks/` are ignored by Git. Keep only generic
instructions and blank templates in a public fork. Secrets and live customer data do not belong
in repository files, prompts, screenshots, or commit history.
