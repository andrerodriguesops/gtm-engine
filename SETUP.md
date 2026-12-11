# Setup for your AI automation business

Use GPT and Codex with this repository. Open the cloned fork in Codex and ask it to continue this interview. Codex should ask one question at a time, update the files listed below, and record unknowns in `NEEDS.md`. You can pause and resume by asking it to continue setup. No Claude subscription is needed.

The local end-to-end sales and delivery path is in [AI-AUTOMATION-OPERATING-GUIDE.md](AI-AUTOMATION-OPERATING-GUIDE.md). Use it now with private local records; do not wait for CRM or Make.com integration setup.

The system is personalized with the facts you have already supplied: you are starting with AI automation services, and you want pricing to be decided for each project based on scope and your relevant experience. Everything else remains to be confirmed.

## 0. Decide where private business data belongs

The upstream repository is public. A fork of a public repository is public and cannot be made private by itself. Keep this fork limited to generic system code and materials. If you want to store prospect/client records or nonpublic commercial details, create a separate private repository and copy the reviewed system there. GitHub explains the rule in its [fork visibility documentation](https://docs.github.com/en/pull-requests/reference/forks#visibility-of-forks).

## 1. Define the service and fit

Interview the user about:

- The kinds of business processes they can confidently automate today, their tools and technical boundaries, and what they will not take on.
- Preferred clients or industries, geography, company size, and the people who own the workflow and approve a project. Do not infer these.
- The prospect's workflow, current steps, frequency, time/error cost, systems, data access, exceptions, human review needs, and desired measurable outcome.
- Relevant work experience, portfolio artifacts, references, and which claims are verifiable. Keep an empty proof table empty.
- Delivery capacity, maintenance/support, privacy/security constraints, and the project decision process.
- Their current tools, booking method, CRM, and how they want to find prospects.

Then update:

| File | Content |
|---|---|
| `.claude/skills/company-context/SKILL.md` | Confirmed buyer profile, workflow-fit standard, positioning, and proof |
| `.claude/skills/product-context/SKILL.md` | Specific services and the user's real capabilities, marked confirmed or planned |
| `.claude/skills/sales-playbook/references/commercial.md` | Custom-scope pricing policy; actual prices only after the user rules them |
| `.claude/skills/sales-playbook/SKILL.md` and `references/objections.md` | Automation discovery and scope/proposal calls, grounded in the user's answers |
| `.claude/skills/sales-call-scorer/PLAYBOOK.md` | Qualification and next-step behaviors suited to service projects |
| `.claude/skills/service-delivery/SKILL.md` and `clients/_TEMPLATE/automation-project.md` | Feasibility, project controls, testing, launch, handoff, support |
| `clients/_TEMPLATE/proposal.md` | Client-specific proposal draft, reviewed by the user before sending |
| `docs/non-negotiables.md` and `AGENTS.md` | Any additional user-approved business rules |
| `STACK.md` | Tools the user has chosen, not assumed |

Until a service niche is chosen, qualify by workflow fit, not by guessed industry or company size. A lead is pending if workflow fit, access, outcome, or authority is unknown. Do not recommend a call merely because someone submitted a form or matches a demographic.

## 2. Choose a simple operating stack

Start with Codex, this repository, and a manual lead/task log. Choose only tools you already use or need next. A CRM, email, calendar, form, call recorder, Slack, enrichment provider, and hosting platform are optional. Codex can access them only if a supported connection or API is configured; otherwise keep their steps manual. Never make setup depend on an unavailable connector.

Record tool names, account IDs, and integration status in the relevant skill/runbook only after the user confirms them. Keep API keys outside the repository.

## 3. Establish the qualification and booking path

Before a booking link is offered, collect enough information to decide whether the workflow plausibly fits an AI automation service:

1. What process is repetitive or delayed today, and who performs it?
2. How often does it run, and what time, errors, or missed opportunities result?
3. Which tools and data are involved? Can the prospect authorize access?
4. What exceptions need human judgment or approval?
5. What outcome would make a project worthwhile, and by when?
6. Who owns the process and approves a project? What investment range is realistic, if they are ready to discuss it?

If the form cannot capture these answers, review the inquiry manually before sharing the booking link. Do not rely on an automated score alone. Ask follow-up questions for unclear cases; close or refer requests outside the service only when the user has defined the boundary.

## 4. Run a first discovery by hand

Use the discovery flow in `.claude/skills/sales-playbook/SKILL.md`. After the call, ask Codex to summarize the workflow, evidence, constraints, unknowns, fit decision, and agreed next step. A proposal is not ready until scope, deliverables, dependencies, acceptance criteria, support, timeline, and project-specific price are reviewed by the user.

No CRM or transcript connection is required. The user can paste their own notes or transcript, with sensitive data removed where appropriate. Codex drafts follow-ups; the user reviews and sends them.

## 5. Deliver an approved project safely

After discovery, create a private project record and follow the gates in `.claude/skills/service-delivery/SKILL.md`. Confirm client authority, technical access, data handling, scope, acceptance tests, rollback, and the signed agreement before build or production access. Proposal approval alone does not authorize a production change.

## 6. Add automation gradually

Only after the manual flow works, decide whether to add a form, calendar, CRM, inbound receiver, or outbound process. Before any integration goes live:

- Confirm account access, platform plan, data permissions, and the exact action it will perform.
- Test with a record and address controlled by the user.
- Keep prospect creation, campaign enrollment, messages, and bookings behind human review.
- Configure lead-fit rules only from confirmed business criteria. If criteria are incomplete, disable auto-routing and show “pending review.”

The inherited receiver in `ops/receivers/api/inbound-CHANGE-ME.js` is a template for enrichment and notifications, not a ready-to-deploy service. Its example ICP and integrations must be replaced and its behavior reviewed before use.

## Completion

Setup is ready for manual use when the user has confirmed their service boundaries, initial buyer/workflow fit, proof, discovery questions, and pricing policy, and the system records all remaining unknowns. Tool connections and automated flows are optional later steps. Update `SETUP-PROGRESS.md` honestly; do not mark an external integration complete without its check.
