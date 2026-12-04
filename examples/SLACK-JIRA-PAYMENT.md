# Fictional cross-border payment exception

> Portfolio simulation. Customer, partner, references, timestamps, and amounts are synthetic. No real institution or customer is represented.

## Situation

A business customer reports that a USD transfer is missing. A separate OTC order in the same account is still marked as awaiting settlement. The customer believes the bank transfer funded that order, but the payment reference does not match the reference expected on the order. The operations team must establish whether these are linked before any credit or resend.

## Investigation

- Confirmed the customer provided a bank receipt and its reference through the secure case channel.
- Matched the transfer amount and date to a partner-bank incoming item; verified it was received but remained unmatched in the internal ledger.
- Compared the beneficiary, reference, and expected settlement instructions against the order record.
- Confirmed the OTC quote had expired before acceptance; there was no executed trade to settle.
- Held any manual credit or second transfer pending Payments/Treasury reconciliation and OTC desk confirmation.
- Sent a plain-language update distinguishing “received by partner” from “credited to account” and “quote expired” from “trade executed.”

## Simulated Slack handoff

**#payments-ops | PAY-318 (fictional)**  
**Summary:** Incoming USD item received by partner; ledger has no matched credit. Customer associates it with a separate OTC RFQ.  
**Evidence:** Redacted remittance receipt; synthetic bank reference; partner status confirms receipt. Internal order shows expired quote and no execution event.  
**Risk:** Avoid duplicate credit or payment; do not treat expired quote as an executed trade.  
**Completed:** Reconciled partner reference and order state; no manual ledger adjustment made.  
**Request:** Treasury to confirm unmatched-item handling; OTC desk to confirm no later execution record.  
**Owner / update:** Payments Ops owns the trace; customer update due after reconciliation.

## Simulated Jira issue

**PAY-318 — Reconcile incoming USD item before account credit**  
**Type:** Payment exception  
**Priority:** Elevated only if a verified cutoff or material customer impact requires it  
**Observed:** Partner reports receipt; internal ledger has no matched item. Associated OTC RFQ is expired with no execution record.  
**Expected:** Payment is matched against authorized instructions or returned/escalated under policy; trade status is independently confirmed.  
**Acceptance criteria:** Partner trace is recorded; no duplicate credit is created; OTC status is confirmed by the desk; decision and customer update are logged.

## Customer update example

“I confirmed that the payment partner received your transfer, but it has not yet been matched to your account. I’ve sent the reference to our Payments team to reconcile it. I also checked the separate quote you mentioned: it expired before an order was executed, so it is not currently linked to a completed trade. I’ll update you as soon as the payment trace is complete.”

## What this demonstrates

Ledger/partner reconciliation, OTC lifecycle awareness, precise status language, risk control against duplicate movements, cross-functional escalation, and a customer update with clear ownership and next step.

## Metrics

No operational performance metric is claimed in this fictional exercise.
