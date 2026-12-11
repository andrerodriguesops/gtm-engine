# AI automation prospecting and outreach pipeline

## What you have chosen

- Lead service: AI automation.
- Tools you report using for automation work: Make.com and Claude. Exact use cases and results still need documenting.
- GTM channels you want: LinkedIn and cold outreach.
- GPT/Codex helps research supplied information, qualify, and draft. Make.com may route records and status updates. The user reviews prospects and messages.
- Target niche and buyer are not chosen. Do not build a large list until they are.

This pipeline is only for the user's AI automation services. Do not add software development, consulting, or another offer as a second service lane unless the user explicitly changes the service canon. The exact workflow niche and buyer remain open; use workflow evidence instead of guessing a vertical or persona.

## LinkedIn boundary

Use LinkedIn manually to find relevant people, inspect their public professional context, and send a personalized connection request or message yourself. Do not scrape profile/search data, automate connection requests or messages, or use browser extensions/bots to drive LinkedIn activity. LinkedIn's [User Agreement](https://www.linkedin.com/legal/user-agreement) prohibits unauthorized scraping and automated actions such as adding contacts or sending messages; its [prohibited software guidance](https://www.linkedin.com/help/linkedin/answer/a1341387/prohibited-software-and-extensions) explains this further.

Make's [LinkedIn integration](https://www.make.com/en/integrations/linkedin) lists supported modules such as publishing posts and monitoring company posts. Do not assume it supports prospect search, connection requests, or direct messages. Use Make for compliant data routing and status notifications, not as a LinkedIn bot.

## Pipeline stages

Use the authoritative stage ladder in [crm-records](../.claude/skills/crm-records/SKILL.md) and record it in `leads/<slug>.md`. This is a local pipeline until the user chooses a CRM. A person advances the lead; an assistant may recommend a stage with cited evidence.

If workflow fit is unclear, keep the lead at **Research needed** or **Replied** with an open question, not **Qualified for discovery**. A title, industry, tool mention, or model score alone is not enough.

## Who counts as relevant

Start from a workflow signal, then identify the person closest to that process and the person who can approve a project. The title varies by workflow; possible role families include operations, sales/revenue operations, customer support/success, finance operations, and business systems. These are examples, not a confirmed ICP. Do not target all of them at once.

For every prospect, record:

- **Workflow hypothesis:** the repetitive or error-prone process you believe may exist.
- **Evidence:** a public company page, job description, first-party post, referral, or the prospect's own statement, with URL and date.
- **Role fit:** why this person may own, use, or approve a change to that workflow.
- **Automation plausibility:** known or likely tools/data path, plus what remains unknown. Do not present a guess as fact.
- **Reason to contact now:** a specific, recent trigger connected to the workflow.
- **Open question:** what you need to ask before deciding that AI automation fits.

No evidence or a weak connection to your service means do not contact yet. Do not collect LinkedIn profile data by scraping or buy lists whose source and permitted use you cannot establish.

## Qualification gate before a call

Before giving someone a booking link, establish enough of the following in a form or short exchange:

- A recurring workflow and its owner.
- Current steps, frequency/volume, and time/error/delay impact.
- Desired business outcome.
- Systems and data involved, with an authorized access path.
- Exceptions, sensitive data, and where a person must review or approve.
- Decision owner, decision process, timing, and willingness to scope a custom project.

Missing detail means ask a focused question. A clear non-automation request or infeasible access situation means do not book an AI automation discovery call; explain the mismatch politely.

## Cold outreach sequence

Keep the first contact short, specific, and honest. State why this person is relevant, the workflow signal you observed, one question, and an easy way to decline. Never claim an outcome, client result, or technical capability that is not recorded in the canon. Write a separate message for the actual evidence; do not spin one generic AI pitch across an entire list.

Use one initial message and at most one useful follow-up unless the user approves another cadence. Stop after a decline, opt-out, bounce, or do-not-contact request. Before any cold email is sent, check the sender identity, recipient location, applicable requirements, provider rules, suppression list, and a working opt-out process. Record the source and lawful basis/permission assessment required by the user's process; this file is not legal advice.

## Make.com scenarios — start in draft/review mode

Do not import the old Clay/lemlist scripts as the default. Build Make scenarios only after confirming the user's accounts and exact modules.

### A. Prospect intake → review queue

Trigger: a user-added row or approved form submission. Make deduplicates on normalized business email/domain, records source URL/date and workflow hypothesis, and creates a CRM/task record in **Research needed**. It must not scrape LinkedIn, send anything, or mark the lead qualified.

### B. Approved email → selected sending tool

Only after the user chooses an email provider and approves the recipient, evidence, exact message, and follow-up plan may Make pass the item to that provider. Do not store credentials in this repository. If approval fields or suppression checks are missing, stop the scenario and create a review task instead of sending.

### C. Reply or booking → pipeline update

When the selected email tool or booking service exposes a supported trigger, Make can record the reply/booking and create a review task. A booking event alone does not make the lead qualified. The user checks workflow fit, confirms attendees, and decides the next stage.

### D. LinkedIn activity

Keep prospect research and connection/message actions in LinkedIn's normal user interface. Make may receive a manually entered activity status in the user's CRM, if a supported integration is available; do not automate LinkedIn account actions.

## Message structure

1. One real reason this person is relevant.
2. A concise workflow hypothesis, explicitly framed as a question rather than a claim.
3. One low-pressure question about the current process.
4. A simple opt-out/decline path.

Do not send a meeting link in the first cold message by default. Offer a short discovery after the person confirms a relevant workflow and agrees that discussing it would be useful.

### LinkedIn connection note (manual)

> Hi [Name] — I noticed [specific, dated workflow signal] at [Company]. I work on AI automation with Make.com and Claude, and I'm trying to understand how teams handle [workflow]. Is that something you oversee?

Use only when each bracket can be completed with a real source. Edit it to sound like you. Send through LinkedIn yourself; do not automate the action.

### Cold email draft

**Subject:** Question about [specific workflow] at [Company]

> Hi [Name],
>
> I noticed [specific, dated signal and source]. I work on AI automation using Make.com and Claude. Is [workflow hypothesis] part of your team's process, or does someone else own it?
>
> If it is relevant, I would be glad to learn how it works today and see whether automation is worth exploring. If not, no problem—let me know and I won't follow up.
>
> [Name and accurate sender details]

This is a draft framework, not a mass-send template. Personalize the signal, confirm the right person, verify sender requirements, and include whatever opt-out and business identity information the recipient's location and email provider require before sending.

## Current setup gaps

The user's exact workflow niche, buyer titles, geographic targeting, evidence/portfolio, CRM, cold-email provider, booking tool, and Make account scenario are not yet configured. Resolve these in `NEEDS.md` before switching a Make scenario from draft to live.
