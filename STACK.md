# GPT/Codex and business tools

This repository is configured for GPT and Codex. Codex reads `AGENTS.md`; the existing `.claude/skills/` files are retained as the repository's GTM knowledge library and are referenced by Codex instructions and scripts. The user reports Make.com and Claude experience for automation projects; GPT/Codex operates this sales system, and no Claude subscription or connector is assumed.

## Start with the fewest tools

| Need | Starting choice | Add another tool when |
|---|---|---|
| Work with this system | Codex with the fork cloned locally | You need remote or scheduled work supported by your Codex setup |
| Keep business knowledge | Public fork for generic system files; private local notes or a separate private repo for client records | You need synced confidential client or pipeline records |
| Track inquiries and tasks | Private local `leads/` records plus `tasks/` | Follow-up volume makes a CRM useful |
| Book a qualified call | Your existing calendar/booking tool, shared after manual review | You have a repeatable intake and qualification form |
| Capture call notes | User notes or a transcript they choose to provide | Manual notes become a bottleneck |
| Connect apps | Make.com is the user's reported automation platform; begin with review-only scenarios | A CRM, email sender, calendar, and supported Make modules are confirmed |

Make.com and Claude are reported as tools the user has used for automation. The specific service workflows and account access remain to be confirmed. HubSpot, Attio, Google Calendar/Calendly, Gmail, Slack, Clay, lemlist, n8n, Zapier, and hosting platforms are examples inherited from the source repo, not chosen CRM or prospecting tools. Ask which CRM, cold-email sender, booking system, and data sources they use before designing a live integration. Until then, use `AI-AUTOMATION-OPERATING-GUIDE.md` with private local records.

## What Codex can and cannot assume

Codex can read and edit files in the open repository. It can use external apps only when the current Codex environment has an appropriate connection or when the user configures an API/integration. Merely cloning this repository does not connect a CRM, email, calendar, call recorder, or Slack. If there is no connection, prepare drafts and give the user a clear manual step.

Do not assume access to GPT connectors, remote repository write access, a scheduler, or a business account based on this README. Confirm the available tool before promising an action. Keep credentials in environment variables or a service's secret store; never commit them.

## Service-fit before booking

The user sells AI automation services and wants LinkedIn plus cold outreach. The initial booking gate is based on the work, not firmographic enrichment:

- A recurring process and its owner are described.
- The desired business outcome is clear enough to investigate.
- Systems and data access appear possible and authorized.
- Exceptions, privacy constraints, and required human approvals can be discussed.
- The prospect is willing to discuss project scope, decision path, timing, and investment.

If an answer is missing, mark the inquiry pending and ask a follow-up. Do not let an enrichment score, job title, company size, or booking form submission label a lead qualified. Do not automatically enroll a person in a campaign. LinkedIn prospect research and sending remain manual; LinkedIn prohibits unauthorized profile scraping and automated contact actions in its [User Agreement](https://www.linkedin.com/legal/user-agreement). Make's [LinkedIn connector](https://www.make.com/en/integrations/linkedin) lists modules such as publishing and company-post monitoring; confirm the exact module before designing around it and do not assume it enables prospecting or messaging.

Use Make.com first for approved lead intake, deduplication, task/CRM routing, and reply/booking status updates where supported. Keep scenarios in review mode until target criteria and the user's CRM/email/calendar tools are chosen. Before sending cold email, check sender/provider rules, recipient location, the user's suppression list, and an opt-out process.

## Pricing approach

Pricing is not configured. The user's intention is to set a project-specific budget/quote based on scope and relevant experience. See `.claude/skills/sales-playbook/references/commercial.md`. Gather workflow complexity, integrations, access, risk, testing, documentation, maintenance, timeline, and evidence of relevant experience before proposing an amount. Do not copy example market prices from the inherited docs into an offer.
