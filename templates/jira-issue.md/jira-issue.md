# Jira work item template

A good issue captures a single, owned action and lets the next person understand the customer impact without exposing private data. Use the organization's actual project, workflow, permissions, and retention rules.

## Issue fields

**Summary:** [specific verb + issue + affected flow]  
**Issue type:** [incident / task / bug / onboarding request]  
**Status:** [new / investigating / waiting / blocked / resolved]  
**Priority and rationale:** [impact, urgency, and why the selected priority fits]  
**Assignee / accountable owner:** [team or role]  
**Customer update owner:** [role]  
**Next update due:** [date/time/timezone]  
**Related case / Slack thread:** [safe internal reference]

## Description

- **Customer impact:** [what the customer cannot do and business impact]
- **Expected behavior:** [expected state or documented outcome]
- **Observed behavior:** [actual state, source, and timestamp]
- **Scope:** [accounts / transactions / environments affected; use minimum necessary identifiers]
- **Evidence:** [request ID, TxID, bank reference, partner status, sanitized logs; secure links for restricted data]
- **Checks completed:** [check + result]
- **Unknowns / dependencies:** [what needs confirmation and from whom]
- **Action requested:** [trace, reconcile, reproduce, review, or approve]
- **Risk controls:** [avoid duplicate payment/retry, pause action, protect data]
- **Customer communication:** [what has been shared and when]

## Acceptance criteria

- [ ] The accountable team confirms the source of truth and records the result.
- [ ] Any money movement or account change is reconciled and not duplicated.
- [ ] The correct owner completes the action or documents why it cannot be completed.
- [ ] The customer receives an accurate update with the next step or resolution.
- [ ] Sensitive evidence remains in the approved restricted system.
- [ ] The case record includes a concise closure note and any prevention follow-up.

## Example: fictional payment reconciliation issue

**Summary:** Reconcile unmatched inbound business wire  
**Type:** Payment exception  
**Priority rationale:** Funding is unavailable for a planned trade; urgency depends on confirmed business impact and cutoff.  
**Observed:** Partner reports funds received/unmatched; internal ledger has no credit.  
**Action requested:** Trace the bank reference and confirm whether the incoming payment can be matched to the verified business profile.  
**Risk control:** Do not create a manual credit or ask for a second wire while reconciliation is open.  
**Acceptance:** One confirmed ledger credit, no duplicate entry, and a customer update that separates funding status from OTC quote status.

Related: [Slack handoff template](slack-handoff.md) · [fictional payment exception case](../examples/slack-jira-payment-exception.md) · [operations wiki](../wiki/README.md).
