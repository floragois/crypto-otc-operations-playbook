# Fictional case study: bank funding and OTC readiness

> **Portfolio simulation.** Customer, entity, bank, provider, case IDs, timestamps, and amounts below are invented. No employer process or actual incident is described.

## Situation

A fictional business customer says a USD wire intended to fund a planned crypto/fiat OTC trade has left its bank, but the account balance has not updated. The customer shares a redacted payment receipt through the approved secure upload flow. The trade has not been accepted; the indicative quote has expired while funding is being investigated.

**Synthetic case facts**

- Case: PAY-318
- Amount: USD 48,250
- Bank reference: WIRE-SIM-88421
- Customer account: BIZ-SIM-204
- Current internal state: incoming payment not yet matched to the account ledger
- Partner trace state: funds received, reference not matched
- OTC state: quote expired; no executed trade record

These figures and states are invented for this exercise.

## What the operator verifies

1. Confirm the business contact using the approved process and match the payment receipt to the correct account.
2. Compare amount, currency, sender name, beneficiary, value date, and bank reference against the instructions that were active for this payment.
3. Check internal ledger and payment partner status before calling it “missing.” The partner indicates receipt but no account-level match; the ledger has no credit entry.
4. Confirm that the OTC request is only an expired quote and no trade was executed. Do not promise or reuse the prior price.
5. Keep customer documents in the secure upload system; put only a redacted case ID and non-sensitive references in collaboration tools.
6. Ask Payments Operations to reconcile the unmatched payment. Do not submit a duplicate credit or ask the customer to wire again.

## Slack simulation

**Channel:** #payments-ops-sim (fictional)

**Support:** PAY-318 — customer reports USD 48,250 debited for a business funding wire. Redacted receipt is in the secure case system. Internal ledger: no credit entry. Partner trace: received/unmatched. The bank reference on the receipt appears incomplete. Can Payments Ops confirm whether the reference can be matched or whether the sender bank needs to trace it?

**Payments Ops:** We see an inbound item matching the amount and value date, but the transfer reference did not match automatically. Please confirm the sender name and upload date with the customer through the secure case flow. We will not manually credit until reconciliation evidence matches the account.

**Support:** Sender name matches the authorized business account profile. The customer provided an updated remittance confirmation through the secure upload page. I linked the restricted evidence to the case; no banking document is attached here. Please review the partner trace and confirm the posting status.

**Payments Ops:** The reference is now reconciled to the account. The credit is recorded in the ledger. No duplicate payment was created.

**Support:** Confirmed. I’ll tell the customer the account funding now appears in the balance. The earlier OTC quote expired without a trade, so the client must request and accept a new quote if they still want to proceed.

## Jira simulation

**Issue:** PAY-318 — Reconcile unmatched business wire  
**Type:** Payment exception  
**Status progression:** New → Investigating → Waiting for secure customer evidence → Operations review → Resolved  
**Priority rationale:** Business funding unavailable for a planned trade; elevate only if customer impact, cutoff, or current production urgency justifies it.  
**Owner:** Payments Operations  
**Customer updates:** Account owner  

**Description**

- **Expected:** USD funding appears in the business ledger after partner reconciliation.
- **Observed:** Partner trace reports funds received but unmatched; no ledger credit exists.
- **Evidence:** Synthetic reference WIRE-SIM-88421; redacted receipt stored in restricted case system; sender name matches the business profile.
- **Actions completed:** Checked internal ledger, compared partner trace, obtained updated bank remittance evidence through a secure upload, and confirmed no OTC trade was accepted.
- **Risk control:** Do not create a manual credit or ask for a repeat wire until Operations reconciles the transfer.
- **Acceptance criteria:** Partner reference reconciled; a single ledger credit is visible; no duplicate payment entry exists; the account owner sends a clear resolution update; expired quote is not represented as executable.
- **Resolution:** Operations matched the incoming payment to the account and confirmed the ledger credit. Customer was informed that a fresh quote is required for any future trade.

## Customer messages

**While investigating**

> Hi [Name], I’ve confirmed that the payment partner received a transfer matching the amount you sent, but it has not yet been matched to your account balance. Payments Operations is reconciling the bank reference now. Please don’t send a second wire while we trace this one. I’ll update you by [time/date].

**After reconciliation**

> Hi [Name], Payments Operations matched the wire to your account, and the USD balance is now reflected in your account activity. The earlier OTC quote expired before a trade was accepted, so it cannot be reused. If you’d like to continue, the authorized desk can provide a new quote for you to review.

## Closeout and prevention

- Reconcile partner and ledger statuses before telling a customer that a transfer is missing or complete.
- Keep proof of payment in a restricted case system; share only the reference and minimum necessary details in Slack/Jira.
- Do not create duplicate payment instructions or manual credits while an unmatched receipt is open.
- Separate funding resolution from OTC execution: credited funds do not automatically create or accept a trade.
- Add a funding instruction reminder that the bank reference must be included, after confirming that requirement against the current product instructions.
- Keep the customer update owner accountable through closure and recap the result in the case.

## What this demonstrates

Structured money-movement triage, partner escalation, risk-aware case notes, Slack coordination, Jira ownership and acceptance criteria, OTC quote boundaries, and customer communication from first report to resolution.

Related: [process playbooks](../processes/README.md) · [Operations Wiki](../wiki/README.md) · [customer macros](../macros/README.md).
