---
type: "debugging-note"
date: "2026-02-17"
created: "2026-02-17"
tags: ["#debugging", "#reverse-cash", "#partner-pharmacy", "#claim-reversal", "#automation-gap"]
---

# Debugging: 400+ ReverseCash Orders Stuck at Partner Pharmacies

## Symptom
400+ orders showing as "ReverseCash" cards in the ops dashboard for TrueWorth. Arrow Pharmacy (Carrollton) also affected. Orders stuck indefinitely, requiring manual click-through by ops team. Partner doesn't have bandwidth for 400 manual reversals.

## Investigation Path
1. Checked REVERSE_INSURANCE job (`app/job/rxworkflow/reverse_insurance.go`) — confirmed it ran successfully
2. Traced the two-stage reversal: job moves to `StartClaimReversalStage` → `TriggerReverseClaimProcess()` should advance to `ClaimReversalCompletedStage`
3. Found the gap in `TriggerReverseClaimProcess()` (line 232-243 of `rx_claim.go`)

## Root Cause

In `service/rxprocess/internal/rx_claim.go:232`:

```
if o.IsPPClaimProcessed() {
    o.PaymentMilestone.ShouldReverseCashClaim = true
    return order.UpdateRxOrder(ctx, rx)   // ← EARLY RETURN
}
return data.MoveRxToStage(ctx, agentID, data.ClaimReversalCompletedStage, rx, nil)
```

When `IsPPClaimProcessed()` is true (partner pharmacy has processed the B1 claim), the function:
- Sets the `ShouldReverseCashClaim` flag ✓
- Updates the order ✓
- **Does NOT advance to `ClaimReversalCompletedStage`** ✗

The order stays stuck at `StartClaimReversalStage` with the flag set, showing as a "ReverseCash" card waiting for manual action.

## Key Code Locations

| What | Where |
|------|-------|
| REVERSE_INSURANCE job | `app/job/rxworkflow/reverse_insurance.go` |
| TriggerReverseClaimProcess (the gap) | `service/rxprocess/internal/rx_claim.go:217-245` |
| ClaimReversalCompleted (Stage 2) | `service/rxprocess/internal/rx_claim.go:335-379` |
| IsPPClaimProcessed check | `plib/data/order.go:4183` — checks `paymentMilestone.ppClaimProcessed` |
| ReverseCash card query | `app/ppdash/ppcards/run_insurance_cards.go:304` — queries `shouldReverseCashClaim: true` |

## Fix
Created one-time action `onetime.action.completeClaimReversal` that moves orders from `StartClaimReversalStage` → `ClaimReversalCompletedStage`, completing the reversal.

## Query for Stuck Orders
```json
{
  "paymentMilestone.shouldReverseCashClaim": true,
  "paymentMilestone.ppClaimProcessed": true
}
```

## Takeaway
The two-stage reversal process assumes PP-processed orders need manual intervention, but for partners like TW that don't use Phil's dashboard, this creates a dead end. Any automated job that moves orders to Stage 1 will produce a backlog that can only be cleared manually — a design gap, not a one-time bug.
