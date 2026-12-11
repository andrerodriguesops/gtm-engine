---
name: product-context
description: >
  Canonical product context: what each product or module does, the concrete use cases, and the
  STATE of each (live, beta, planned). The authority on what exists. Read before stating any
  capability to a prospect. Pairs with company-context (the commercial layer). On a price,
  sales-playbook/references/commercial.md wins.
---

# Product context

**This file records state as well as capability.** A capability not listed here as live is not
stated as live, anywhere.

## Products

| Product | What it does (one line) | State | Since |
|---|---|---|---|
| AI automation services | Custom-scoped workflow automation using Make.com and Claude where suitable | planned | |

This is the user's chosen service direction and reported tool experience, not confirmation that every project or integration is currently deliverable. Confirm exact capabilities and relevant experience before offering a specific scope.

## Per product

### AI automation services

- **Job it does for the buyer:** Reduce avoidable manual work or errors in a recurring business process; quantify the job with the buyer before proposing work.
- **How it works (the mechanism):** The user reports using Make.com and Claude for automation. Select the actual modules, models, data flow, and human checks after workflow discovery; do not assume a particular connector or integration is available.
- **Demo path:** Not configured; use a real, permissioned example only after the user confirms one.
- **Questions buyers actually ask, with the true answer:** Confirm delivery experience, supported systems, security practices, and support terms with the user before answering.
- **What it does not do:** No universal integrations, guaranteed savings, autonomous decisions, or security certifications are claimed by this file. Define the actual project boundaries per proposal.
- **Delivery lifecycle:** Read `.claude/skills/service-delivery/SKILL.md` before recommending a build, production launch, or support commitment. Discovery, feasibility, testing, acceptance, and handoff are required project gates.

## Integrations

| System | State | Notes |
|---|---|---|
| Make.com | User reports hands-on use; account/module access not verified | Preferred orchestration tool for reviewed lead routing and workflow automation where supported |
| Claude | User reports use in automation work; current subscription/API access not confirmed | Do not assume it is available to run this GTM repository |

An integration claimed in a deck and contradicted on a call is the most common way trust breaks.
Keep this table honest.
