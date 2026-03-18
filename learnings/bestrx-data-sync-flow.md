---
type: "learning"
created: "2026-02-17"
last_updated: "2026-02-17"
domain: "phil"
tags: ["#bestrx", "#ops-dashboard", "#sync", "#prescription"]
---

# BestRx Data Sync Flow

## What It Is
A manual review step in the ops dashboard that syncs prescription data between BestRx (pharmacy management system) and Phil's internal records. Ops agents compare and approve/reject data changes.

## The Flow

1. **Trigger**: Ops agent clicks "Sync BestRx" button on MissingInfo or MissingShipment cards
2. **Modal opens**: Side-by-side comparison of current Phil Rx data vs BestRx data, changed fields highlighted green
3. **Agent reviews** and clicks Approve or Reject
4. **API call**: `POST /cs/v1/prescriptions/:rxId/best-rx-data-sync`
5. **Backend** (`SyncDataBetweenBestRxAndOpsDash` in `bestrx_addrx_service.go`):
   - Validates Rx isn't expired and has refills
   - Computes refill math from new data
   - If rejected or refills ≤ 0 → marks sync rejected, no data change
   - If approved → applies BestRx data to Rx, finalizes sync

## Fields Synced
- Drug name/strength, quantity, NDC, SIG
- Package size, days of supply, refills written
- Fills completed, date written, ICD-10 code

## Key Code Locations
- **Button**: `aapi/views/partials/_missing-info-view.erb`
- **Modal**: `aapi/public/modal/bestrx-data-sync.html`
- **Frontend controller**: `aapi/assets/javascripts/controllers/modal/BestRxDataSyncModalCtrl.js`
- **API service**: `aapi/assets/javascripts/services/PrescriptionService.js`
- **CAPI endpoint**: `capi/controller/cs_dash_rx_controller.go` → `syncBestRxDataWithDash`
- **Core logic**: `capi/app/bestrx/internal/bestrx_addrx_service.go` → `SyncDataBetweenBestRxAndOpsDash`
- **Data apply**: `applyBestRxDataToRx()` in same file
- **Log diffing**: `differenceBetweenRxAndLog()` computes the change comment

## Gotchas
- Sync is **not automatic** — requires human approval
- Refill math: `originalFills = totalFills from BestRx`, `refillsRemaining = originalFills - fillsCompleted`
- If refillsRemaining ≤ 0 after calculation, sync is auto-rejected even if agent approved
- Quantity & DOS validation can be skipped for PhilRx transfers (`ShouldSkipDosAndQuantityValidationForPhilRxTransfer`)
