---
type: "session-log"
date: "2026-02-18"
created: "2026-02-18 14:00"
domain: "phil"
tickets: []
tags: ["#session", "#bestrx", "#fill-and-ship", "#thrifty-white", "#partner-pharmacy", "#debugging"]
---

# Session: BestRx Workflow 7 Missing — Fill-and-Ship API Stuck

## What We Did
- Investigated why an order was stuck in "fill and ship API failed" state
- Deep-dived into the BestRx partner pharmacy integration and workflow status lifecycle
- Analyzed the ROR (Record of Events) CSV for the stuck order to trace the full timeline
- Identified root cause: BestRx transfer was initiated but workflow 7 callback never arrived

## Key Findings

### Root Cause
The order's fill-and-ship API call to Thrifty White failed because no `BestRxPrescriptionUpdateLog` with `workflowStatus: "7"` exists for this rx. Workflow 7 = `TransferredOutToAnotherPharmacy` — BestRx's confirmation that the transfer completed.

### ROR Event Timeline (Order: phildb9956-2485-0010)
1. **Rx intake** → Order placed, added to BestRx
2. **Patient enrollment** → Coupon enrolled, first payment approved
3. **AI verification & routing** → Auto-processed, routed to partner pharmacy
4. **BestRx transfer initiated** → `Automation_Transfer_Initiated_Via_BestRx` (line 68)
5. **No workflow 7 callback received** — the gap
6. **Payment cycle** → Patient opted out of cash SSCO, re-scrubbed, consignment applied, payment errors resolved, eventually authorized
7. **Shipping label generated** → System moved to fill-and-ship stage
8. **Fill-and-ship failed 3 times** → Each cycle: `Pharmacy_API_Failed_At_Fill_And_Ship_Stage` × 2 + `Standard_API_PP_Fill_And_Ship_Process_Failed`
9. **Brief resolution then failed again** → `Pharmacy_API_Failed_Resolved` followed by another failure cycle

### Critical Code Path
- `FindBestRxPrescriptionUpdateLogForPharmacy()` queries for `workflowStatus: "7"` + `status: "Success"` + matching NPI
- `GetTransferAndFillRequest()` and `GetFillAndShipRefillRequest()` both depend on this query
- Without the log, error: "missing valid bestRx record for api call. The rx must be successfully transferred to Thrifty White with workflow status 7"

## Key Files
- `capi/plib/data/bestrx_prescription.go` — Workflow status constants
- `capi/controller/bestrx_controller.go` — Callback handler, routes by workflowStatus
- `capi/app/bestrx/internal/bestrx_transfer_out_callback.go` — Transfer-out processing, ValidateTransfer
- `capi/plib/service/prescription/prescription_bestrx_service.go` — `FindBestRxPrescriptionUpdateLogForPharmacy`
- `capi/service/partner/internal/thriftywhite/thriftywhite_transfer_and_fill.go` — Builds TW API payload from workflow 7 log
- `capi/service/partner/internal/thriftywhite/thriftywhite_action.go` — Fill-and-ship dispatch
- `capi/adrs/core/bestrx-integration.md` — ADR documenting workflow statuses

## Resolution Options
1. Check BestRx side — did transfer actually complete? If yes, have them re-send workflow 7 callback
2. If webhook was lost — manually create the `bestRxPrescriptionUpdateLog` document with transfer data
3. If transfer never completed in BestRx — re-initiate transfer from BestRx side

## Learnings
- The order progressed through payment & shipping label generation even without workflow 7 — these milestones are independent of transfer confirmation
- The fill-and-ship stage is the first point that actually needs the workflow 7 data
- `Pharmacy_API_Failed_Resolved` can fire briefly during retries but fail again if underlying data is still missing
