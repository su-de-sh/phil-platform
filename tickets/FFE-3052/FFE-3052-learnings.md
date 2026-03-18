---
type: "learnings"
ticket: "FFE-3052"
title: "FFE-3052 Learnings"
created: "2026-03-17"
tags: ["#learnings", "#phil", "#shippo", "#fulfillment"]
---

# FFE-3052: Learnings

> Parent ticket: [[FFE-3052]]

## Gotchas

### Fire-and-forget goroutines silently swallow errors
`handleAutoShipping` in `rx_shipping.go:959` runs Shippo label generation in a goroutine with no error handling. If the Shippo API fails, nobody knows. The delivery milestone stays `NOT_INITIATED` and the order vanishes from all dashboards.

### `IsGenerateShippingLabel()` matches TWO statuses
```go
func (o *Order) IsGenerateShippingLabel() bool {
    return o.DeliveryStatus() == MSGenerateShippingLabel || o.DeliveryStatus() == MSNotInitiated
}
```
Both `GENERATE_SHIPPING_LABEL` and `NOT_INITIATED` map to internal status "Generate shipping label". This means the ops dashboard shows the same status for "Shippo failed with error" and "Shippo was never called".

### PP dashboard Fill & Ship has 3 card types with gaps
The Fill & Ship column queries are:
1. **Fill & Ship**: `delivery=SHIPPING_LABEL_GENERATED` + `payment=COMPLETED`
2. **PP Collect Payment**: `payment=PAYMENT_AUTHORIZED` + `ShouldPPCollectPayment=true`
3. **FSA Charge**: `payment=PAYMENT_AUTHORIZED` + FSA card

Any order with `payment=COMPLETED` + `delivery != SHIPPING_LABEL_GENERATED` falls into a gap — invisible to PPs.

### One-time action differences
- `onetime.action.generateShippingLabel` — calls `MoveRxToStage(GenerateShippingLabelStage)` directly. Works for `NOT_INITIATED` orders.
- `onetime.action.reGenerateShippingLabel` — requires existing Shippo error logs (`sendTransactionCreateRequest`). Fails for `NOT_INITIATED` because Shippo was never called.
- `onetime.action.autoGenerateShippingLabel` — similar to `generateShippingLabel` but also removes timed sleep.

### `ShouldPPCollectPayment` flow for Non-API PPs
For Non-API PPs where `ShouldPPCollectPayment` returns true:
- `shouldChargeRx()` returns false → entire `ProcessPaymentAndShip` block skipped
- Neither payment charging nor auto-shipping happens
- Payment stays `PAYMENT_AUTHORIZED`, delivery stays `NOT_INITIATED`
- PP Collect Payment card picks these up (they're visible)

The bug only occurs when payment IS completed (e.g., $0 copay or Phil charges) but the subsequent goroutine for label generation fails.

## Key Insights

### Payment + Shipping coupling
Payment completion and shipping label generation are tightly coupled in `ProcessPaymentAndShip`. The auto-shipping happens as a side effect of payment processing. If you need to understand why a label wasn't generated, start from the payment flow, not the shipping flow.

### Existing event infrastructure is underused
`ShippoLabelFailed`, `ShippingLabelGenerationAutomationFailed` events are already defined in `event_type.go` but have NO handlers. The events are published in some paths (e.g., `shippo_api.go`) but not in the goroutine path where they're most needed.

### `deliveryMilestone.generateLabelError` exists but isn't always populated
The field exists in `milestones.go` and is used by `UpdateDeliveryMilestoneWithShippingDetails` when Shippo returns label data with an error. But when the Shippo call fails at the HTTP level or when rates fail, this field is never set.

## Useful References
- PP dashboard cards: `capi/app/ppdash/ppcards/fill_and_ship_cards.go`
- Retry job pattern: `capi/app/job/rxworkflow/payment_error_to_pending.go`
- Card constants: `capi/model/cardmodel/ops_card.go`
- Shippo API integration: `capi/service/integration/carrier/internal/shippo_api.go`
- Event types: `capi/plib/event/event_type.go`
