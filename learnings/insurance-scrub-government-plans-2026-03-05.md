---
type: learning
date: 2026-03-05
created: 2026-03-05
domain: insurance
tags: [insurance, scrub, government, medicaid, medicare, tricare, detection]
---

# Insurance Scrub — Government Plans

## TL;DR

Government plans are not scrubbed differently. Detection happens on insurance create/update via 3 cascading sources: BPG keywords, governmentBPG MongoDB collection, PX (Postgres + live API). Once detected, pspec facts drive downstream differences in pricing, routing, waiver enrollment, and coupon eligibility.

## Detection Order (VerifyAndUpdateIfGovInsurance)

1. **BPG Keywords** — config: `govt.insurance.keywords`, case-insensitive substring match on provider/BIN/PCN/group
2. **PhilRx Reference** — MongoDB `governmentBPG` collection, exact BIN/PCN/Group
3. **PX** — cascades: `px_bpg_bridge` (Postgres) → `px_api_log` (Postgres) → live PX API (prod only)

## PX Classification

- `pop_desc`: "government", "medicaid", "medicare", "state assistance" → govt
- `pop_desc`: "commercial" → not govt
- `pop_desc`: "assistance program" + `payer_plan_detail`: "Other" → govt
- **Tricare** identified by `payer_entity`, NOT `pop_desc`

## Key Fields on Insurance Model

- `IsGovtSponsored` (Yes/No) — primary flag
- `PlanTypeFromPx` — PxCommercial, PxMedicare, PxTricare, PxMedicaid, PxUnknown
- `GovtDetectionSource` — which source set the flag
- `IsGovtInsuranceFromKeyword/PhilRxData/PxBpgBridgeFile/PxApiLog/PxApi` — per-source bools

## Detection Triggers

- Insurance create/update (rx_insurance_service.go)
- VPS eligibility (vps_verify_patient_eligibility_service.go)
- Signup funnel (me_signup_funnel_service.go)
- Phil-me/MD dashboard insurance save
- Insurance image extraction (OCR/LLM)

## VPS: Govt vs Commercial

- Commercial tried first via `CommHeaderKey`
- If none found AND patient is Medicare → `GetGovernmentInsurance` via `GovHeaderKey`
- Separate VPS endpoints

## Pspec Facts

| Fact | Scope |
|------|-------|
| `government_insurance` | Primary OR secondary (gotcha: BRUN-5353) |
| `is_primary_government_insurance` | Primary only |
| `is_tricare_insurance` | PlanTypeFromPx == PxTricare |
| `has_govt_insurance` | Any govt for manager |
| `has_valid_govt_insurance_on_file` | Valid non-expired govt |

## Gotchas

- `government_insurance` fact uses OR logic (primary OR secondary). BRUN-5353: Medicaid secondary caused incorrect coupon blocking. Use `is_primary_government_insurance` for coupon rules.
- Tricare uses `payer_entity` not `pop_desc` — different from all other govt types
- Insurance auto-ranking: Commercial > Medicare > Tricare > Medicaid

## Key Files

- `plib/data/insurance.go` — model
- `plib/service/insurance/internal/insurance_government_detection_service.go` — detection
- `plib/service/insurance/internal/px/px_service.go` — PX classification
- `plib/service/insurance/rx_insurance/rx_insurance_service.go` — FlagGovtInsurance
- `plib/service/insurance/internal/vps/vps_verify_patient_eligibility_service.go` — VPS
- `pspec/fact/standard_facts.go` — pspec facts
