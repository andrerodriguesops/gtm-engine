---
name: service-delivery
description: >
  Plan and document delivery of a custom AI automation project, from approved scope through
  build, testing, launch, handoff, and support. Invoke for project scoping, implementation
  planning, workflow design, acceptance testing, launch readiness, or client handoff.
---

# AI automation service delivery

This skill governs project work after workflow discovery. Read `product-context`, `company-context`,
`sales-playbook/references/commercial.md`, and `docs/non-negotiables.md`. Use
`clients/_TEMPLATE/automation-project.md` as the project record. Keep a separate copy for each
client in the private working area.

## Delivery gates

Never skip a gate. If required evidence is missing, record the unknown, assign an owner and next
action, and stop before dependent work. A proposal or plan is not authorization to access data,
change a production system, send a message, or incur a paid service cost.

### 1. Discover and baseline

- Capture the current process from the person who performs or owns it.
- Map trigger, inputs, steps, tools, handoffs, frequency/volume, exceptions, rework, and current
  approvals.
- Record the baseline and the buyer's desired outcome. Use measured values only when the client
  supplies or approves the measurement method.
- Identify the decision maker, process owner, system owners, users, timing, and decision path.

### 2. Confirm feasibility and authorization

- Inventory each system, data type, owner, supported connector/API, plan requirement, and access
  method. Verify Make.com modules and Claude/API access in the actual accounts before promising
  an integration.
- Confirm the client has authority to grant access and that data use is permitted. Record data
  classification, retention, region, and any security review the client requires.
- Separate deterministic steps from model-based steps. State why AI is needed; define allowed
  inputs/outputs, validation, confidence handling, human review, and prohibited actions.
- Define duplicate prevention, retries, rate limits, failure alerts, audit log, manual fallback,
  and rollback. Prefer least privilege and test data.
- If any critical permission, connector, data path, or failure behavior is unknown, mark
  feasibility `pending`; do not promise delivery or connect production.

### 3. Scope and commercial approval

- Specify deliverables, exclusions, dependencies, client responsibilities, acceptance criteria,
  milestones, timeline assumptions, handoff, and support boundaries.
- Record each success measure, its baseline, target or evaluation method, and who verifies it.
- Prepare the project-specific quote only after reviewing scope, risk, integration effort, testing,
  support, delivery capacity, and relevant experience. Read `commercial.md`; never invent a price.
- The user approves the complete proposal and legal terms before it is sent. Start no build work
  until the agreement and client authorization are recorded.

### 4. Build in controlled stages

- Use a development/test environment and representative, minimized test data before production.
- Build the smallest complete path first, with explicit input validation, idempotency, error
  handling, human approval gates, observability, and a documented manual fallback.
- Keep secrets in the client's approved secret store or the selected platform's secret manager.
  Never write tokens, passwords, private payloads, or live personal data into this repository,
  prompts, screenshots, or commit history.
- Keep a dated change log and record platform/module versions and configuration decisions without
  copying secret values.
- Get the client's process owner to review each material design change before it affects scope,
  cost, schedule, or production behavior.

### 5. Test and accept

Run and record at least: normal case; missing/invalid input; duplicate event; ambiguous or low
confidence model output; exception/hand-off; permission failure; external service timeout/rate
limit; retry behavior; notification/alert; and recovery/rollback. Add data/privacy cases required
by the client. Each test has expected result, observed result, evidence reference, and pass/fail.

The client process owner approves user acceptance against the written acceptance criteria. Failed
or untested critical cases block launch. Do not turn on production writes or automated external
actions until the user and authorized client owner approve the tested release and rollback plan.

### 6. Launch, hand off, and support

- Schedule the change with the client owner; confirm backup/export, rollback owner, alert route,
  and production access before deployment.
- Observe the first production runs and reconcile outputs with the source of truth. Record issues
  and pause the flow if data is lost, duplicated, exposed, or acted on incorrectly.
- Hand over an architecture/data-flow summary, operator guide, credentials ownership (never
  credential values), monitoring/alert guide, known limits, rollback steps, and support contact
  and period as agreed.
- Record acceptance and outstanding items. Ongoing monitoring, maintenance, model/API usage,
  changes, and incident response are included only if the signed scope says so.

## Output

Update the project record with evidence and decisions. Return a concise status: gate reached,
completed evidence, open risks, owner/date for each next action, and whether the next phase is
blocked. Never imply that a plan or test proves production reliability beyond the cases actually
run.
