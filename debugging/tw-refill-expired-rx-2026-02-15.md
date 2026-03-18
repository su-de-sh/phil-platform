---
type: "debugging-note"
date: "2026-02-15"
created: "2026-02-15"
ticket: "BRUN-5368"
tags: ["#debugging", "#thrifty-white", "#refill", "#expired-rx"]
---

# Debugging: TW Refill Rejects Annual Renewals as Expired

## Symptom
Orders stuck — TW returns "Expired" error callback for refill requests on prescriptions that have been renewed (new Rx written).

## Investigation Path
1. Checked Jira — 6 orders affected, all refills
2. Traced happy path: Routing → BestRx → Fill & Ship POST → Callbacks (Accept → DataEntry → Batched → Filled → Shipped)
3. Compared `TransferAndFillRequest` vs `RefillRequest` structs — confirmed date gap
4. Analyzed `hasSendNewTransferValidationErrorCallback` — reactive only, queries callback log for past errors
5. Confirmed no automatic recovery from "Pharmacy API Failed" status

## Root Cause
`RefillRequest` struct has no `DateWritten` or `ExpirationDate`. When a patient's Rx is renewed (annual), the BestRx log has the new dates, but `shouldProcessRefillRequest()` doesn't compare dates — it only checks `RefillsRemaining > 0` and whether a past error callback exists.

## Key Code Locations

### The Bug (shouldProcessRefillRequest)
```
thriftywhite_transfer_and_fill.go:582-597
```
- Gets BestRx log, checks for past error callbacks, checks RefillsRemaining
- Missing: proactive comparison of BestRx DateWritten vs last TransferAndFill WrittenDate

### Evidence (struct comparison)
```
TransferAndFillRequest (line 87): has Prescription.ExpirationDate + PrescriptionTransfer.WrittenDate
RefillRequest (thritywhite_refill_request.go:36): NO prescription dates at all
```

### Reactive Check (insufficient)
```
thriftywhite_util.go:378-389 → hasSendNewTransferValidationError()
```
- Queries `thriftyWhiteWebhookCallbackLog` for "Expired"/"Out of Refills" errors
- Only works AFTER TW has already rejected — takes one failed cycle

## Fix
Add proactive date comparison in `shouldProcessRefillRequest()` using existing `FindTransferAndFillByRxID()` — compare dates before sending refill, force new Transfer & Fill if Rx was rewritten.

## Takeaway
When a partner pharmacy integration has separate request types for initial vs subsequent orders, always verify that state-dependent validations (dates, refill counts) are checked proactively on the Phil side, not just reactively after partner rejection.
