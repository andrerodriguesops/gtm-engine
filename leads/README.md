# Private lead workspace

Copy `_TEMPLATE/lead.md` into a private record named `leads/<company-or-person-slug>.md`.
This is the default pipeline when no CRM is connected. Each lead record stores sourced evidence,
qualification, approval, outreach history, next action, and the discovery decision.

Completed lead records are user data and must stay out of the public repository. `.gitignore`
excludes them by default while keeping this README and the blank template available.

Stages and qualification rules live in `../outbound/OUTBOUND.md` and
`../.claude/skills/crm-records/SKILL.md`. A person approves any contact, outreach, booking, or
stage change. Do not scrape LinkedIn or automate LinkedIn messages/connections.
