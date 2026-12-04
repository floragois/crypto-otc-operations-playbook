# Crypto, Web3 & OTC workflows

Fictional operations playbooks for customer support, Payments/Treasury, digital-asset operations, OTC, KYB, API support, and Security. These are decision aids, not company policy. Confirm the current product instructions and jurisdiction before advising a real customer.

## Universal triage

1. Confirm product flow, customer/account, amount and currency/asset, network or rail, timestamp/timezone, and customer impact.
2. Collect the safest useful reference: case/order ID, bank reference, transaction hash, request ID, or webhook event ID.
3. Compare internal ledger/order status with partner/bank status, current service notices, and chain explorer data where relevant.
4. Separate confirmed facts from assumptions and identify the next owner.
5. Avoid duplicate movements or API retries until the original attempt is reconciled.
6. Update the customer with what is known, next action, and next update time.

## 1. Crypto deposit not credited

**Intake:** asset, amount, sending platform/wallet, receiving account, network, TxID, timestamp, memo/tag if applicable.

**Check:** compare address and network with the active deposit instructions; inspect chain status and confirmations; check asset/network support, required memo, minimums, maintenance notices, account alerts, and internal ledger.

**Route:** pending confirmations -> monitor against the current threshold. Failed on-chain transaction -> sender contacts the sending platform. Confirmed and sufficiently final on-chain but absent from ledger -> Deposit Ops reconciliation. Unsupported asset/network, wrong address, missing memo, or below-minimum -> follow an approved recovery policy only if one exists; do not imply recovery is available.

## 2. Withdrawal pending or missing

Distinguish an internal queued/review status from a transaction already broadcast to the chain. Check withdrawal ID, current account status, address/network, maintenance, security review, and whether a TxID exists. No TxID and still within the current processing window -> explain status and monitor. Security review -> authorized Security/Compliance path, without speculating on the reason. Broadcast and confirmed -> verify the receiving address/network and route a UI/display issue to the wallet owner. Escalate to Wallet Ops when the internal status conflicts with the provider or chain, or a published threshold is exceeded.

## 3. Wrong network, asset, destination, or missing memo

Compare the sending receipt with the receiving product's supported asset/network/address/memo instructions and inspect the TxID. A pending transfer may only be cancellable if the sending service offers cancellation. Confirmed chain transactions are generally irreversible. If the funds reached an address controlled by the platform and an approved recovery procedure exists, submit evidence to that queue; otherwise contact the external recipient or wallet provider. Never recommend unofficial recovery sites or ask for private keys.

## 4. Fiat deposit delayed at a bank or partner

**Intake:** amount/currency, sending bank, account-owner name, date/time, payment rail, bank reference, redacted proof if required.

Check sender/beneficiary name against applicable instructions, reference/memo, partner receipt, ledger, cutoffs, weekends/holidays, and any return/review status. Bank has not released it -> customer follows up with the bank. Partner received it but ledger is uncredited beyond the expected window -> Payments/Treasury Ops with trace evidence. Name mismatch, missing reference, third-party funding, or returned item -> authorized reconciliation/Compliance route. Do not ask for bank credentials or advise bypassing bank controls.

## 5. Fiat withdrawal marked paid but not received

Clarify whether the system means submitted, accepted, or settled. Check payout reference, rail, date, beneficiary information already on file, and partner response. Submitted but not accepted -> Payments Ops traces under policy. Partner confirms settlement -> give the customer a trace reference through a safe channel so their bank can search. Returned/rejected -> verify the correction path before resending. Never create a duplicate payout as a test.

## 6. OTC quote expired or trade state unclear

Collect client/entity, RFQ/order ID, asset pair, side, size, quote timestamp/expiry, acceptance evidence, and settlement instructions. Compare the authorized quote record with acceptance time and order status. Expired before acceptance -> request a fresh quote from the authorized desk. Accepted inside validity but order state conflicts -> OTC Trade Support with timestamped evidence. Never backdate, recreate, or promise a prior quote; customer support does not provide investment advice.

## 7. OTC trade executed but settlement leg is missing or mismatched

Collect trade ID, legal entity, agreed side/pair/size, currency, rail/network, beneficiary, and confirmed settlement terms. Reconcile trade confirmation to fiat receipt/payout and on-chain movement, including fees, destination, memo, and status. Missing or mismatched leg -> OTC Ops plus the owning Treasury/Payments or Wallet Ops team. Include business impact and any confirmed cutoff. Do not instruct a second transfer or alter settlement instructions without authorization and dual control.

## 8. Business KYB or account readiness incomplete

Confirm entity/jurisdiction, authorized contact, requested flow (OTC, treasury, vendor payments, or API), and exact account status. Compare the profile with the current regional checklist; itemize missing, expired, unreadable, or inconsistent documents. Send a targeted request via secure upload. Ownership/control questions, third-party funding, unusual activity, or geographic/product eligibility -> authorized Compliance reviewer. Do not predict approval, reveal confidential review rules, or activate a product before status is recorded. If approved status and feature access conflict, route the account reference and timestamp to Operations.

## 9. Vendor, payroll, or mass-payment exception

Reconcile the batch and each item: batch ID, succeeded/failed/pending counts, amount totals, beneficiary validation, idempotency indicators, and approval state. Before release, pause only affected items using authorized controls if duplicate, wrong-beneficiary, or amount mismatch is suspected. After release, trace each affected payment with Payments Ops. Never resubmit the entire batch until completed items and idempotency are verified.

## 10. API, webhook, or payment status mismatch

**Intake:** sandbox/production, endpoint/product, timestamp/timezone, request/correlation ID, event ID, sanitized response, expected vs actual result. Remove secrets and personal data from logs.

Compare dashboard/status endpoint, internal order, webhook delivery history, and explorer if relevant. Check response class, retries, event order, and idempotency key. Customer validation issue -> explain the field and safe next check. Duplicate/delayed webhook with completed payment -> reconcile to canonical transaction state. Reproducible internal defect -> Technical Operations/Engineering. Risk of duplicate money movement -> stop retries and escalate immediately to Payments/Engineering Ops.

## 11. DeFi, bridge, or dApp balance not visible

Check source/destination chain, wallet address, token contract, TxID, bridge/app status, destination confirmations, and wallet display. Pending bridge -> monitor, do not submit again. Destination confirmed but wallet display is blank -> refresh/switch network and use the wallet's official token-display instructions. Failed contract call or wrong destination -> explain the observed on-chain state and route to the protocol/wallet owner when appropriate. Never promise reversal or request wallet secrets.

## 12. Suspected account compromise, phishing, or unauthorized transfer

Treat as a security incident. Verify through approved procedures, preserve exact timestamps/transaction IDs, and route urgently to Security/Fraud. Direct the customer to official account-protection steps through a verified channel. Do not request MFA codes or continue routine troubleshooting while unauthorized movement may be active. Follow the organization's incident and regulatory escalation procedure.

## Escalation handoff checklist

- Customer/account and product; impact and urgency.
- Expected versus observed state and source of each observation.
- Order/case/batch ID; TxID, bank reference, request ID, or event ID.
- Amount, currency/asset, network/rail, timestamp/timezone.
- Checks completed, secure evidence location, open question, requested action.
- Team owner, customer update owner, and next update time.

Customer-facing replies are in the [macro library](../macros/index.md). The [Operations Wiki](../wiki/OPERATIONS.md) and fictional [Slack/Jira case studies](../examples/README.md) explain the supporting workflow.
