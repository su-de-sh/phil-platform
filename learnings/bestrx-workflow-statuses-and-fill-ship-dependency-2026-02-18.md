---
type: "learning"
date: "2026-02-18"
created: "2026-02-18 14:00"
domain: "phil"
tags: ["#learning", "#bestrx", "#fill-and-ship", "#thrifty-white", "#partner-pharmacy"]
---

# BestRx Workflow Statuses & Fill-and-Ship Dependency

## BestRx Workflow Status Map

| Status | Code | Meaning |
|--------|------|---------|
| EnteredIntoSystem | 0 | Script entered into BestRx |
| TransferredOutToAnotherPharmacy | **7** | Transfer to partner pharmacy confirmed |
| ReadyForShipping | 8 | Ready for shipping |
| ApprovedByInsurance | 15 | Insurance approved |
| RejectedByInsurance | 16 | Insurance rejected |
| LabelPrinted | 17 | Label printed |
| VerifiedBeforeDispense | 20 | Verified before dispense |
| ReversedFromInsurance | 21 | Insurance reversed |
| Hold | 24 | Script on hold |
| TransferReversed | 998 | Transfer was reversed |
| RxDeleted | 999 | Script deleted |

## Workflow 7 Is the Linchpin for Fill-and-Ship

The fill-and-ship API call to Thrifty White (and other standard API pharmacies) **cannot be constructed** without a successful workflow 7 log. It's the sole data source for:

- Drug NDC, quantity, days supply, refills remaining
- Prescriber info (NPI, DEA, name)
- Origin pharmacy details (transfer-from)
- Rx number, DAW code, expiration date

### The Query
```go
// FindBestRxPrescriptionUpdateLogForPharmacy
q := pmongo.Q{
    "rxId":                   rx.StringID(),
    "request.pharmacyNumber": pharmacyNumber,  // e.g., ThriftyWhiteNPI "1003906942"
    "workflowStatus":         "7",
    "status":                 "Success",
}
```

Fallback: also tries searching by `bestRxNumber` if rxId query fails.

## Gotcha: Order Milestones Are Independent of Transfer Confirmation

Payment authorization, stock check, and shipping label generation do NOT depend on workflow 7. An order can reach fill-and-ship stage without ever receiving the transfer confirmation. The failure only surfaces when the system tries to build the actual API payload to Thrifty White.

## Gotcha: Pharmacy_API_Failed_Resolved Can Be Transient

A `Pharmacy_API_Failed_Resolved` event can fire during retry logic but the order can fail again immediately if the underlying data (workflow 7 log) is still missing. Don't assume "resolved" means permanently fixed.

## Diagnostic Queries
```js
// All BestRx logs for an rx
db.bestRxPrescriptionUpdateLog.find({ rxId: ObjectId("<id>") }).sort({ createdDate: -1 })

// Check for workflow 7 specifically
db.bestRxPrescriptionUpdateLog.find({ rxId: ObjectId("<id>"), workflowStatus: "7" })

// Search by rx number if rxId isn't linked
db.bestRxPrescriptionUpdateLog.find({ "request.rxNumber": "<rxNumber>" })
```

## Related Code Paths
- Controller: `capi/controller/bestrx_controller.go` → `handlePrescriptionUpdateFromBestRx`
- Transfer callback: `capi/app/bestrx/internal/bestrx_transfer_out_callback.go`
- TW fill request builder: `capi/service/partner/internal/thriftywhite/thriftywhite_transfer_and_fill.go`
- TW refill request builder: `capi/service/partner/internal/thriftywhite/thritywhite_refill_request.go` (note: typo in filename)
