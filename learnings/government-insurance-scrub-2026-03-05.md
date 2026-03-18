---
title: Government Insurance Scrub Flow
date: 2026-03-05
tags: [phil-platform, insurance, scrub, government, medicaid, medicare]
---

## Summary

Government insurance plans flow through the same Scrub & Route pipeline as commercial insurance. Key differences: multi-source detection, plan priority ranking, GovernmentInsuranceException routing, and patient waiver requirements.

## Detection — 5 Sources

File: `capi/plib/service/insurance/internal/insurance_government_detection_service.go`

Function: `VerifyAndUpdateIfGovInsurance(ctx, ins)` — resets all flags, runs detection in order, stores which source triggered.

| Priority | Source | Mechanism |
|---|---|---|
| 1 | GovtKeywordInBPG | Scans BIN/PCN/Group for MEDICAID, MEDICARE, TRICARE keywords |
| 2 | PhilRxInsuranceReference | Google Sheet maintained by ops |
| 3 | PxBpgBridgeFile | Px proprietary bridge file |
| 4 | PxApiLog | Historical Px API data |
| 5 | PxApi | Real-time Px API lookup |

Medicare always queried from Px regardless of detection source (`IsMedicareFromPX *bool`).

## Plan Priority (Multiple Insurances)

`InsuranceSwapPriorityBasedOnPlanTypeFromPx()`:
```
Commercial (1) > Medicare (2) > TRICARE (3) > Medicaid (4) > Unknown (5)
```

## pspec Fact

`capi/pspec/fact/cohort_facts.go` — `br.rx_order.insurance_type` returns "OOP" | "Government" | "Commercial" | ""

## Consequences of Government Detection

| Trigger | Effect | Location |
|---|---|---|
| GovernmentInsuranceException | Routes to alternative pharmacy | `plib/data/pp_routing.go` |
| Waiver required | Generates waiver enrollment URL | `pspec/action/standard_actions.go:222` |
| Medicare Advantage | handleMedicareAdvantageException() clears MA exception | Same file |
| Govt detected → corrected to commercial | Publishes GovernmentInsuranceUpdatedToCommercial event | Event bus |

## OCC Codes

Government plans get OCC0 ("00") — same as commercial. No special government OCC. Coupon claims use OCC3/OCC8 separately.

## Key Files

- `capi/plib/service/insurance/internal/insurance_government_detection_service.go` — Detection logic
- `capi/plib/service/insurance/rx_insurance/rx_insurance_service.go` — Scrub orchestration
- `capi/service/automation/scrub_and_route_agent.go` — Agent picking scrub cards
- `capi/app/ai/scrub_workflow.go` — AI verification skip logic
- `capi/plib/data/pp_routing.go` — GovernmentInsuranceException routing
- `capi/pspec/fact/cohort_facts.go` — Insurance type pspec fact
- `capi/pspec/action/standard_actions.go:222` — Waiver URL generation
- `capi/plib/service/insurance/internal/sheet/government_bpg_reference.go` — Google Sheet sync
