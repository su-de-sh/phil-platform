---
tags: [phil, pv-rules, price-verification, reference]
created: 2026-02-19
---

# Price Verification Rules Reference

Full dump of the `priceVerificationValidations` Google Sheet as of 2026-02-19.

> **Note:** Rules are loaded from Google Sheets → saved to MongoDB (`priceVerificationValidationConfiguration`) → loaded into memory at CAPI startup. Evaluated by `EvaluateValidationRules()` in `capi/service/rxprocess/internal/price_verification_validation.go`.

## Rule Schema

| Column | Description |
|--------|-------------|
| RuleID | Unique identifier |
| Program | Program name (e.g. `Sun_Cequa`, `Standard`) |
| NDC | Optional NDC filter |
| Validation Rule with Facts | Go template fact expression |
| Fields to Flag for Error | UI fields to highlight |
| Error Message | Message shown to ops tech |
| Enforce PV | Y = hardstop in PV queue |
| Enforce PA | Y = hardstop in PA queue |
| Enforce Appeal | Y = hardstop in Appeal queue |
| Enforce Run Insurance | Y = hardstop in Run Insurance queue |
| Enforce TE | Y = hardstop in TE queue |
| Script Validation | Y = fires at ingest |
| Enforce Skip PV | Y = skips PV entirely when condition matches |

---

## Sun_Cequa Rules

### PV Validation Rules

| RuleID | Check Condition | Error Message | Enforce PV |
|--------|----------------|---------------|-----------|
| sun.priceverification.validation.1 | `{{ and .commercial_insurance .insurance_covered .coverage_coupon_applied (eq .days_of_supply 30) (gt .secondary_reimbursement 250.10) }}` | Please re-run as OCC8: coupon reimbursement for 30 days cannot be over $250.10. | Y |
| sun.priceverification.validation.2 | `{{ and .commercial_insurance .insurance_covered .coverage_coupon_applied (eq .days_of_supply 90) (gt .secondary_reimbursement 750.10) }}` | Please re-run as OCC8: coupon reimbursement for 90 days cannot be over $750.10. | Y |
| sun.priceverification.validation.3 | `{{ and .coverage_coupon_applied (not .coupon_enrolled) }}` | Coupon applied but patient didn't enroll. Please move to Call Customer | N |
| sun.priceverification.validation.4 | `{{ and (not .insurance_covered) (gt .final_charge .pp_wac_pricef) }}` | Please re-run: Copay entered cannot greater than WAC | Y |
| sun.priceverification.validation.5 | `{{ and (or .pa_not_started_for_rx .pa_approved_for_rx .pa_not_required_for_rx) (not .insurance_covered) .pay_through_insurance (not .is_replacement_order) }}` | PA has not been started or was previously approved or marked as not required. | N |
| sun.priceverification.validation.6 | `{{ and .commercial_insurance (not .insurance_covered) (not .pa_approved_for_rx) .coverage_coupon_applied (and (eq .days_of_supply 30) (not (eq .final_charge 89.00))) }}` | Please re-run as OCC3 for 30 days of supply. Copay should be $89 | Y |
| sun.priceverification.validation.7 | `{{ or (and (eq .days_of_supply 30) (not (eq .medication_quantity 60.0))) (and (not (eq .days_of_supply 30)) (eq .medication_quantity 60.0)) (and (eq .days_of_supply 90) (not (eq .medication_quantity 180.0))) (and (not (eq .days_of_supply 90)) (eq .medication_quantity 180.0)) }}` | Days of Supply and Quantity are not standard | N |
| sun.priceverification.validation.8 | `{{ and .pay_through_cash (not (.has_insurance_on_file)) (not (eq .final_charge .pp_wac_pricef)) (not .is_replacement_order)}}` | Please re-run. Uninsured patients can only get WAC price | Y |
| sun.priceverification.validation.9 | `{{ and .government_insurance .waiver_accepted .pa_denied_for_rx .first_fill (or (and (eq .days_of_supply 30) (gt .final_charge 89.00)) (and (eq .days_of_supply 90) (gt .final_charge 267.00))) }}` | Gov't patient is eligible for cash offer and signed waiver | - |
| sun.priceverification.validation.10 | `{{ and .pay_through_cash .is_primary_govt_sponsored_insurance .waiver_accepted .priorauth.submitted_after_last_december (or .pa_denied_for_rx .pa_denied_for_rx_in_past) (or (and (eq .days_of_supply 30) (not (eq .final_charge 89.00))) (and (eq .days_of_supply 90) (not (eq .final_charge 267.00)))) (not .is_replacement_order) }}` | Please re-run for cash and ensure copay is $89 for 30 days or $267 for 90 days | Y |
| sun.priceverification.validation.11 | `{{ and (or (and .government_insurance (not .insurance_covered)) (and .pay_through_cash .is_primary_govt_sponsored_insurance)) (not .pa_denied_for_rx) (not (eq .final_charge .pp_wac_pricef)) (not .is_replacement_order)}}` | Please re-run for WAC. Gov't uncovered patient is not eligible for cash if PA is not denied | Y |
| sun.priceverification.validation.12 | `{{ and .commercial_insurance .insurance_covered .coupon_enrolled (not (.coverage_coupon_applied)) (gt .final_charge 0.00) }}` | Please re-run as OCC8 and apply coupon. | Y |
| sun.priceverification.validation.13 | `{{ and .is_rx_eligible_for_appeal .is_primary_government_insurance .insurance_covered (not .standard_appeal_approved_earlier) (or (and (eq .days_of_supply 30) (gt .final_charge 89.00)) (and (eq .days_of_supply 90) (gt .final_charge 267.00))) (not .tier_exception_appeal_submitted) (not .claim_not_eligible_for_TE) (or .humana_bin .tier_exception_caremark_bin)}}` | Tier Exception has not been started for government patient yet. Please start TE. | - (Enforce TE: Y) |
| sun.priceverification.validation.14 | `{{ and .commercial_insurance (not .insurance_covered) (not .pa_approved_for_rx) .coverage_coupon_applied (not (eq .days_of_supply 30)) }}` | Please re-run OCC3 for 30 days of supply using coupon. | Y |
| sun.priceverification.validation.15 | `{{ and .commercial_insurance .coupon_enrolled (not .insurance_covered) (not (or (eq .pharmacy_name "Thrifty White Pharmacy") (eq .pharmacy_name "Bell Pharmacy") (eq .pharmacy_name "HealthPro Pharmacy") (eq .pharmacy_name "Lela Pharmacy") (eq .pharmacy_name "Postmeds") (eq .pharmacy_name "Carepoint Pharmacy")))}}` | OCC3 with coupon can only be used with Thrifty White, Bell, HealthPro, Lela, Carepoint, Postmeds. Please re-route | - |
| sun.priceverification.validation.16 | `{{ and (or (and .government_insurance (not .insurance_covered)) .pay_through_cash) (and (not (eq .days_of_supply 30)) (not (eq .days_of_supply 90))) (not .is_replacement_order) }}` | Days of supply must be 30 for uncovered or cash offers unless requested by patient. | Y |
| sun.priceverification.validation.17 | `{{ and .commercial_insurance (not .insurance_covered) (not .pa_approved_for_rx) .coverage_coupon_applied (eq .days_of_supply 30) (gt .final_charge 89.00) }}` | PP used uncovered coupon but did not get the $89 copay. Please re-route to another PP. | Y |
| **sun.priceverification.validation.18** | `{{ and .commercial_insurance .insurance_covered (eq .days_of_supply 90) (gt .final_charge 180.00) }}` | **Please re-run as OCC8 for 30 days of supply.** | **Y** |
| sun.priceverification.validation.19 | `{{ and (not .insurance_covered) (gt .primary_reimbursement 0.00) }}` | PP marked Insurance as uncovered but entered a Primary Reimbursement. | Y |
| sun.priceverification.validation.20 | `{{ and .insurance_covered (gt .primary_reimbursement (mulf .pp_wac_pricef 1.3)) }}` | Primary reimbursement is over 30% higher than WAC. | Y |
| sun.priceverification.validation.21 | `{{ and (gt .primary_reimbursement 0.00) (gt .secondary_reimbursement 0.00) (gt .pp_net_margin 250.00) }}` | The total reimbursements for this claim is much higher than WAC. | Y |
| sun.priceverification.validation.22 | `{{ and .government_insurance (not .insurance_covered) .waiver_accepted (eq .days_of_supply 90) (gt .final_charge 267.00) }}` | Please re-run with insurance only for 30 days of supply unless patient has explicitly requested for 90 days. | N |

### Skip PV Rules

| RuleID | Check Condition | Note |
|--------|----------------|------|
| PV_Skip_Cequa_Commercial_Covered | `{{and .has_one_active_insurance .commercial_insurance .insurance_covered .coverage_coupon_applied (eq .final_charge 0.0)}}` | Skip if covered + coupon applied + $0 copay |
| PV_Skip_Cequa_Commercial_Uncovered | `{{and .has_one_active_insurance .commercial_insurance (not .insurance_covered) (or .pa_denied_for_rx .pa_stopped_for_rx) .coverage_coupon_applied (eq .pp_medication_quantity 60.0) (eq .final_charge 89.0)}}` | Skip if uncovered + PA denied + coupon + $89 |
| PV_Skip_Cequa_Government_Uncovered | `{{and .has_one_active_insurance (not .insurance_covered) .is_primary_govt_sponsored_insurance .is_patient_major .waiver_accepted .priorauth.submitted_this_year .priorauth.denied_this_year (eq .pp_medication_quantity 60.0) (eq .final_charge 89.0)}}` | Skip if govt uncovered + waiver + PA denied this year + $89 |

### Ingest Validation Rules

| RuleID | Check Condition | Error Message |
|--------|----------------|---------------|
| Sun_Cequa.ingest.validation.missingInfo | `{{ne (modf .medication_quantity .package_size) 0.0}}` | Qty not multiple of package size |
| Sun_Cequa.ingest.validation.missingInfo.1 | `{{and (eq .medication_quantity 60.0) (ne .days_of_supply 30)}}` | For 60 qty, DOS must be 30 |
| Sun_Cequa.ingest.validation.missingInfo.2 | `{{and (eq .medication_quantity 180.0) (ne .days_of_supply 90)}}` | For 180 qty, DOS must be 90 |
| Sun_Cequa.ingest.validation.missingInfo.3 | `{{lt .patient_age 18}}` | Patient age outside approved range |
| Sun_Cequa.ingest.validation.missingInfo.4 | `{{and (ne .medication_quantity 60.0) (ne .medication_quantity 180.0)}}` | Qty not supported |

### Appeal Rules

| RuleID | Check Condition | Error Message |
|--------|----------------|---------------|
| sun_cequa.appeal.validation.1 | `{{and .is_rx_eligible_for_appeal .commercial_insurance (and .pa_denied_for_rx .insurance_not_covered) (not .appeal_started_for_rx)}}` | Appeal has not been started for this order |

### Run Insurance Rules

| RuleID | Check Condition | Error Message |
|--------|----------------|---------------|
| Sun_Cequa_pp_not_eligible_for_cash_offer | `{{and .is_pp_insurance_not_covered .is_pp_coupon_not_applied (not .sun_cequa.can_pharmacy_process_cash_offer) (eq .pp_copayf .sun_cequa.cash_offer_pricef)}}` | The pharmacy is not eligible to process cash offer orders for this NDC. |

---

## BRUN-5411 Bug Analysis

**Rule firing:** `sun.priceverification.validation.18`

**Current condition:**
```
{{ and .commercial_insurance .insurance_covered (eq .days_of_supply 90) (gt .final_charge 180.00) }}
```

**Why it fires for insurance-only patient:**
- Patient has commercial insurance ✅
- Insurance was covered (OCC0, $1805.76) ✅
- Rx is 90 DOS ✅
- Final charge > $180 ✅
- Missing check: patient is NOT coupon enrolled ← no guard in rule

**Root cause:** Rule assumes any Sun-Cequa commercial covered 90 DOS order with copay > $180 should switch to 30 DOS OCC8 (coupon billing). But this only applies to coupon-enrolled patients.

**Fix — update rule condition to add `.coupon_enrolled`:**
```
{{ and .commercial_insurance .insurance_covered (eq .days_of_supply 90) (gt .final_charge 180.00) .coupon_enrolled }}
```

---

## Standard Rules (selected)

| RuleID | Check Condition | Error Message | Enforce |
|--------|----------------|---------------|---------|
| Copay_Price_Equal_To_Previous_Order | `{{.is_pp_claim_match_prev_claim}}` | Price verification skipped (govt covered copay unchanged) | Skip PV |
| Skip_PV_For_Wholesale_Or_Non_Program_Drug | `{{and (not .is_wholesale_drug_for_pp) (not .is_program_marked)}}` | Skip for non-program/non-WWS drug | Skip PV |
| Skipped_PV_Replacement_Order | `{{.should_skip_review_replacement}}` | Skipped PV as order is a replacement | Skip PV |
| standard_medicare_payment_plan_equal | `{{and .is_pp_payment_option_government_ins .is_pp_insurance_covered (gt .pp_medicare_payment_plan_reimbursementf 0.0) (eq .pp_primary_reimbursementf .pp_medicare_payment_plan_reimbursementf)}}` | Please review the Insurance and MPPP amounts. | N |
| standard_medicare_payment_plan_reimbursement | `{{and .is_pp_payment_option_government_ins .is_pp_insurance_covered (gt .pp_medicare_payment_plan_reimbursementf 0.0) (ne .pp_copayf 0.0)}}` | Insurance and Medicare Payment Plan amounts must bring the patient copay to $0. | Y |
