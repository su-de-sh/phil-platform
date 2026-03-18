---
type: "plan"
ticket: "FFE-3052"
title: "FFE-3052 Plan"
created: "2026-03-17"
tags: ["#plan", "#phil"]
---

# FFE-3052: Plan

> Parent ticket: [[FFE-3052]]

## Goal
Make shipping label generation errors visible and self-healing instead of silently swallowing them.

## Approach
Three-part fix: error capture, dashboard visibility, auto-retry.

---

## Change 1: Capture goroutine errors in `handleAutoShipping`

**File:** `capi/service/rxprocess/internal/rx_shipping.go` (lines 951-961)

**Current (broken):**
```go
go data.MoveRxToStage(context.Background(), agentID, data.GenerateShippingLabelStage, rx, nil)
```

**Proposed:** Wrap with error handler:
```go
go func() {
    bgCtx := context.Background()
    bgCtx = middleware.SetGlobalRepoOnContext(bgCtx, repos.GetRepository(bgCtx))
    err := data.MoveRxToStage(bgCtx, agentID, data.GenerateShippingLabelStage, rx, nil)
    if err != nil {
        saveShippingLabelGenerationError(bgCtx, agentID, rx, err)
    }
}()
```

**New function** `saveShippingLabelGenerationError`:
1. Set `rx.CurrentOrder.DeliveryMilestone.Status = data.MSGenerateShippingLabel`
2. Set `rx.CurrentOrder.DeliveryMilestone.GenerateLabelError = err.Error()`
3. `order.UpdateRxOrder(ctx, rx)` to persist
4. `rxlog.SaveInternalRxAPIComment(ctx, rx, "Shipping label generation failed: <error>", false)`
5. `event.Publish(event.RxEvent(agentID, rx, event.ShippingLabelGenerationAutomationFailed))`

**Why this approach:** Error handling is at the goroutine callsite, not inside `GenerateShippingLabelForRx`, because:
- `GenerateShippingLabelForRx` is also called synchronously where callers handle the error
- The goroutine is the specific place where errors are lost
- No risk to existing sync callers

---

## Change 2: PP Dashboard card for failed label generation

### 2a. New constants
**File:** `capi/model/cardmodel/ops_card.go`
```go
LabelGenerationFailedCardLabel data.CardLabel = "LabelFailed"
LabelGenerationFailedCardType  = "LabelGenerationFailed"
```

### 2b. New query + card function
**File:** `capi/app/ppdash/ppcards/fill_and_ship_cards.go`

Query:
```go
q := pmongo.Q{
    "paymentMilestone.status":                data.MSCompleted,
    "stockVerificationMilestone.status":      data.MSCompleted,
    "deliveryMilestone.status":               data.MSGenerateShippingLabel,
    "deliveryMilestone.generateLabelError":   pmongo.Q{"$ne": ""},
}
```

Card function `LabelGenerationFailedCard` — creates card with `LabelGenerationFailedCardLabel`, `LabelGenerationFailedCardType`, `data.FillAndShipColumn`.

### 2c. Wire into `GetFillAndShipColumnCards`
Add `getLabelGenerationFailedCards` call + append results.

### 2d. Card sorting priority
Add `LabelGenerationFailedCardType` at same priority as `FillAndShipCardType`.

---

## Change 3: Background retry job

**File (new):** `capi/app/job/rxworkflow/retry_shipping_label_generation.go`

Follow `PaymentErrorToPending` pattern:

**Query:**
```go
q := pmongo.Q{
    "paymentMilestone.status":           data.MSCompleted,
    "stockVerificationMilestone.status": data.MSCompleted,
    "deliveryMilestone.status":          pmongo.Q{"$in": []string{
        string(data.MSGenerateShippingLabel),
        string(data.MSNotInitiated),
    }},
}
```

**Filters in code:**
- Skip `rx.IsPausedArchivedOrLater()`
- Skip `o.IsShipped()`
- Order must be older than 30 min (avoid racing with normal flow)
- Max 3 retries or 48h age cutoff

**Retry logic per order:**
1. `data.MoveRxToStage(ctx, data.SystemUser.ID, data.GenerateShippingLabelStage, rx, nil)`
2. If error: log Rx comment, increment retry tracking
3. If success: `event.Publish(event.RxEvent(..., event.DeliveryLabelGenerated))`

**Schedule:** Every 30 minutes

**Register:** In job registration file

---

## Alternatives Considered
- **Make `handleAutoShipping` synchronous** — rejected because Shippo API calls can take seconds, would slow payment processing
- **Error handling inside `GenerateShippingLabelForRx`** — rejected because it would handle errors AND return them, causing double handling in sync callers
- **Error handling only (no retry job)** — rejected because ops would still need to manually re-trigger labels; auto-retry handles transient failures

## Dependencies
- No external dependencies — all infrastructure (events, fields, patterns) already exists in codebase
