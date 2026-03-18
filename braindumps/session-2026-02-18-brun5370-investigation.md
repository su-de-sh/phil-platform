---
type: "session-log"
date: "2026-02-18"
created: "2026-02-18 19:24"
domain: "phil"
tickets: ["BRUN-5370"]
tags: ["#session", "#pricing", "#pspec", "#partner-pharmacy", "#coupon", "#govt-insurance"]
---

# Session: BRUN-5370 — Coupon Attached to Govt Insurance Investigation

## What We Did
- Investigated BRUN-5370: PP processed coupon with govt insurance on Sprout_Addyi order 9028-6181-8691
- Traced the full `partnerFinalValidation` flow from PP form submission through cohort matching
- Analyzed the Sprout anchor deck to understand correct govt insurance flow
- Understood how `PPFailedCheck` mechanism works as a hard-stop validation
- Wrote concise Jira investigation comment with proposed fix

## Key Findings

### The Bug
- Routing instruction was correct: told PP to change to OOP before applying coupon
- PP ignored it, submitted with paymentOption=Insurance + coupon + not covered
- System matched to commercial cohort `sprout_addyi.commercial.uncovered.coupon` (OCC:3)
- No validation blocked this — govt insurance order slipped into a commercial cohort

### How partnerFinalValidation Works
1. PP submits claim form → saved to `rx.CurrentOrder.PartnerClaim`
2. `pharmacy_claim_facts.go` builds `is_pp_*` facts from PP-submitted data (not actual Rx insurance)
3. Facts matched against `partnerFinalValidation` expressions in pricing config
4. First matching cohort's OCC and values auto-applied to the claim

### How PPFailedCheck Works
- `paCheck` and `patientStateCheck` are template expressions on pricing config cohorts
- `validatePPFormFieldChecks()` in `pricing_service.go` evaluates them against Rx facts
- If expression returns false → fail message set on `PPFailedCheck` (runtime field, `json:"-" bson:"-"`)
- `populateClaimValidationMessage()` in `rx_claim.go` reads it and triggers hard stop with `IsCheckError = true`

### The Gap
- `partnerFinalValidation` expressions only use `is_pp_*` facts (form data), never `government_insurance` (actual Rx data)
- `validateCouponCoverage()` only blocks coupon+govt for Duchesnay, not Sprout

## Proposed Fix
Add check in `ValidateInsuranceClaim()` (`ppdash_claim_processing.go`): if Rx has govt insurance + PP submitted coupon applied + payment is not OOP → return validation error.

## Key Files
- `capi/app/ppdash/internal/ppdash_claim_processing.go` — ValidateInsuranceClaim, validateCouponCoverage
- `capi/service/rxprocess/internal/rx_claim.go` — populateClaimValidationMessage, PPFailedCheck handling
- `capi/plib/pricing/internal/pricing_service.go` — validatePPFormFieldChecks
- `capi/plib/service/claim/pharmacy_claim_facts.go` — is_pp_* fact functions
- `capi/pspec/fact/pricing_facts.go` — pricing fact registry
- `capi/templates/config-templates/pricing/program/sprout_addyi-pricing.json` — pricing config rules

## Update — 2026-02-19: Implementation

### Continued Session
- Chose Option B (code-level guardrail) — simpler, fewer files, direct
- Implemented `validateGovtInsuranceCoupon()` in `ppdash_claim_processing.go`
- Function checks: `IsGovtSponsored == Yes` + `CouponCoverage == CouponApplied` → blocks with message
- Added after existing `validateCouponCoverage()` call so Duchesnay check takes priority
- Removed unused `rx` param after review
- Build passes cleanly
- Generated PR description

### Key Insight During Implementation
- `ValidateInsuranceClaim()` is only called on the Insurance payment path (hardcodes `PPPaymentOptionInsurance`)
- If PP correctly changes to OOP, claim routes through `ValidateCashClaim()` instead
- So the check only needs: govt + coupon → block. Payment=Insurance is implicit.

## Files Modified
- `capi/app/ppdash/internal/ppdash_claim_processing.go` — added `validateGovtInsuranceCoupon()` and call site in `ValidateInsuranceClaim()`

## Open Questions / Next Steps
- PR review and testing
- Consider if this should apply to all programs or needs program-specific gating
- Post investigation comment to Jira
