---
name: weekly-exec-update
description: >
  The weekly executive sales update: a cross-deal digest of every active deal with status,
  latest call score, next step and the most important workflow-fit or decision gap. Use for "weekly exec update", "Friday update",
  "brief leadership on the pipeline". For one deal, use call-debrief.
---

# Weekly exec update

## Workflow

1. Read active private lead records in `leads/` and project records in `clients/` using the
   stages in `crm-records`.
2. Read the latest dated notes, call score, and open tasks in each record.
3. Check calendar and inbox only when connected and identified by the user. Otherwise say those
   sources were not checked; do not infer that no meeting or reply occurred.
4. Name the current evidence gap or constraint from the service-fit rubric (`sales-call-scorer/RUBRIC.md` §B):
   workflow, value, authorized access, human oversight, decision readiness, or investment fit.
   Keep unknown facts distinct from contradicted evidence.
5. Classify each deal: ADVANCED / HELD / SLIPPED / NEW / CLOSED.
6. Roll up.

## Output

```
Status: [N] active leads/projects, [n] advanced, [n] pending, [n] new. Report only counts supported by the local records.

MOVED THIS WEEK
- [Deal]: [stage change], [why, one line]

NEEDS A DECISION
- [Deal]: [decision], [who decides], [by when]

AT RISK
- [Deal]: [evidence gap or constraint], [move]

ALL DEALS
| Deal | Stage | Last call | Score | Next step | Workflow / decision gap |
```

## Hard rules

- Open with plain status facts. No narrative arc, no triumphal framing.
- Every figure comes from an available record. Do not calculate pipeline value unless approved quote values exist in a connected source; do not estimate missing values.
