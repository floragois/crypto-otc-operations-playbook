# Operations Wiki

A small knowledge base for customer-facing fintech, digital-asset, and institutional operations support. It is designed to show how an operator turns recurring questions into clear workflows, case notes, escalation handoffs, and customer updates.

## Start here

- [Operational workflows](../processes/README.md): decision paths for blockchain transfers, fiat rails, institutional OTC, API/webhooks, and security incidents.
- [Customer macro library](../macros/README.md): customer-ready replies grouped by use case.
- [US business onboarding case study](../examples/us-business-onboarding.md): fictional example of entity onboarding with a mock Slack discussion and Jira ticket.
- [Slack and Jira work sample](../examples/slack-jira-payment-exception.md): fictional payment exception, timeline, handoff, and closure.

## Working principles

1. **Separate observation from interpretation.** Record what the ledger, payment partner, bank, customer, or blockchain explorer actually shows. Label assumptions and unknowns.
2. **Use the right source of truth.** The internal order/ledger is used for platform state; the partner/bank reference for fiat movement; a chain explorer for public on-chain status; and the approved account workflow for onboarding status.
3. **Route by ownership.** Customer Support owns clear communication and completeness of the case; Operations traces money movement; Compliance owns risk decisions; Security owns suspected compromise; Engineering investigates reproducible platform defects; Trading/OTC Ops confirms quotes, orders, and settlement instructions.
4. **Avoid duplicate movement.** Do not tell a customer to repeat a deposit, payout, withdrawal, or API request until the first attempt is reconciled and idempotency is understood.
5. **Protect sensitive information.** Store no real identity data, account numbers, credentials, private keys, transaction identifiers, or confidential employer material in this public sample. Request documents only through an approved secure channel.
6. **Close the loop.** Name the next owner, expected next update time, and exact customer-facing summary. If the issue is resolved, recap the result and what the customer should check.

## US onboarding knowledge article (fictional example)

The attached blank onboarding form was used only to understand common information categories. This sample does not reproduce its thresholds or decision rules and does not contain the form or any real applicant data.

### Individual profile: information categories

A generic checklist may include legal name, contact details, residential address, country, date of birth, identity document and issuing country, tax-identification category, account purpose, source of funds, expected activity, and whether the person is acting for someone else. Which fields and documents are required depends on the product, jurisdiction, and current approved policy.

### Business profile: information categories

A generic entity checklist may include legal name and trade name, entity type, business description, jurisdiction, registered and operating addresses, formation details, tax identifiers, business website or operating evidence, ownership/control persons, authorized users/signers, purpose of account, source of funds, expected transaction activity, and any applicable licensing or additional diligence material.

Possible supporting documents can include formation/ownership records, address evidence, invoices or receipts, proof of funds, operating activity, and license information where applicable. This is a category map for a fictional example, not a universal or exhaustive document requirement.

### Review workflow

- **Received:** confirm the application is associated with the correct individual/entity profile and record a case ID.
- **Completeness check:** list each missing, expired, unreadable, or inconsistent item separately; do not ask for unrelated documents.
- **Customer action:** send a concise request through the approved secure upload channel and explain what needs correction.
- **Review:** route ownership/control, third-party funding, unusual activity, high-risk geography, or other policy questions to the authorized Compliance reviewer. Support must not approve or promise an outcome.
- **Ready / more information / under review:** communicate only the status approved for customer disclosure; set a next update point.
- **Activation check:** when status is approved, confirm the requested product/access is enabled; route a technical access mismatch to Operations or Engineering with a timestamp and account reference.

## Escalation routing guide

- **Deposit / payout / bank reconciliation:** Payments Operations or Treasury Operations.
- **Crypto wallet / custody / on-chain crediting:** Wallet or Digital Asset Operations.
- **Trade quote / OTC order / settlement instruction:** authorized Trading or OTC Operations.
- **Entity ownership, source of funds, use case, or document review:** Compliance / KYB.
- **Lost access, phishing, unauthorized movement:** Security / Fraud incident path.
- **Reproducible API, webhook, or product defect:** Technical Operations / Engineering, after request IDs, timestamps, sanitized response, and impact are collected.

Escalation is not an outcome. The owning team must confirm findings before Support tells the customer that funds were released, recovered, approved, or settled.

## Source and scope

This is an original, fictional portfolio knowledge base informed by common public-facing fintech and digital-asset help-center patterns. It does not represent an employer's policy, production system, or internal process. See the root [README](../README.md) for boundaries and research notes.
