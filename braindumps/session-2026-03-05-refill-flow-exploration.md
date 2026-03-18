---
type: "session-log"
date: "2026-03-05"
created: "2026-03-05 12:00"
domain: "phil"
tickets: []
tags: ["#session", "#refill", "#partner-pharmacy", "#refill-auth", "#architecture"]
---

# Session: Refill Flow & Partner Pharmacy Notification Deep Dive

## What We Did
- Traced the complete refill flow from trigger to PP notification
- Explored how API vs non-API PPs receive refill information
- Clarified the refill pipeline stages (no PhilRx Transfer for refills)
- Investigated the refill authorization flow when refills run out

## Key Findings

### Refill Flow (API PPs)
- `TriggerRefillsDue` job runs daily → `FindRxsDueForRefillInRange()`
- `TriggerRefill()` → `createAndAssignNewOrder()` creates order with `FillType=ReFill`
- PP is **inherited** from previous order — no re-routing
- `RefillTriggered` event → `StandardTaskHandler` queues `RunInsuranceRequest`
- Pipeline: Run Insurance → Payment Approval → Stock Check → Fill & Ship
- **No PhilRx Transfer step** — script is already at the PP

### Non-API PPs
- `IsStandardAPIEnabled(rx)` checks NPI against `feature.standard.api.pp.enabled`
- For non-API PPs, all automated triggers in `partner_api.go` return `nil`
- Scripts reach non-API PPs via BestRx e-transfer/fax, or manual ops
- BestRx callback triggers `SendRxScriptTransferFax` for non-API PPs
- Status flows back through PP Dashboard (claims, shipped+tracking) or Thanos manual updates
- Refills for non-API PPs are entirely ops-driven — no automated task queuing

### Refill Authorization (0 refills remaining)
- Same Rx is updated, NOT a new prescription created
- `rx.RefillsRemaining = totalFills`, `rx.OriginalFills = totalFills`, `rx.FillsCompleted = 0`
- MD can respond via eRx (BestRx callback), fax (MD dashboard), or HCP Portal
- All paths converge on `refillsAuthorized()` updating the existing Rx
- **Exception**: "special duplicate" case — new Rx created only when existing Rx still has refills, is not expired, and is not `NO_REFILL_AUTHORIZATION`

## Key Files
- `capi/app/job/rxworkflow/trigger_refills_due_today.go` — daily refill trigger
- `capi/service/rxprocess/internal/rx_refill.go` — `TriggerRefill()`, `refillsAuthorized()`
- `capi/service/partner/partner_api.go` — API vs non-API branching
- `capi/service/partner/internal/standard/standard_task_handler.go` — event → task queuing
- `capi/service/rxprocess/internal/rx_reconciliation.go` — refill auth reconciliation
- `capi/app/mddash/mddash_rx_actions.go` — MD fax-based refill auth

## Learnings
- Refills skip PhilRx Transfer because the script is already at the PP
- The `StandardTaskHandler` short-circuits early for non-API PPs — all automation is gated on `IsStandardAPIEnabled`
- Refill auth updates the same Rx in-place rather than creating a new prescription
- The "special duplicate" exception in `getRxWaitingForRefills()` prevents merging new scripts onto active Rxs
