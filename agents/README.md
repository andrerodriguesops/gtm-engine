# Optional automation runbooks

The files in this folder are inherited runbooks for scheduled sales operations. They are not connected to the user's accounts and are not ready to run in Codex as-is. The existing schedule and connector directions describe the upstream author's environment.

## Use the system manually first

Open this repository in Codex and ask it to review an inquiry, prepare a discovery conversation, summarize user-provided notes, or draft a follow-up. Codex should follow `AGENTS.md` and the relevant knowledge files under `.claude/skills/`. The user reviews and performs external actions.

## Before enabling a runbook

1. Confirm the user's CRM, calendar, email, call notes, and automation tools.
2. Replace inherited account names, stage assumptions, branch names, score rules, and connector requirements.
3. Limit each routine to a single purpose and define what it may read/write.
4. Require human review before sending a message, booking a meeting, enrolling a prospect, or changing a deal stage.
5. Test with user-controlled records and document a way to stop it.

`postcall`, `digest`, and `keeper` remain reference designs until these steps are complete. No Codex scheduled task is configured by cloning this repository.
