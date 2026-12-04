# Slack escalation handoff template

Use a concise message to get the right team moving. This is a fictional template; follow the actual organization's channels, permissions, and incident process.

## Before posting

- Confirm the correct customer/account and case ID.
- Remove names, email addresses, account numbers, identity documents, API secrets, seed phrases, and private keys.
- Keep receipts and sensitive evidence in the approved restricted case system. Share only a secure pointer when permitted.
- State what is verified separately from what is suspected.

## Copy-ready format

**Case:** [case ID]  
**Customer impact:** [who/what is affected; current business consequence]  
**Product/flow:** [crypto deposit, bank wire, OTC settlement, API/webhook, onboarding]  
**Observed:** [internal status, partner/bank status, or chain status; source and timestamp]  
**Expected:** [what should have happened]  
**References:** [order ID / TxID / bank reference / request ID; use minimum necessary]  
**Checks completed:** [specific checks and results]  
**Unknowns:** [what still needs confirmation]  
**Action requested:** [trace, reconcile, confirm owner/status, investigate defect]  
**Customer update owner / next update:** [role and time]

## Example, fictional

PAY-SIM-318 | A business funding wire is debited but not credited. Internal ledger shows no credit; partner trace says received/unmatched at 14:20 UTC. Redacted evidence is stored in the restricted case record. Payments Ops: please reconcile the bank reference and confirm whether a ledger entry exists. Customer account owner will update the customer by 16:00 UTC.

## Good coordination practice

Keep the thread focused on a clear action and owner. If a new team takes ownership, capture the handoff in the case tracker. Do not treat a Slack acknowledgment as proof that funds were credited, an OTC order was executed, KYB was approved, or an incident was resolved.
