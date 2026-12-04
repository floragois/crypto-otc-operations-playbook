# Customer macros: Crypto, Web3 & OTC

Ready-to-adapt English customer replies. Replace bracketed fields only with verified information from approved systems. Do not expose internal-only notes to customers. Every example is synthetic and generic; apply the current product policy and communication standards.

## Safe-use rules

- Verify identity and use only approved channels before discussing account details.
- Never ask for passwords, MFA codes, seed phrases, private keys, API secrets, or full bank credentials.
- State what is confirmed, what is still being checked, the team that owns the next step, and when the next update will arrive.
- Do not promise recovery, price, execution, or a settlement time that has not been confirmed.
- If there may be unauthorized activity, stop routine handling and follow the security incident process.

## Account access

### 1. Password reset

> Hi [Name], I can help with account access. Please use **Forgot password** on the official sign-in page and follow the message sent to your verified email. Check your spam folder and confirm you entered the email linked to your account. If the reset link does not arrive or you still cannot sign in, reply here and I’ll review the next step. For your security, never share your password, verification code, recovery phrase, or private keys.

### 2. Lost access to MFA

> Hi [Name], I understand you no longer have access to your verification method. Please start the recovery flow from the official sign-in page or contact us through the verified support channel so we can guide you through the identity checks. Some account actions may be temporarily restricted while security verifies the change. I’ll confirm the current status and next step; please do not send me any one-time codes.

## Crypto deposits and withdrawals

### 3. Deposit is still awaiting network confirmations

> Hi [Name], I checked the transaction you shared. The blockchain currently shows [status] with [confirmation count] confirmations, while this account requires [required count] before crediting. The deposit is not marked complete yet. I’ll keep tracking the status and update you once it changes. Please avoid sending the same amount again while this transaction is pending.

### 4. Deposit confirmed on-chain but not visible in the account

> Hi [Name], the transaction hash [TxID] shows [confirmed status] on [network]. I’m sending the details to our deposit operations team to reconcile the blockchain transaction with the account ledger. The review is in progress, and I’ll update you by [next update time]. I can’t promise recovery or a completion time until the review is finished.

### 5. Asset or network may not match

> Hi [Name], I’m reviewing the transfer against the deposit instructions for [asset] on [network]. The selected network appears to differ from [supported network shown in the account instructions]. Transfers on an unsupported network may not be recoverable. I’ve asked the appropriate team to confirm whether any approved review path applies. Please don’t send additional funds until we clarify the status.

### 6. Memo or tag is missing

> Hi [Name], this transfer may require a memo or tag to identify the receiving account. I’m checking the transaction hash [TxID] and the receiving instructions with our operations team. A missing memo can delay crediting and recovery is not guaranteed. Please send any requested evidence only through [approved secure channel], and do not share wallet secrets.

### 7. Withdrawal request has not been broadcast

> Hi [Name], your withdrawal request [withdrawal ID] is currently showing as [verified status] and does not yet have a blockchain transaction hash. I’m checking the current processing step and whether any action is needed from you. I’ll update you by [next update time]. Please do not submit a duplicate withdrawal request while this one is open.

### 8. Withdrawal has a blockchain transaction hash

> Hi [Name], the withdrawal has been broadcast as transaction [TxID] on [network]. The latest blockchain status is [status] with [confirmation count] confirmations. Once a transaction is broadcast, it may not be reversible. Please confirm that the receiving wallet uses the same network and check the destination address in your transaction record.

### 9. Funds sent to an external wallet by mistake

> Hi [Name], I’m sorry this happened. I can help verify the transaction status and destination details. The transaction hash is [TxID]. If it is confirmed on-chain and was sent to an external wallet, the transfer is generally irreversible and the recipient controls that address. We can check whether there is an account-side issue, but I can’t promise the funds can be recovered. Never share your recovery phrase or private key with anyone offering to retrieve them.

### 10. DeFi bridge transfer is delayed

> Hi [Name], I checked the bridge status for [TxID]. It currently shows [status] on the [source network] to [destination network] route. Some routes require additional processing after the source-chain transaction confirms. Please do not submit the transfer again. I’ll monitor the available status and update you by [next update time].

## Fiat rails and OTC

### 11. Bank transfer is still processing

> Hi [Name], I’m checking the bank transfer using reference [reference] for [amount and currency]. The status currently available to us is [verified status]. Bank and payment-partner processing can take additional time, especially outside business days or after a cutoff. I’ll follow up with the payments team and update you by [next update time]. Please do not send a second payment unless we confirm the first one was returned or cancelled.

### 12. Partner received funds; account credit is pending

> Hi [Name], our current records show that the payment partner received [amount and currency] on [date/time], but the account balance has not updated yet. I’ve escalated the reconciliation to payments operations with reference [reference]. I’ll keep ownership of the customer update and contact you by [next update time].

### 13. OTC quote expired

> Hi [Name], the quote for [pair and size] expired at [time] before I could confirm an accepted trade in the system. I can’t apply the expired price retroactively. I’ve asked the authorized OTC desk for a fresh quote, which will be subject to its current validity window and your confirmation.

### 14. OTC trade executed; settlement is being traced

> Hi [Name], trade [trade ID] is recorded as executed. I’m reconciling the [fiat/crypto] settlement leg with [reference or TxID] and have asked the appropriate operations team to trace it. Please don’t resend funds or change settlement instructions while this review is open. I’ll update you by [next update time].

### 15. KYB document needs a clearer copy

> Hi [Name], we’re continuing the business onboarding review. The [document type] needs a clearer or current copy because [specific non-sensitive reason, such as the text is unreadable or the document is expired]. Please upload it using [approved secure upload channel]. The review team will continue once the file is received; I can’t guarantee approval or timing.

## API and incident updates

### 16. Webhook is delayed or duplicated

> Hi [Name], I’m checking event [event ID] against the transaction status for [request ID]. The latest account status is [verified status]. Please avoid retrying any action that could move funds until we confirm whether the original request completed. I’ve shared the request details with our technical operations team and will update you by [next update time].

### 17. Investigation update

> Hi [Name], I’m still working with [team] to verify [specific check]. So far, we confirmed [fact] and are waiting on [dependency]. I’ll send another update by [time/date], even if the review is still in progress.

### 18. Case resolved

> Hi [Name], the review is complete. We confirmed [resolution] at [date/time]. You can verify the result in [safe account location]. If the issue returns, reply with case [case ID] so we can continue from this investigation.

## Internal note

These templates are communication examples, not a substitute for an incident runbook, product-specific help article, regional compliance requirement, or authorized trading/settlement instruction. Keep the decision path in [operational workflows](../processes/README.md) and the knowledge-base index in [wiki](../wiki/README.md).
