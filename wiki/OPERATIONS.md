# Operations Wiki

> Fictional portfolio reference for demonstrating customer and technical operations judgment. Examples are invented and must not be treated as a real company’s policies or service commitments.

## Operating principles

1. Establish the product flow and the authoritative status before offering a cause or fix.
2. Protect funds and customer data: avoid duplicate payments, blind retries, unsafe channels, and requests for passwords, MFA codes, seed phrases, or private keys.
3. Record facts separately from hypotheses. Use exact IDs and timestamps, not assumptions.
4. Give the customer one accountable owner, a clear next action, and a realistic next update time.
5. Escalate with an actionable question and evidence summary; retain customer communications through resolution.

## Case lifecycle

**Intake → verify → diagnose → route → update → resolve → learn.** Capture the request, scope and impact; verify against the appropriate source of truth; isolate the failure layer; assign the team with authority; communicate progress; confirm the final state with the customer; tag recurring issues for process or product follow-up.

## Routing guide

| Signal | First checks | Owner |
| --- | --- | --- |
| On-chain deposit/payout state | Network, TxID, confirmations, supported asset, ledger | Wallet or Deposit/Withdrawal Ops |
| Bank transfer / payment rail | Reference, beneficiary, partner receipt, ledger, cutoff | Payments/Treasury Ops |
| Trade quote or settlement | RFQ/order state, acceptance timestamp, trade confirmation | OTC Desk / Trade Ops |
| Business profile incomplete | Current regional checklist, missing evidence, account status | KYB Operations; Compliance for judgment |
| API/webhook mismatch | Environment, request/event ID, sanitized logs, canonical status | Technical Operations; Engineering for reproducible defect |
| Suspected compromise / unauthorized movement | Secure verification, timestamps, transaction references | Security/Fraud immediately |

Routes are illustrative. Follow the real organization’s incident, product, compliance, privacy, and jurisdictional procedures.

## U.S. business onboarding example

For a business requesting settlement, treasury, or API access, an intake may need to establish the legal entity and formation jurisdiction, registered and operating addresses, authorized contact, ownership/control, business activity, purpose/source-of-funds context, expected transaction activity, and supporting business records. Exact evidence and eligibility depend on current policy and jurisdiction.

### Review sequence

- Confirm what product and flow the business is requesting.
- Compare the submitted identity and entity details for completeness and consistency.
- Identify specific missing or expired materials; request them through a secure upload path.
- Keep the case pending when a required fact is unresolved; do not imply approval.
- Send eligibility, ownership ambiguity, or unusual activity to an authorized Compliance reviewer.
- Record reviewer status and route post-approval access issues to Operations.

See the [fictional onboarding case](../examples/US-ONBOARDING.md) for a sample handoff and customer request.

## Slack handoff standard

Include case ID, concise summary, verified evidence, customer impact, risk/urgency, completed checks, requested decision/action, team owner, and next update owner/time. Keep personal and financial documents in approved secure storage; put only a secure reference in chat.

## Jira issue standard

Write a specific title; choose a suitable work type and priority; state environment, expected behavior, observed behavior, timestamps, sanitized references, checks already completed, impact, and an actionable acceptance criterion. Do not place secrets or unredacted identity/payment data in the issue.

Templates: [Slack handoff](../templates/SLACK-HANDOFF.md) · [Jira issue](../templates/JIRA-ISSUE.md)

## Macro library

Use the [customer support macros](../macros/index.md) as starting points. Confirm the case facts and current product policy before sending. A macro is a communication aid, not an operational decision.

## Portfolio navigation

- [12 crypto, Web3, OTC, payments, KYB and API workflows](../processes/WORKFLOWS.md)
- [Fictional U.S. business onboarding](../examples/US-ONBOARDING.md)
- [Fictional payment exception with Slack/Jira handoff](../examples/SLACK-JIRA-PAYMENT.md)
- [Customer reply macros](../macros/index.md)

## Scope and evidence

This repository demonstrates structured triage, documentation, customer communication, and escalation design through fictional cases. It does not claim production system access, an implemented integration, real customer outcomes, or measured portfolio performance.
