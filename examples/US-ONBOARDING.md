# Fictional U.S. business onboarding case

> Portfolio simulation. All names, people, IDs, addresses, and amounts are invented. This is not a real customer file or a jurisdictional checklist.

## Scenario

A U.S.-based mid-market company requests access to digital-asset settlement and vendor payments. The profile lists a registered office in one state and day-to-day operations in another. The initial application names two owners but does not establish the full ownership chain. The business description is broad, funding source is blank, and expected activity is not supported by an invoice or operating evidence. The case is paused for clarification; no approval or product access is implied.

## My review approach

1. Confirm entity name, formation jurisdiction, entity type, registered and operating addresses, authorized contact, and requested product flow.
2. Map direct and indirect ownership/control to the current regional checklist; note unresolved ownership rather than infer it.
3. Ask for the minimum specific, current evidence through the approved secure channel: formation/registration record, applicable tax identifier, ownership/control information, business activity, source-of-funds context, expected volumes, and relevant invoice or operating evidence.
4. Compare submitted details for consistency, completeness, legibility, and expiry. Keep sensitive documents out of chat and ticket comments.
5. Route eligibility, ownership ambiguity, third-party funding, or unusual activity to authorized Compliance. Keep the case pending until that reviewer records a decision.
6. After approval is recorded, route any product-access mismatch to Operations with the account reference and timestamp.

## Example targeted customer request

“Thanks for submitting your business profile. I’m reviewing the information needed to complete the account assessment. Could you upload the current ownership/control details showing the individuals who ultimately own or control the entity, a short description of the business activity and expected payment use, and one recent document that supports the activity or source of funds? Please use the secure upload link in your account. You can redact unrelated information. I’ll keep the request open while the relevant reviewer checks the materials and will update you when the status changes.”

## Simulated Slack handoff

**#kyb-ops | case KYB-204 (fictional)**  
**Summary:** U.S. business application incomplete; entity details received, ownership chain and business-purpose evidence unresolved.  
**Verified:** Application lists registered and operating addresses; two direct owners named. No complete indirect ownership map or source-of-funds evidence on file.  
**Customer impact:** Account assessment paused; no access decision communicated.  
**Action taken:** Requested only the missing items through secure upload; case remains pending.  
**Ask:** Compliance reviewer to confirm exact outstanding items under current regional policy.  
**Owner / next update:** KYB queue; provide customer update after reviewer response.

## Simulated Jira issue

**KYB-204 — Confirm missing ownership and activity evidence**  
**Type:** Operations review  
**Priority:** Normal, unless the customer’s documented deadline changes urgency  
**Environment:** Production onboarding queue  
**Observed:** Submitted profile does not establish full ownership/control and contains no supporting business-purpose/source-of-funds evidence.  
**Expected:** Required evidence is collected and reviewed under current regional procedures before status changes.  
**Acceptance criteria:** Missing items are documented; secure request is sent; reviewer decision is recorded; customer is updated; audit trail contains no unnecessary sensitive data.

## What this demonstrates

Structured KYB intake, evidence-gap analysis, customer-friendly document requests, secure handling, clear Compliance escalation, case ownership, and a decision trail without promising approval.

## Metrics

No performance or approval metric is claimed in this fictional exercise.
