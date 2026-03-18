---
type: "todo"
ticket: "FFE-3052"
title: "FFE-3052 TODO"
created: "2026-03-17"
tags: ["#todo", "#phil"]
---

# FFE-3052: TODO

> Parent ticket: [[FFE-3052]]

## Implementation
- [ ] Wrap goroutine in `handleAutoShipping` with error handler (`rx_shipping.go:959`)
- [ ] Add `saveShippingLabelGenerationError` function (`rx_shipping.go`)
- [ ] Add `LabelGenerationFailedCardLabel` + `LabelGenerationFailedCardType` constants (`ops_card.go`)
- [ ] Add `getLabelGenerationFailedCards` query function (`fill_and_ship_cards.go`)
- [ ] Add `LabelGenerationFailedCard` card function (`fill_and_ship_cards.go`)
- [ ] Wire into `GetFillAndShipColumnCards` (`fill_and_ship_cards.go`)
- [ ] Add card sorting priority for new card type (`ops_card.go`)
- [ ] Create `retry_shipping_label_generation.go` job (`app/job/rxworkflow/`)
- [ ] Register retry job on 30-min schedule

## Testing
- [ ] Unit test `saveShippingLabelGenerationError` — verify milestone + error + Rx comment persisted
- [ ] Unit test `LabelGenerationFailedCard` — returns card for error state, nil for other states
- [ ] Unit test retry job query — picks up stuck orders, skips recent/shipped
- [ ] `go vet ./...`
- [ ] `go build ./...`
- [ ] `go test ./service/rxprocess/internal/... ./app/ppdash/ppcards/... ./app/job/rxworkflow/... ./model/cardmodel/...`

## Corrective Action (BRUN-5573)
- [ ] Run `onetime.action.generateShippingLabel` for all 12 affected orders
- [ ] Run blast radius query to find any other impacted orders
- [ ] Verify orders appear in PP dashboard after fix
- [ ] Confirm with Byron Pharmacy and Long Prairie Pharmacy
