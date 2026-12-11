# My AI automation sales and delivery system

I built this end-to-end system for my AI automation business by adapting the open-source `gtm-engine` foundation to the way I work. This is my operating system for sourcing and reviewing leads, qualifying workflow problems, running discovery, scoping and proposing projects, and managing delivery through testing, launch, and handoff. I own the decisions and client-facing actions; Codex helps me organize evidence and prepare drafts.

I use Make.com and Claude in my automation work. This repository does not claim a particular niche, buyer, integration, result, case study, delivery promise, or price until I confirm it in the business records.

This is a local operating playbook and set of reusable records, not a hosted CRM or an already-connected Make.com account. The manual sales and project-delivery workflow is ready to use in Codex; external integrations remain inactive until configured.

## How the system sells

1. **Review an inquiry or prospect.** Look for a real, recurring business workflow and a person who owns it. A title, company size, form fill, or enrichment score is not enough.
2. **Discover the workflow.** Map its trigger, steps, tools, handoffs, volume, exceptions, rework, and current human decisions.
3. **Check value and feasibility.** Establish the outcome the buyer wants, how it could be measured, who can authorize system/data access, privacy constraints, human approvals, and failure handling.
4. **Scope only what is verified.** Describe the proposed automation, dependencies, limits, acceptance criteria, handoff, support, and timeline. Treat Make.com and Claude as reported experience, not proof that any specific connector or project is ready.
5. **Quote after discovery.** Pricing is project-specific and based on scope and relevant experience. No numeric rate or package is approved yet.
6. **Keep a person in control.** The user reviews prospects, outreach, qualification decisions, proposals, CRM stage changes, and messages before they go live.

## What is personalized and what remains open

Canonical files contain the current business context:

- `.claude/skills/company-context/SKILL.md` — buyer, positioning, outreach, and proof.
- `.claude/skills/product-context/SKILL.md` — service capabilities and their confirmed state.
- `.claude/skills/sales-playbook/SKILL.md` — inquiry review, workflow discovery, solution review, and proposal stages.
- `.claude/skills/sales-call-scorer/RUBRIC.md` — evidence-based service-fit and call rubric.
- `.claude/skills/sales-playbook/references/commercial.md` — the only pricing authority.
- `.claude/skills/service-delivery/SKILL.md` — feasibility, build, testing, launch, and handoff gates.
- [AI-AUTOMATION-OPERATING-GUIDE.md](AI-AUTOMATION-OPERATING-GUIDE.md) — the end-to-end manual runbook.
- `leads/_TEMPLATE/lead.md` — private local lead pipeline when no CRM is connected.
- `clients/_TEMPLATE/automation-project.md` — private project record from discovery through support.
- `clients/_TEMPLATE/proposal.md` — scoped proposal draft.
- `NEEDS.md` — decisions and evidence still needed from you.

The initial workflow niche, ideal buyer, geography, supported systems, delivery limits, proof, security practices, support terms, pricing method, and operating tools are still open. The system asks for those facts before it writes them as business policy.

## Operating loops

The local workflow covers prospect research, inquiry review, discovery preparation, transcript review, project scoping, proposal drafts, build/test planning, launch, and handoff. When no CRM is connected, the private `leads/`, `clients/`, and `tasks/` folders are the working record. Completed lead and client records are ignored by Git by default. Scheduled agent runbooks, CRM writes, email/campaign sending, calendar booking, webhooks, e-signature, and invoicing are inactive templates; no external accounts are connected.

The inbound and close receivers are inherited templates. They are not ready for production until their example targeting rules, credentials, scopes, account IDs, endpoints, and behavior have been reviewed and configured. Keep credentials in environment variables or a provider's secret store; do not commit them.

## First steps

1. Read [SETUP.md](SETUP.md) and continue the interview one question at a time.
2. Confirm which workflow problems and systems you can deliver today, with what boundaries.
3. Select an initial buyer/workflow niche and gather verifiable examples or proof.
4. Run discovery manually before connecting CRM, outreach, or webhook automation.
5. Set pricing and delivery terms only after reviewing your experience and project scope.

## Repository map

| Path | Purpose |
|---|---|
| `.claude/skills/` | Canonical service, buyer, playbook, scoring, and operating guidance |
| `agents/` | Inactive reference runbooks; not scheduled or authorized |
| `leads/` | Private local pipeline; keep completed records out of the public repository |
| `ops/` | Checks and integration/webhook templates |
| `outbound/OUTBOUND.md` | Prospecting and outbound safeguards |
| `ops/receivers/INBOUND.md` | Inbound enrichment and notification setup |
| `close/CLOSE.md` | Proposal, signature, and invoice workflow |
| `AI-AUTOMATION-OPERATING-GUIDE.md` | End-to-end use in Codex without integrations |
| `NEEDS.md` | Open decisions; do not fill these with guesses |
| `SETUP.md` | Guided personalization and gradual setup |

See [docs/architecture.md](docs/architecture.md) for the system loops and [STACK.md](STACK.md) for tool options. This repository is licensed under MIT.
