# Customer macros: Crypto, Web3 & OTC

Copy-ready customer replies for common situations. Every case is fictional. Replace bracketed fields only with verified information from approved systems, and follow the current product policy.

## Safety rules

Never ask for passwords, MFA codes, recovery phrases, private keys, API secrets, or bank login credentials. Keep sensitive documents in the approved secure channel. State confirmed facts, current owner, next step, and next update. Never promise an unsupported recovery, price, trade, or processing time.

## Account access

### Password reset
> Hi [Name], please use **Forgot password** on the official sign-in page and follow the message sent to your verified email. Check your spam folder and confirm you entered the email linked to your account. If you still cannot sign in, reply here and I’ll review the next step. Please never share a verification code or password.

### Lost access to MFA
> Hi [Name], I understand you no longer have access to your verification method. Please start the recovery flow from the official sign-in page or contact us through the verified support channel. We’ll guide you through the required identity checks. Some account actions may be restricted while security reviews the change; I’ll confirm the current status. Please do not send one-time codes.

## Crypto transfers

### Deposit awaiting confirmations
> Hi [Name], the blockchain currently shows [status] with [confirmation count] confirmations. This account requires [required count] before crediting, so the deposit is not marked complete yet. I’ll keep tracking the status and update you when it changes. Please avoid sending the same amount again while this transfer is pending.

### Confirmed deposit missing from account
> Hi [Name], transaction [TxID] shows [status] on [network]. I’ve sent the details to our deposit operations team to reconcile the chain record with the account ledger. I’ll update you by [time/date]. I can’t promise recovery or a completion time until the review is finished.

### Possible wrong network or asset
> Hi [Name], I’m comparing the transfer details with the deposit instructions for [asset] on [network]. The selected network appears to differ from [supported network in the account instructions]. Transfers using an unsupported network may not be recoverable. I’ve asked the appropriate team whether an approved review path applies. Please don’t send more funds until we clarify this transfer.

### Missing memo or tag
> Hi [Name], this transfer may require a memo or tag to identify the receiving account. I’m checking transaction [TxID] and the receiving instructions with our operations team. A missing memo can delay crediting, and recovery is not guaranteed. Please share requested documents only through [secure upload channel].

### Withdrawal pending, no transaction hash
> Hi [Name], withdrawal [withdrawal ID] is currently showing as [verified status] and does not yet have a blockchain transaction hash. I’m checking the current processing step and whether anything is needed from you. I’ll update you by [time/date]. Please don’t submit a duplicate withdrawal while this one is open.

### Confirmed withdrawal to external address
> Hi [Name], transaction [TxID] was broadcast on [network] and now shows [status]. Once broadcast, a blockchain transfer may not be reversible. Please verify the destination address and confirm that the receiving wallet supports the same network. We can check for a platform-side issue, but cannot guarantee recovery.

### DeFi bridge is delayed
> Hi [Name], the bridge status for [TxID] currently shows [status] from [source network] to [destination network]. Some routes require processing after the source-chain transaction confirms. Please do not submit the transfer again. I’ll monitor the available status and update you by [time/date].

## Fiat and OTC

### Bank transfer in progress
> Hi [Name], I’m checking bank reference [reference] for [amount/currency]. The status available to us is [verified status]. Bank and payment-partner processing can take additional time, including outside business days or after a cutoff. I’ll follow up with Payments Operations and update you by [time/date]. Please don’t send a second payment while we trace this one.

### Partner received funds, account credit pending
> Hi [Name], our current records show that the payment partner received [amount/currency] on [date/time], but your account balance has not updated. I’ve escalated the reconciliation with reference [reference]. I’ll keep ownership of the update and contact you by [time/date].

### OTC quote expired
> Hi [Name], the quote for [pair/size] expired at [time] before an accepted trade was recorded. I can’t apply the expired price retroactively. I’ve asked the authorized OTC desk for a fresh quote, subject to its current validity window and your confirmation.

### OTC settlement is being traced
> Hi [Name], trade [trade ID] is recorded as executed. I’m tracing the [fiat/crypto] settlement leg with [bank reference or TxID] and have asked the appropriate operations team to review it. Please don’t resend funds or change settlement instructions while this review is open. I’ll update you by [time/date].

### KYB item needs a clearer copy
> Hi [Name], the business onboarding review is in progress. The [document type] needs a clearer or current copy because [specific reason]. Please upload it through [secure channel]. The review team will continue once received; I can’t guarantee approval or timing.

## API and incident updates

### Webhook delayed or duplicated
> Hi [Name], I’m checking event [event ID] against transaction [request ID]. The latest account status is [verified status]. Please avoid retrying an action that could move funds until we confirm whether the original request completed. I’ve shared the details with Technical Operations and will update you by [time/date].

### Investigation update
> Hi [Name], I’m working with [team] to verify [specific check]. We confirmed [fact] and are waiting on [dependency]. I’ll send another update by [time/date], even if the review is still in progress.

### Case resolved
> Hi [Name], the review is complete. We confirmed [resolution] at [date/time]. You can verify the result in [safe account location]. If the issue returns, reply with case [case ID] so we can continue from this investigation.

Internal decision steps are in [operational workflows](../processes/WORKFLOWS.md); Slack/Jira examples and templates are linked from the root README.
