---
type: "learning"
date: "2026-03-05"
created: "2026-03-05 12:00"
domain: "phil"
tags: ["#learning", "#refill", "#partner-pharmacy", "#refill-auth", "#prescription-lifecycle"]
---

# Refill Flow, PP Notification & Refill Authorization

## Refill Lifecycle Overview

```
Rx has refills remaining:
  TriggerRefillsDue job → StartRefillProcessingStage
    → TriggerRefill() → createAndAssignNewOrder(FillType=ReFill, copies PP)
    → RefillTriggered event
    → RunInsurance → Payment → StockCheck → Fill&Ship
    (NO PhilRx Transfer — script already at PP)

Rx has 0 refills:
  TriggerRefillAuthorization → fax/eRx to MD
    → MD responds → refillsAuthorized() updates SAME Rx
    → RefillAuthCompleted event
    → StartRefillProcessingStage (if refill date in past)
```

## How PPs Learn About Refills

| PP Type | Mechanism |
|---------|-----------|
| Standard API (Sterling, Carepoint, etc.) | `RefillTriggered` → `RunInsuranceRequest` task → automated HTTP pipeline |
| TruePill | `DashboardPhilRxTransfer*` events → Direct Transfer + Fill Request APIs |
| ThriftyWhite | `RefillTriggered` → `ThriftyWhiteRunInsurance` → explicit `RefillRequest` with `status: "refill_request"` |
| Non-API PPs | No automated tasks — ops-driven BestRx transfer/fax, PP Dashboard for status |

## Refill Auth — Same Rx, Not New

All MD response paths update the existing prescription:
- `rx.RefillsRemaining = totalFills`
- `rx.OriginalFills = totalFills`
- `rx.FillsCompleted = 0`

**Exception**: "special duplicate" — new Rx created when existing Rx still has refills AND is not expired AND is not `NO_REFILL_AUTHORIZATION` (prevents merging onto active Rx).

## Key Gotchas

1. **Refills skip PhilRx Transfer** — `createAndAssignNewOrder()` copies PP from previous order and goes straight to `RefillTriggered`, no `MarkPendingTransferFromPhilRx()`
2. **Non-API PPs get nothing automated** — `StandardTaskHandler` returns early if `!IsStandardAPIEnabled(rx)`
3. **ThriftyWhite has distinct refill payload** — `shouldSendRefillRequest()` decides between `ProcessFillAndShipRefillRequest` (refill) vs `ProcessFillAndShipFillRequest` (first fill)
4. **Refill auth ≠ new Rx** — common misconception; Phil updates in-place except for the special duplicate edge case

## Key Files
| File | Role |
|------|------|
| `app/job/rxworkflow/trigger_refills_due_today.go` | Daily refill trigger job |
| `service/rxprocess/internal/rx_refill.go` | `TriggerRefill()`, `refillsAuthorized()`, `createAndAssignNewOrder()` |
| `service/partner/partner_api.go` | API vs non-API branching for all PP triggers |
| `service/partner/internal/standard/standard_task_handler.go` | `RefillTriggered` → task queuing (gated on `IsStandardAPIEnabled`) |
| `service/rxprocess/internal/rx_reconciliation.go` | Refill auth reconciliation + special duplicate logic |
| `app/mddash/mddash_rx_actions.go` | MD fax/dashboard refill auth |
| `plib/feature/persistent_feature_flag.go:460` | `IsStandardAPIEnabled()` — NPI-based feature flag |
