# Close an AI automation project

This is the active close process for the user's custom AI automation service. Use the private
`clients/<slug>/` project record and proposal template. The old HubSpot, DocuSign, and invoice
workflow is preserved in [`../archive/inherited-close-workflow.md`](../archive/inherited-close-workflow.md)
but is not configured or active.

## Close path

1. **Confirm the work is ready to quote.** `automation-project.md` must record the current
   workflow, baseline/outcome, verified systems and access, data/security constraints, human
   approvals, exceptions, feasible design, deliverables, exclusions, acceptance tests, client
   responsibilities, capacity, timeline assumptions, handoff, and support boundaries. If a
   critical dependency remains unknown, return to discovery or label it an explicit proposal
   assumption; do not promise around it.
2. **Approve the commercial terms.** Read
   `.claude/skills/sales-playbook/references/commercial.md`. The project quote is custom and must
   be approved by the user after scope and relevant experience are reviewed. Record the actual
   proposal only in the private client folder. Do not set a reusable price or package without a
   user decision.
3. **Draft the proposal.** Copy `clients/_TEMPLATE/proposal.md` into the private client folder
   and fill it from the project record. Include the solution, integrations, tests, human review,
   failure handling, risks, dependencies, exclusions, acceptance, delivery checkpoints, payment,
   and support terms. Keep every unresolved item visibly open.
4. **Review and send manually.** The user checks every capability, outcome statement, technical
   assumption, quote, timeline, and term. Obtain appropriate legal review of the governing
   agreement and order terms. The user sends the approved proposal and records the exact version,
   recipient, and date in `clients/<slug>/record.md`.
5. **Record the decision.** On a decline, record the reason and any opt-out. On acceptance, do not
   start build work based on a verbal yes alone. Record the signed agreement, authorized client
   representative, scope, and permission to begin.
6. **Handoff to delivery.** Update the project record with owners, approved access, test data,
   milestones, acceptance evidence, and rollback. Follow
   `.claude/skills/service-delivery/SKILL.md` through test, client acceptance, controlled launch,
   and handoff.
7. **Invoice and support.** Invoice only according to the approved agreement. No invoicing,
   e-signature, automatic Closed Won update, or ongoing maintenance is active by default. Keep
   support within the signed scope and record separate requests as change requests.

## Ready-to-send checklist

- [ ] Proposal matches the approved discovery and feasibility record.
- [ ] No unsupported integration, security certification, savings, AI autonomy, case study, or
  delivery claim appears.
- [ ] Deliverables, exclusions, dependencies, acceptance, timing, support, and change process are
  clear.
- [ ] Quote/payment terms are approved and consistent with `commercial.md`.
- [ ] Correct recipient, sender/legal identity, and counsel-reviewed agreement are confirmed.
- [ ] User approved the exact final version before sending.
- [ ] Sent version and date recorded in the private client record.
