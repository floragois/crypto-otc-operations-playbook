# Crypto, Web3 & Institutional OTC Operations Portfolio

I built this portfolio to show how I approach customer-facing operations: clarify what happened, verify it against the right source of truth, prevent duplicate movement, route the issue to the team that can act, and keep the customer informed.

## Review my work

- [Operations Wiki](wiki/OPERATIONS.md) — principles, lifecycle, case routing, U.S. business onboarding, and Slack/Jira standards.
- [12 operational workflows](processes/WORKFLOWS.md) — crypto deposits and withdrawals, bank transfers, OTC lifecycle, KYB, bulk payments, API/webhooks, DeFi, and account security.
- [Customer macros](macros/index.md) — a dedicated library of ready-to-adapt responses for common crypto, fiat, OTC, KYB, and API issues.
- [U.S. business onboarding case](examples/US-ONBOARDING.md) — fictional KYB evidence review with a customer request, escalation, and decision criteria.
- [Payment exception case](examples/SLACK-JIRA-PAYMENT.md) — fictional partner/ledger reconciliation and OTC status clarification with Slack and Jira examples.
- [Slack handoff template](templates/SLACK-HANDOFF.md) · [Jira issue template](templates/JIRA-ISSUE.md)
- [GitHub Wiki](https://github.com/floragois/crypto-otc-operations-playbook/wiki)

## What the examples demonstrate

- Payment and ledger reconciliation across bank, partner, and on-chain states.
- Customer support judgment for crypto deposits, withdrawals, wallet transfers, and missing funds.
- Institutional OTC workflow awareness: RFQs, quote expiry, execution status, and settlement legs.
- Technical Operations triage for API and webhook status mismatches, without exposing secrets or retrying blindly.
- Business onboarding and KYB evidence-gap handling with clear Compliance escalation boundaries.
- Structured Slack handoffs, Jira acceptance criteria, case ownership, and customer updates.

## How I work a case

1. Confirm the flow, impact, identifiers, amount/asset, network or rail, and timestamp.
2. Compare the internal order or ledger with the relevant partner, bank, service notice, API response, or public chain state.
3. Separate verified facts from hypotheses and name the next action owner.
4. Prevent duplicate payments, credits, or API retries while the original attempt is unresolved.
5. Protect customer information; never ask for passwords, MFA codes, seed phrases, private keys, API secrets, or bank login credentials.
6. Send a clear status update with the next step and follow through to a verified resolution.

## Scope and honesty

All people, organizations, balances, references, dates, and cases are fictional. These examples are based on common public fintech and digital-asset support patterns and do not describe any employer’s internal procedures. Slack and Jira items are simulations; this repository does not connect to live systems or claim a deployed integration. The work demonstrates operations documentation and technical issue triage, not software engineering, trading authority, custody, or Compliance decision authority. Exact product rules, eligibility, fees, cutoffs, and timelines vary; follow the current approved sources in any real role.
