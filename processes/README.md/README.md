# Operational workflows: Crypto, Web3 & OTC

Scenario playbooks for customer operations, payment exceptions, API support, and institutional OTC. All scenarios and data are synthetic.

## Universal triage

1. Confirm customer/business, product, asset/currency, amount, direction, timestamp and timezone.
2. Collect the reference: internal order ID, bank reference, TxID, request ID, or webhook event ID. Use secure channels for sensitive documents.
3. Compare internal ledger/order state with provider, bank, status page, and chain explorer data. Record source and time checked.
4. Identify the action owner: customer, sender/receiver platform, bank, partner, blockchain/protocol, Trading, Treasury, Compliance, Security, or Engineering.
5. Explain confirmed facts, next action, and next update point. Never promise timing, price, settlement, or recovery without confirmation.
6. Escalate with concise evidence and impact; maintain one case owner and recap each customer contact.

## 1. Crypto deposit not credited

**Intake:** asset, amount, source, destination account, network, TxID, time, and memo/tag if applicable.

**Check:** compare the actual destination/network to the instructions that applied when sent; inspect chain result and confirmations; check token/network support, minimums, memo/tag, wallet maintenance, account tasks, and internal ledger.

**Route:** unconfirmed chain transaction → monitor/follow up based on current provider threshold; failed chain transaction → customer contacts sending platform; confirmed and sufficiently final on-chain but absent internally → Deposit Ops reconciliation; unsupported asset/network, wrong address, missing memo, or below-minimum → use approved recovery policy only if available. Never imply recovery is guaranteed.

**Case note:** TxID, network, confirmation state, destination match, ledger state, maintenance check, owner, next update.

## 2. Withdrawal pending or missing

**Intake:** withdrawal ID, asset, amount, destination/network, time, status, and whether a TxID exists.

**Check:** distinguish queued/reviewing from broadcast. Review account activity, security review, maintenance, balance/fees, provider status, and chain data if a TxID exists.

**Route:** within published processing window and not broadcast → explain status and monitor; security/compliance hold → authorized team only, no speculation; broadcast but chain failed → sending platform's wallet/engineering owner; confirmed → verify destination/network and advise checking the receiving wallet/platform; internal state conflicts with provider/chain or threshold passed → Withdrawal Ops. Never ask for private keys or recovery phrases.

## 3. Wrong network, token, address, or missing memo

Compare sender receipt with the receiving platform's supported asset/network/address/memo instructions and inspect the TxID. Separate pending from confirmed transfers. Pending transactions may only be cancellable if the sending service provides that feature. Confirmed chain transactions are generally irreversible. Explain that recovery may be unavailable. If funds reached an address controlled by the platform and an approved recovery process exists, route with evidence; otherwise the external recipient/wallet provider may be the next contact. Never direct customers to unofficial recovery websites.

## 4. Fiat deposit delayed at bank or partner

**Intake:** amount/currency, sending bank, account-owner name, timestamp, payment rail, bank reference, and redacted proof if needed.

**Check:** reference/memo and beneficiary against approved instructions; partner status and internal ledger; cut-off/weekends/holidays; account-owner-name match; any return or review status.

**Route:** bank has not released payment → customer checks with bank; partner received but account is not credited beyond expected window → Payments/Treasury Ops with reference; name mismatch, missing reference, third-party sender, or return → authorized reconciliation/Compliance path. Never ask for bank login credentials or advise bypassing bank controls.

## 5. Fiat withdrawal marked paid but not received

Distinguish submitted, accepted, and settled statuses. Check payout reference, rail, date, beneficiary details already on file, and partner response. Submitted but not accepted → Payments Ops traces/retries under policy. Partner confirms settlement but recipient cannot locate it → provide trace reference securely and suggest recipient bank search. Returned/rejected → confirm correction path before resending. Never create a duplicate payout as a test.

## 6. OTC quote expired, changed, or trade status unclear

**Intake:** client entity, RFQ/order ID, pair, side, size, quote timestamp/expiry, acceptance evidence, and settlement instructions.

Compare recorded quote and validity window with acceptance and order state. Confirm indicative vs executable quote and whether order acceptance is recorded. Expired before acceptance → obtain a fresh quote from authorized desk. Accepted in validity window but state conflicts → OTC Trading/Trade Support with timestamped evidence. Do not backdate, recreate, or promise the old price; do not give investment advice.

## 7. OTC trade executed, settlement leg missing/mismatched

**Intake:** trade ID, entity, side, asset pair, agreed size, currency, settlement rail/network, beneficiary, and confirmed settlement date/time.

Reconcile trade confirmation to fiat receipt/payout and on-chain transfer. Check amount, fees, destination, network, reference/memo, and statuses. Missing or mismatched leg → OTC Ops plus owning Treasury/Payments or Wallet Ops, with business impact and contractual cutoff. Do not instruct a second transfer or amend instructions without authorization and dual control.

## 8. KYB or institutional readiness incomplete

Confirm entity/jurisdiction, authorized contact, requested flow (OTC, treasury, vendor payment, API), and exact account status. Inspect applicable regional checklist; identify missing, expired, inconsistent, or unreadable documents and required signer/authorized-user steps. Send a specific secure re-submission request for quality issues. Ownership conflicts or unusual third-party funding → Compliance review; do not predict approval or disclose confidential review rules. Approved account but product access blocked → Onboarding Ops with account ID and timestamp. Support does not approve KYB.

## 9. Vendor, payroll, or mass-payment exception

Reconcile batch and each line item: batch ID, success/fail/pending counts, amount totals, beneficiary validation, duplicate/idempotency indicators, approval state. Before release, pause only the affected batch through authorized controls if duplicate/wrong beneficiary/amount mismatch is suspected. After release, trace specific payment with Payments Ops. Never resubmit a whole batch until completed items and idempotency are verified.

## 10. API, webhook, or on-chain status mismatch

**Intake:** sandbox/production, endpoint/product area, timestamp/timezone, request/correlation ID, event ID, sanitized status/response, expected vs actual. Ask customer to remove secrets and personal data from logs.

Compare dashboard/status endpoint, internal order, webhook delivery history, and explorer if relevant. Check HTTP class, retries, event order, and idempotency key. Customer validation/configuration issue → explain the field and safe next check. Delayed/duplicate webhook with completed payment → reconcile against canonical transaction state. Reproducible internal service issue → Engineering/Platform Ops. Any risk of duplicate money movement → stop retries and escalate immediately to Payments/Engineering Ops.

## 11. DeFi, bridge, or dApp balance not visible

Check source/destination chains, wallet address, token contract, TxID, bridge/app status, destination confirmations, and wallet display. Distinguish pending bridge execution from wallet UI/RPC issue. Pending → monitor the bridge, do not duplicate. Destination confirmed but UI blank → refresh/switch network and consult official wallet instructions. Failed contract call or wrong destination → explain observed on-chain result and route to protocol/wallet owner where applicable. Never promise reversal or request wallet secrets.

## 12. Suspected compromise, phishing, or unauthorized transaction

Treat as a security incident. Verify using approved procedures, preserve timestamps and transaction IDs, and route urgently to Security/Fraud. Direct customer to official account-protection steps through a verified channel. Do not request MFA codes, send unverified login links, or continue routine troubleshooting while unauthorized activity may be active. Follow company incident and regulatory procedures.

## Escalation handoff template

- Customer/account and product:
- Impact and urgency:
- Expected vs observed:
- Internal order/case/batch ID:
- TxID / bank reference / request ID / event ID:
- Amount, asset/currency, network/rail:
- Timestamp and timezone:
- Internal status vs provider/chain status:
- Checks completed and secure evidence location:
- Team/action requested:
- Customer update sent and next update time:

See the root [README](../README.md) for source references and scope. Customer-facing replies are in the separate [macro library](../macros/README.md).
