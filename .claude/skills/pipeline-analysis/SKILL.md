---
name: pipeline-analysis
description: >
  Deal-by-deal pipeline health for custom AI automation projects: review workflow fit, value,
  access, oversight, decision readiness, and next action. Use for "pipeline analysis", "which
  deals are at risk", "what needs attention this week". Deal intelligence, not a status digest.
---

# Pipeline analysis

## Read first

`company-context`, `crm-records` (stage ladder), `sales-playbook`.

## For each open deal

1. Read every active private record in `leads/` and linked `clients/` project records. Use the
   local `tasks/` queue for next actions.
2. Use calendar and inbox information only when connected and when the user identifies the
   correct source. Otherwise state that they were not checked; do not infer silence or momentum.
3. Score health 1–5 on: momentum (days since last real exchange), qualification depth, champion
   strength, next step dated, stage honesty (is the stage earned?).
4. Review the service-fit evidence in `sales-call-scorer/RUBRIC.md` §B: recurring workflow,
   business value, authorized system/data access, exceptions and human oversight, decision
   readiness, and investment fit. Mark each known, partial, unknown, or contradicted from calls
   and the deal log. Unknown is not negative evidence.
5. Name the root uncertainty or constraint, what evidence is already sufficient, and one move
   that resolves the most important gap.

A deal whose record is known to be wrong gets fixed or a fix proposed now, not noted.

## Output

```
PIPELINE — [date] — [N] open deals

[Deal] — [stage] — health [n]/5 — [days since last touch]d
  Service fit: workflow [...] | value [...] | access [...] | oversight [...] | decision [...] | investment [...]
  Blocker: [specific gap or constraint] ...
  Confirmed: [evidence that does not need re-checking] ...
  Move: [owner] [action] by [date]
```

Prioritize evidenced business impact, time sensitivity, and risk. Use quote amounts only when a
user-approved quote exists; never invent or estimate pipeline value. Lead with the three records
where one move resolves an important workflow-fit or decision gap.
