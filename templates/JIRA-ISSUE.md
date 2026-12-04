# Jira operations issue template

> Use sanitized IDs and secure links. Do not include credentials, secrets, full identity documents, or unredacted financial information.

**Title:** [specific symptom + affected flow]  
**Issue type:** [incident / bug / task / investigation]  
**Priority:** [based on verified impact and urgency]  
**Environment:** [sandbox / production; product or endpoint]  
**Customer impact:** [who/what is affected, scope, verified deadline]  
**Expected:** [documented or agreed behavior]  
**Observed:** [actual state, exact time and timezone]  
**References:** [case/order/batch/request/event IDs; sanitized]  
**Steps to reproduce:** [only if repeatable and safe]  
**Checks completed:** [ledger, partner, chain, API, logs, known notices]  
**Risk controls:** [retry/duplicate movement/security precautions]  
**Evidence:** [secure location; redact before attaching]  
**Owner / dependencies:** [responsible team, handoff]  
**Customer update owner / next update:** [owner and time]

## Acceptance criteria

- [ ] Root state is reconciled against the agreed source of truth.
- [ ] Any financial or account-state correction follows authorization and dual-control requirements.
- [ ] Customer-facing status is accurate and updated.
- [ ] Resolution and relevant evidence references are recorded without unnecessary sensitive data.
