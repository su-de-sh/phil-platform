---
type: "debugging-note"
created: "2026-02-17"
domain: "phil"
tags: ["#debugging", "#payment-approval", "#capi", "#phil-me", "#error-tracing"]
---

# Payment Approval Error Tracing Methodology

## How to Diagnose Payment Approval Errors

### 1. Frontend — Determine the error path
The `submitForm()` in `PaymentPage/index.jsx` has two error paths:
- **Structured errors** (lines 306-321): CAPI returned `{ hasErrors: true, sectionErrors: {...} }` — shows field-level errors in delivery/payment/signature sections
- **Catch block** (lines 327-331): API call threw — shows generic "An error occurred" under signature section

If the generic error shows AND the signature section is active, check whether it's actually the catch block or the structured path returning `DEFAULT_ERROR` in the signature section — they look identical to the user.

### 2. Network tab — Check the HTTP response
- **200 + small body (< 200B)**: Structured error response from CAPI — the error was handled
- **200 + large body (> 500B)**: Success with confirmation data
- **500 + no JSON**: Go panic — check for nil pointer dereference
- **Network error / timeout**: Infrastructure issue

### 3. Rx Events — Narrow the failure step
The `ApprovePaymentForRx` flow fires events in sequence:
1. Address saved → delivery events
2. Payment processed → Stripe/payment events
3. Preferences saved → refill events
4. Consent signed → `Patient_Consent_Signed`
5. Confirmation built → redirect to confirmation page

The last successful event tells you which step failed next.

### 4. Request ID — Find the exact error
The `x-request-id` header (visible in network tab) can be used to search Grafana/DataDog for the exact error log on the CAPI side.

## Payment Approval Error Map
Backend errors map to display messages via `ErrorDisplayMap` in `me_payment_approval_validation.go`. Errors NOT in this map default to `DEFAULT_ERROR` ("An error occurred. Please try again later.").

## Key gotcha
`ApprovePaymentForRx` processes steps sequentially but does NOT rollback on failure. If payment is processed (step 3) but consent fails (step 4), the patient is charged but the order doesn't advance. This needs manual intervention.
