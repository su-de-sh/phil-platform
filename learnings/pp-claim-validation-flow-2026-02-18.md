---
type: "learning"
date: "2026-02-18"
created: "2026-02-18 19:24"
domain: "phil"
tags: ["#learning", "#pricing", "#partner-pharmacy", "#pspec", "#claim-validation"]
---

# PP Claim Validation Flow — How partnerFinalValidation & PPFailedCheck Work

## partnerFinalValidation Flow
1. PP submits claim form fields (insurance coverage, coupon, payment option, OCC, reimbursements)
2. Saved to `rx.CurrentOrder.PartnerClaim` as `PP*` fields
3. `pharmacy_claim_facts.go` exposes these as `is_pp_*` pspec facts
4. `SelectPricingConfigByMode(ctx, agentID, rx, PartnerFinalValidationMode)` matches against pricing config
5. First cohort where `selectionMode.partnerFinalValidation` expression evaluates true → matched
6. Matched cohort's OCC, prices, reimbursements auto-applied to claim

**Key insight:** `is_pp_*` facts come from PP-submitted data, NOT from actual Rx state. The system trusts what PP tells it.

## PPFailedCheck Mechanism
- Pricing config cohorts can define check fields: `paCheck`, `patientStateCheck` (+ their `*FailMessage`)
- These ARE evaluated against actual Rx facts (not PP form data)
- `validatePPFormFieldChecks()` in `pricing_service.go:439` runs each check
- If check expression returns false → fail message stored in `PPFailedCheck` (runtime field)
- `populateClaimValidationMessage()` in `rx_claim.go:805` triggers hard stop (`IsCheckError = true`)
- Feature flags gate each check type: `IsPatientPriceCheckTypeEnabled(checkType)`

## Adding a New Check Type
To add a new PPFailedCheck type (e.g. insurance type check):
1. Add fields to `data.PriceOption` struct (`pricing_config.go`)
2. Add to `checks` slice in `validatePPFormFieldChecks()` (`pricing_service.go`)
3. Add template expressions to pricing config JSON cohorts
4. Add feature flag for the new check type

## Important File Map
| File | Role |
|------|------|
| `plib/service/claim/pharmacy_claim_facts.go` | PP form data → pspec facts |
| `pspec/fact/pricing_facts.go` | Fact registry (maps names to functions) |
| `plib/pricing/internal/pricing_service.go` | Cohort matching + PPFailedCheck evaluation |
| `service/rxprocess/internal/rx_claim.go` | Claim validation messages + hard stops |
| `app/ppdash/internal/ppdash_claim_processing.go` | PP claim submission orchestration |
| `templates/config-templates/pricing/program/*-pricing.json` | Per-program pricing rules |
