# Crypto, Web3 & Institutional OTC Operations Playbook

A fictional customer-operations portfolio demonstrating how I structure support workflows, investigate payment and on-chain exceptions, document handoffs, and keep customers informed.

## Start here

- [Operations Wiki](wiki/README.md): support principles, routing guide, and a US onboarding knowledge article.
- [Operational workflows](processes/README.md): 12 decision paths across crypto deposits/withdrawals, fiat rails, OTC, KYB, API/webhooks, DeFi, and security.
- [Customer macros](macros/README.md): 18 ready-to-adapt customer response templates.
- [Fictional US onboarding case](examples/us-business-onboarding.md): a synthetic entity review with customer request, Slack handoff, Jira ticket, and acceptance criteria.
- [Fictional payment exception](examples/slack-jira-payment-exception.md): bank-partner reconciliation through resolution, including the distinction between funding and OTC execution.
- [Slack handoff template](templates/slack-handoff.md) · [Jira issue template](templates/jira-issue.md)
- [GitHub Wiki home](https://github.com/floragois/crypto-otc-operations-playbook/wiki): quick navigation for reviewers.

## Portfolio scope

All people, companies, balances, references, dates, and incidents in the case studies are invented. These are independent examples based on common public fintech and digital-asset support patterns; they do not describe any employer's internal policy or production system. No confidential source documents are included.

Public materials reviewed to inform generic scenarios include an institutional OTC product overview, a business API and onboarding overview, crypto deposit and withdrawal FAQs, on-chain transaction status guidance, and bank-funding help articles. Product rules, supported assets/networks, cutoffs, fees, eligibility, and timelines vary by provider, jurisdiction, and product; verify the current approved source before advising a real customer. The examples intentionally do not reproduce provider-specific thresholds or instructions.

## How I approach a case

1. Confirm the exact flow, impact, identifiers, amount/asset, network or rail, and timestamp.
2. Compare the internal ledger/order with the relevant bank, partner, status page, or public chain state.
3. Identify the action owner and keep facts separate from assumptions.
4. Prevent duplicate transfers, credits, or API retries while the original attempt is unresolved.
5. Share sensitive evidence only through approved restricted channels; never ask for passwords, MFA codes, seed phrases, private keys, API secrets, or bank login credentials.
6. Send a specific customer update, record the handoff, and close the loop after the owning team confirms the outcome.

The portfolio focuses on customer-facing operations and technical issue triage. It does not claim software engineering, trading authority, compliance decision authority, custody authority, or access to any provider's internal systems.
