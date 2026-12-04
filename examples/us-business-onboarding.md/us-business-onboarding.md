# Fictional case study: US business onboarding

> **Portfolio simulation.** The entity, people, dates, documents, and activity below are invented. This walkthrough uses common onboarding information categories to demonstrate case organization; it is not a real customer file, employer procedure, or compliance decision.

## Scenario

A fictional Texas LLC, **Juniper Coast Supply LLC**, applies for a business account that may support USD funding, digital-asset conversion, and payments to vendors. The company describes itself as a regional equipment distributor and estimates **$120,000 in monthly activity**. Those details are synthetic. The request mentions payments to suppliers in the U.S. and Latin America.

The application includes basic entity details and formation records. During a completeness check, the operator sees three open items:

1. The operating address differs from the registered address, but no operating-address evidence was attached.
2. The ownership chart lists one intermediate entity at 35%, but the ownership chain to natural persons is incomplete.
3. The source-of-funds field is blank, and the invoice sample does not clearly demonstrate current operating activity.

The website field is blank. That is a cue to check the current checklist for alternatives, not a reason to reject the application or assume the business is invalid.

## Goal and role boundary

The support/onboarding operator should make the application easy to review, ask for only the specific missing information, protect sensitive documents, and route policy questions to the authorized reviewer. The operator does not approve KYB, make a risk decision, set transaction limits, or promise a go-live date.

## Triage checklist

- Confirm that the case is linked to the intended entity profile and the contact is an authorized representative.
- Compare registered and operating addresses; record the mismatch and request acceptable evidence for the operating location only if the approved checklist requires it.
- Map each legal entity in the ownership chain to the natural persons and control persons identified in the applicable checklist. Do not infer beneficial ownership or control from a name alone.
- Ask for a concise explanation of the account purpose and expected vendor-payment flow, including source of funds, counterparties' general role, currencies, and expected activity. Do not request bank credentials or unnecessary personal data.
- Determine whether the invoice is unreadable, outdated, or simply not enough to establish operating activity. Request an appropriate alternative from the approved document list; do not tell the applicant what outcome it will produce.
- Check whether activity in the stated destinations/use case requires additional authorized review. Route the question to Compliance; do not make unsupported statements about geographic or product eligibility.
- Keep service activation or trading access aligned with the actual approved status in the system.

## Fictional activity timeline

| Step | Observation | Action | Owner |
| --- | --- | --- | --- |
| 1. Intake | Entity profile and initial formation document received | Create case EX-ONB-01; confirm representative and product request | Onboarding Support |
| 2. Completeness | Operating address differs; ownership chain and source-of-funds explanation are incomplete | Record each gap separately; no sensitive documents in chat | Onboarding Support |
| 3. Customer request | Three targeted items are needed for the authorized review | Send a clear request with secure upload instructions and a next check-in | Account owner |
| 4. Internal handoff | The use case includes cross-border vendor flows and an intermediate entity | Create a review task for Compliance with facts and open questions, not a recommendation | Onboarding / Compliance |
| 5. Follow-up | Applicant uploads revised address evidence, ownership chart, and a source-of-funds explanation | Confirm receipt and completeness; route to reviewer | Onboarding Support |
| 6. Decision / access | No outcome is assumed in this sample | Communicate only the status authorized for disclosure; verify product access after the system records its decision | Authorized reviewer / Operations |

## Customer update (example)

> Hi [Name], thanks for submitting the business application. I’m completing a document check and need a few items before I can send the file for review: (1) evidence for the operating address because it differs from the registered address, (2) an updated ownership chart that shows the ownership chain to the relevant individuals, and (3) a short explanation of the account purpose and expected source of funds for the vendor-payment activity. Please upload these through [approved secure portal]. I’ll confirm receipt and review the checklist again by [date/time]. This request does not indicate an approval or denial; the authorized review team will determine the outcome.

## Mock Slack handoff

**Channel:** #onboarding-ops-sim (fictional)

**Support:** EX-ONB-01 is a US business application for a stated supplier-payment use case. Open items: operating-address evidence, incomplete ownership chain, and source-of-funds explanation. Initial formation file is received. Sensitive documents remain in the secure portal; I did not attach them here. Can Compliance confirm the correct checklist owner for the cross-border use case?

**Compliance reviewer:** Please route the ownership chain and source-of-funds questions through the review queue. Support can request the missing items listed in the current checklist, but should not characterize the activity as approved or disallowed.

**Onboarding Support:** Understood. I’ll keep the case in information-request status, send the three-item request through the secure portal, and set a customer follow-up for [date/time]. I’ll update the Jira case when the files arrive.

**Operations:** After the reviewer records the outcome, I can verify whether the requested business features are enabled. Please include the account reference and timestamp if access still differs from the recorded status.

## Mock Jira issue

**Issue:** ONB-204 — Complete missing information for a fictional US entity application  
**Type:** Onboarding task  
**Status:** Waiting for customer information  
**Priority rationale:** Standard follow-up; no confirmed time-critical payment is in flight. Reassess urgency if a real operational impact is documented.  
**Assignee:** Onboarding Support  
**Review partner:** Compliance (decision owner)  

**Description**

- **Customer impact:** The applicant cannot complete the requested onboarding flow while required information is under review.
- **Known facts:** US LLC profile; supplier-payment use case; initial formation document received; operating-address mismatch; intermediate ownership chain incomplete; source-of-funds explanation missing.
- **Unknowns:** Whether additional information is required; whether the described activity is eligible; final review outcome and timing.
- **Action:** Request the three open items through the approved secure portal. Do not post identity or financial documents to Slack/Jira.
- **Acceptance criteria:** Each requested item is logged as received or outstanding; the applicable reviewer records the decision in the approved system; customer receives an accurate status update; product access is checked against the recorded status.
- **Dependencies:** Applicant response; authorized Compliance review; Operations access check if needed.

## What this demonstrates

- Turning a broad onboarding form into a precise gap list.
- Distinguishing customer support work from compliance decision-making.
- Using Slack for concise coordination and Jira for durable ownership, status, and acceptance criteria.
- Keeping documents in secure systems while using redacted case references in collaboration tools.
- Giving the applicant a clear next step without implying approval, rejection, or a guaranteed timeline.

Related: [Operations Wiki](../wiki/README.md) · [Onboarding workflow](../processes/README.md) · [Customer macros](../macros/README.md).
