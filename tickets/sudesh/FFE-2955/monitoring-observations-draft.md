---
title: "Monitoring Handbook — Common Issues & Resolutions"
ticket: FFE-2955
author: Sudesh Mate
date: 2026-03-08
status: draft
tags: [monitoring, fulfillment, on-call, partner-pharmacy, shipping, runbook]
---

# Monitoring Handbook — Common Issues & Resolutions

| | |
|---|---|
| **Maintained by** | Fulfillment Engineering |
| **Last updated** | 2026-03-08 |
| **Jira ticket** | [FFE-2955](https://phildotus.atlassian.net/browse/FFE-2955) |

---

## Overview

This handbook is a reference guide for on-call and monitoring engineers. It documents recurring issues observed during monitoring, how to identify them, and the step-by-step resolution process. Each entry includes identification signals (email alerts, Looker reports, or team flags), resolution steps, and references to data fix scripts or permanent fixes where applicable.

> **See also:** [PP Issues Troubleshooting](https://phildotus.atlassian.net/wiki/spaces/PE/pages/3073179652/PP+Issues+Troubleshooting) — broader partner pharmacy troubleshooting reference.

---

## Table of Contents

**Issues**
1. [Carepoint Orders Stuck in RunInsurance (Timeout)](#1-carepoint-orders-stuck-in-runinsurance-timeout)
2. [Orders Marked as Shipped with Dummy Tracking Number](#2-orders-marked-as-shipped-with-dummy-tracking-number)
3. [Orders Stuck in Partner Pharmacy API Status — Initiated or In Progress](#3-orders-stuck-in-partner-pharmacy-api-status--initiated-or-in-progress)
4. [Orders Stuck in runInsurance:notInPPQueue](#4-orders-stuck-in-runinsurancenotinppqueue)
5. [Orders Classified as Retail Instead of Consignment](#5-orders-classified-as-retail-instead-of-consignment)
6. [ThriftyWhite API Fail — Missing BestRx Workflow 7 Status](#6-thriftywhite-api-fail--missing-bestrx-workflow-7-status)
7. [FuzeRx Fill Request Callback Errors](#7-fuzерx-fill-request-callback-errors)

**Common Procedures**
- [How to Execute a One-Time Order Action](#how-to-execute-a-one-time-order-action)

**Handy Queries**
- [Get RX Number from Order Number](#get-rx-number-from-order-number)
- [Find ThriftyWhite Orders in API Failed State](#find-thriftywhite-orders-in-api-failed-state-ops-dashboard-cards)
- [Find TW Orders by Program in partnerPharmacyAPILogs](#find-tw-orders-by-program-in-partnerpharmacyapilogs)
- [Find ThriftyWhite Transfer Records Awaiting Callback](#find-thriftywhite-transfer-records-awaiting-callback)
- [Find BestRx Workflow 7 Records with Missing pharmacyNumber](#find-bestrx-workflow-7-records-with-missing-pharmacynumber)

---

## 1. Carepoint Orders Stuck in RunInsurance (Timeout)

**Description:** Carepoint orders fail to progress through the RunInsurance flow due to a timeout on the API call. The system does not receive a timely response, leaving orders stranded without a status update.

### How to Identify

- Orders are flagged as stuck in `RunInsurance` state in the monitoring report.

### Root Cause

The Carepoint B1/RunInsurance API call (`sendB1SubmitRequestStandard`) makes a **synchronous, blocking HTTP request** with a 150-second timeout. When the timeout fires, the error is returned immediately — **no retry task is queued**. This is a gap compared to Transfer requests, which use `ShouldRetryAPIRequest()` + `RetryPrescriptionTransferRequest()` with exponential backoff (3^n minutes). Without a retry mechanism, the order remains permanently stuck in RunInsurance.

> **Relevant code:** `capi/service/partner/internal/carepoint/carepoint_b1_claim.go` — `sendB1SubmitRequestStandard()`

### Steps to Resolve

1. Identify the affected Carepoint orders.
2. Follow the [How to Execute a One-Time Order Action](#how-to-execute-a-one-time-order-action) procedure using the action:

```
onetime.action.pp.queueRunInsuranceRequest
```

---

## 2. Orders Marked as Shipped with Dummy Tracking Number

**Description:** Orders are marked as shipped in the system but carry a dummy/placeholder tracking number instead of a real carrier tracking number. This prevents patients from tracking their shipment.

### How to Identify

- Look for the email alert with the subject:
  > **"Orders marked as shipped with dummy tracking number"**

### Root Cause

For API-fulfillment pharmacies (ThriftyWhite, Carepoint, TruePill, Amazon), the system **intentionally generates a dummy shipping label** because these PPs handle physical fulfillment on their end. A placeholder tracking number prefixed with `"DUMMY"` is created via `GenerateDummyShippingLabel()`. When `ConfirmShipped()` runs, it detects the dummy tracking number, sends the alert email, but **still allows the order to be marked as shipped**. The real tracking number is expected to arrive later via a PP callback.

> **Relevant code:** `capi/service/rxprocess/internal/rx_shipping.go` — `ConfirmShipped()`, `GenerateDummyShippingLabelAndSkip()`
> `capi/service/integration/carrier/internal/shippo_service.go` — `GenerateDummyShippingLabel()`

### Steps to Resolve

1. Locate the actual tracking details in the **RX comment** for the affected order.
2. Update the tracking information via Thanos: [https://thanos.phil.us/tracking-details](https://thanos.phil.us/tracking-details)

---

## 3. Orders Stuck in Partner Pharmacy API Status — Initiated or In Progress

**Description:** Orders become permanently stuck in an intermediate Partner Pharmacy API status (`Initiated` or `In Progress`) because the system silently fails to update the status to `Completed` after receiving a response. A permanent code fix has been deployed; this process handles residual cases.

### How to Identify

- Look for the email alert with a subject similar to:
  > **"API Failures: 1 total failures detected"**
- Within the email, under the **Partner Pharmacy API Status Counts** section, check if any of the following statuses exceed **50 orders**:

| Status | Alert Threshold |
|--------|-----------------|
| `RETRY_API_REQUEST` | > 50 |
| `TRANSFER_API_INITIATED` | > 50 |
| `TRANSFER_API_IN_PROGRESS` | > 50 |
| `FILL_AND_SHIP_API_INITIATED` | > 50 |
| `FILL_AND_SHIP__API_IN_PROGRESS` | > 50 |
| `RUN_INSURANCE_API_INITIATED` | > 50 |
| `RUN_INSURANCE_API_IN_PROGRESS` | > 50 |

### Root Cause

Two contributing factors:

1. **Silent DB error handling**: The system swallowed database write errors when updating `PartnerPharmacyAPIStatus` to `Completed`. The write failed silently, leaving the order permanently stuck in `INITIATED` or `IN_PROGRESS`.

2. **Async callback race condition**: For async PP API flows, the `IN_PROGRESS` → `Completed` transition depended on receiving a webhook callback from the partner pharmacy. If the callback never arrived or the callback task was lost from the queue, the status never advanced.

**Fix (capi PR #23612):** All RunInsurance response handlers (`onConfirmedRunInsuranceResponseAction`, `ProcessErrorRunInsuranceResponse`, `onReceivedRunInsuranceResponseAction`) now explicitly set `PartnerPharmacyAPIStatus` to `RunInsuranceAPICompletedStatus` on every code path — eliminating the silent-failure gap.

> **Reference:** [FFE-2843](https://phildotus.atlassian.net/browse/FFE-2843)

### Steps to Resolve

**Step 1 — Find the impacted orders**

Run the following MongoDB query, adjusting the `createdDate` range to the relevant time window:

```js
db.getCollection('order').find(
  {
    partnerPharmacyAPIStatus: {
      $in: [
        'RETRY_API_REQUEST',
        'TRANSFER_API_INITIATED',
        'TRANSFER_API_IN_PROGRESS',
        'FILL_AND_SHIP_API_INITIATED',
        'FILL_AND_SHIP__API_IN_PROGRESS',
        'RUN_INSURANCE_API_INITIATED',
        'RUN_INSURANCE_API_IN_PROGRESS'
      ]
    },
    createdDate: {
      $gte: ISODate('2025-01-01T00:00:00.000Z'),  // Start of monitoring window — adjust as needed
      $lt:  ISODate('2025-01-08T00:00:00.000Z')   // End of monitoring window — adjust as needed
    }
  },
  { partnerPharmacyAPIStatus: -1 }
);
```

**Step 2 — Create and execute a data fix**

Use the following ReportingScript as reference:
- [ReportingScripts PR #567](https://github.com/phil-inc/ReportingScripts/pull/567/changes)

> **Note:** A permanent code fix has been deployed ([FFE-2843](https://phildotus.atlassian.net/browse/FFE-2843)). This data fix procedure applies only to orders that became stuck prior to the fix going live.

---

## 4. Orders Stuck in runInsurance:notInPPQueue

**Description:** Orders in the `RunInsurance` stage trigger a false positive `notInPPQueue` product review alert. This occurs because the system flags orders in a legitimate transitional state (mid-BestRx transfer or with a stale refill date) as if they are genuinely stuck.

### How to Identify

- Look for a product review email alert with a subject similar to:
  > **"Product Review for Order#: XXXX-XXXX-XXXX. Rule ID: runInsurance.notInPPQueue"**

### Root Cause

The alert logic in `product_review_ticket_handler.go` evaluated `internalStatus == RunInsuranceStatus && !IsInRunInsuranceColumn()` — but had no exemptions for legitimate transitional states. Two scenarios caused false positives:

1. **Orders mid-BestRx transfer**: When PhilRx initiates an electronic transfer (`IsPendingPhilRxTransfer() == true`), the order's internal status may show RunInsurance, but it's not yet visible in the PP queue because the transfer hasn't completed. This is an expected transient gap.

2. **Orders with a stale refill date**: Refills scheduled for a future date (`ReFillDate != nil`) are not yet due for PP processing and are correctly absent from the queue.

**Fix (capi PR #23818):** Added early-exit guards for both conditions in `determineTaskType()` and `handleNotInPPQueue()` — the alert is now suppressed when either transitional state is detected.

> **Relevant code:** `capi/evthandler/product_review_ticket_handler.go`
> **Reference:** [FFE-2934](https://phildotus.atlassian.net/browse/FFE-2934)

### Steps to Resolve (via Ops Dashboard)

1. Open the order in the **Ops Dashboard**.
2. Click **"Request Rerun Insurance"**.
3. Copy the system-generated instructions.
4. Paste into the text box.
5. Click **Submit**.

> **Note:** A permanent code fix has been deployed ([FFE-2934](https://phildotus.atlassian.net/browse/FFE-2934)) to suppress these false positive alerts. Monitor for recurrence.

---

## 5. Orders Classified as Retail Instead of Consignment

**Description:** Orders are incorrectly assigned an order type of `Retail` when they should be `Consignment`. This causes reporting and billing discrepancies downstream.

### How to Identify

- Flagged by the **PPM Team**.

### Root Cause

The exact root cause is unknown — this was surfaced as a data quality issue by the PPM Team. Orders were assigned `orderType = Retail` when they should have been `Consignment`, likely due to incorrect program-level configuration or a data ingestion issue at intake. No permanent code fix has been deployed; resolution is handled case-by-case via data fix scripts.

### Steps to Resolve

1. Create and execute a data fix to correct the order type for affected orders, using the following ReportingScripts as reference:
   - [ReportingScripts PR #597](https://github.com/phil-inc/ReportingScripts/pull/597/changes)
   - [ReportingScripts PR #603](https://github.com/phil-inc/ReportingScripts/pull/603/changes)

---

## 6. ThriftyWhite API Fail — Missing BestRx Workflow 7 Status

**Description:** ThriftyWhite orders fail at the Fill & Ship API stage because the system cannot find a valid BestRx Workflow 7 transfer record for the order. The root cause varies — the workflow 7 log entry may be missing entirely, may have a failed status, or may be missing the `pharmacyNumber` field.

### How to Identify

- Check the **PP Looker Report** ([Link](https://usephil.looker.com/looks/3142)) for orders showing the **API Failed** label.
- Or flagged by the **PPM Team**.

### Root Cause

ThriftyWhite Fill & Ship requires a valid Workflow 7 entry in `bestRxPrescriptionUpdateLog`. The lookup (`FindBestRxPrescriptionUpdateLogForPharmacy`) queries for `workflowStatus = "7"` **and** an exact match on `request.pharmacyNumber = ThriftyWhiteNPI`. Three failure modes observed:

| Failure Mode | What Happens |
|---|---|
| Workflow 7 log **missing entirely** | BestRx never recorded the transfer, or the PhilRx→TW transfer never completed |
| Workflow 7 log has **Failed** status | BestRx recorded the transfer but it was rejected |
| `pharmacyNumber` field is **empty/null** | Log exists but exact-match query returns nothing → *"missing valid bestRx record for api call"* error |

> **Relevant code:** `capi/service/partner/internal/thriftywhite/thriftywhite_transfer_and_fill.go`
> `capi/plib/service/prescription/prescription_bestrx_service.go` — `FindBestRxPrescriptionUpdateLogForPharmacy()`

### Steps to Resolve

**Step 1 — Look up the Workflow 7 status**

Get the `rxNumber` (BestRx number) for the affected order using the [Get RX Number from Order Number](#get-rx-number-from-order-number) query. Then check for a Workflow 7 status entry in the `bestRxPrescriptionUpdateLog` collection using the [Find BestRx Workflow 7 Records with Missing pharmacyNumber](#find-bestrx-workflow-7-records-with-missing-pharmacynumber) query.

**Step 2 — Follow the resolution path**

| Scenario | Action |
|----------|--------|
| Workflow 7 status entry is **missing entirely** | Flag to the **PhilRx team** to investigate |
| Workflow 7 status is present but has a **Failed** status, or `pharmacyNumber` is missing | Create a data fix using the reference scripts below |

**Step 3 — Data fix reference scripts**

- [ReportingScripts PR #571](https://github.com/phil-inc/ReportingScripts/pull/571/changes)
- [ReportingScripts PR #583](https://github.com/phil-inc/ReportingScripts/pull/583/changes)

---

## 7. FuzeRx Fill Request Callback Errors

**Description:** FuzeRx orders get stuck in `Pharmacy API Failed` status when the Truepill/FuzeRx partner pharmacy API returns a callback error during fill request processing. The resolution depends on the specific error code returned.

**Reference ticket:** [BRUN-5486](https://phildotus.atlassian.net/browse/BRUN-5486)

### How to Identify

- Check the **PP Looker Report** ([Link](https://usephil.looker.com/looks/3142)) for orders showing the **API Failed** label.
- Or flagged by the **PPM Team**.

### Root Cause

These are **external error codes returned by the FuzeRx (TruePill) API** — they originate on the FuzeRx/payor side and are not Phil system bugs. Phil receives these as callback error codes after a fill request is submitted. Each code represents a specific rejection reason from the payor or FuzeRx's internal processing pipeline.

> **Reference:** [BRUN-5486](https://phildotus.atlassian.net/browse/BRUN-5486)

### Steps to Resolve

**Step 1 — Identify the error code**

Find the error code from the FuzeRx callback response on the affected order. This can be found in the **RX Comment** section with the API comment filter enabled.

**Step 2 — Follow the resolution path for that error code**

| Error Code | Description | Action |
|------------|-------------|--------|
| **R019** | FuzeRx-side processing error | Flag to FuzeRx leadership via **Ann Goolman / Marisa Diefenthaler** to investigate and resolve |
| **R1** | Duplicate order | Investigate the duplicate before retriggering. Do not retrigger until resolved |
| **Error 79** | Refill too soon | Order will automatically sleep until eligible. Reroute if situation is urgent |
| **Error 12** | Primary payor ineligible for Rx co-pay assistance | Flag to **FuzeRx** to investigate payor eligibility |
| **R035** | FuzeRx-side error | Flag to **FuzeRx** to investigate and resolve |

> **Note:** For any unrecognized error codes, flag to the PPM team to escalate to FuzeRx.

---

## Common Procedures

### How to Execute a One-Time Order Action

Several monitoring resolutions require triggering a one-time action against a set of orders via the **One Time Trigger Sheet** and **Workflow (Airflow)**. Follow this procedure every time.

- **One Time Action Sheet:** [Open Sheet](https://docs.google.com/spreadsheets/d/194urzqhDq2jDHC3Ac0EceIcKQePmb-7OW_LYI2xd9IE/edit?gid=0#gid=0)
- **Workflow (Airflow):** [https://workflow.phil.us](https://workflow.phil.us)

---

#### Step 0 — Pre-requisite Check

Before adding new entries, verify that all previous orders in the sheet have already been processed. Run the following query in Production MongoDB, replacing the `requestedBy` value with the one currently in the sheet:

```js
db.getCollection('oneTimeRxActionLog').find({
  requestedBy: 'FFE-XXXX',  // Replace with the requestedBy value from the sheet
  processed: false
})
```

- **If documents are returned** → those orders have not been processed yet. Do not add new entries until they are cleared.
- **If no documents are returned** → the system is ready. Proceed to Step 1.

---

#### Step 1 — Populate the One Time Trigger Sheet

Add the following fields for each impacted order in the sheet:

| Field | Description | Example |
|-------|-------------|---------|
| `orderNumber` | The order requiring the action | `9688-0431-7494` |
| `Action` | The one-time action to trigger | `onetime.action.pp.queueRunInsuranceRequest` |
| `RequestBy` | Unique identifier — use the ticket number | `FFE-2815` |

---

#### Step 2 — Open Workflow

Navigate to [https://workflow.phil.us](https://workflow.phil.us) to prepare for triggering.

---

#### Step 3 — Load the Sheet into Workflow

1. In the DAG search field, navigate to:

```
capi_job.one_time_job_loader.America_Los_Angeles
```

2. Click the **Play** button and select **Trigger DAG**.

This loads the entries from the One Time Trigger Sheet into the workflow.

---

#### Step 4 — Update Workflow Variables

Update the following variables in the workflow before executing:

| Variable | Description | Example |
|----------|-------------|---------|
| `dryRun` | Set to `false` to run for real | `false` |
| `number of entries to process` | Number of orders to process in this run | `45` |
| `requestby` | Must match the `RequestBy` value from the sheet | `FFE-2815` |

> **Note:** Offshore personnel must request an Onshore team member (Bidur or Abhishek) to modify these variables.

---

#### Step 5 — Execute the One-Time Action

1. Navigate to:

```
capi_job.onetime_rx_action.America_Los_Angeles
```

2. Click the **Play** button to begin processing.

> **Recommended:** Before processing all orders, do a **dry run with a single order** first — set variables to `(false, 1, FFE-XXXX)`. Confirm the order transitions to the correct state, then update the count to cover all remaining orders and re-trigger.

---

#### Step 6 — Post-Trigger Verification

After the job completes, spot-check a sample of the impacted orders to confirm they have transitioned to the expected next stage.

> **Alternative:** This entire process can also be executed via **Thanos**.

---

## Handy Queries

### Get RX Number from Order Number

Use this query to extract the `original_rx_number` (BestRx number) from one or more order numbers. This is particularly useful when looking up workflow status entries in the `bestRxPrescriptionUpdateLog` collection.

```sql
SELECT p.original_rx_number
FROM rx_order ro
JOIN prescription p ON p.id = ro.rx_id
WHERE ro.order_number IN (
    'XXXX-XXXX-XXXX',  -- Replace with the order numbers you are investigating
    'XXXX-XXXX-XXXX'
);
```

> **Usage:** Replace the placeholders in the `IN` clause with the order numbers you are investigating. Use the returned `original_rx_number` to query `bestRxPrescriptionUpdateLog` for workflow status entries (e.g., Workflow 7 status for ThriftyWhite orders).

---

### Find ThriftyWhite Orders in API Failed State (Ops Dashboard Cards)

Use this query to find all ThriftyWhite orders currently showing an **API Failed** card in the Ops Dashboard. The `card` collection mirrors what is visible on operational dashboards — each document represents a task/action item surfaced for ops staff.

`cardLabel` values covered:
- `"API failed"` — Generic partner pharmacy API call failure
- `"BestRx transfer - API failed"` — BestRx transfer step specifically failed

```js
db.getCollection('card')
  .find({
    partnerPharmacyName: { $regex: 'Thrifty White' },  // Replace with any PP name if needed
    cardLabel: {
      $in: [
        'API failed',
        'BestRx transfer - API failed'
      ]
    }
  })
  .sort({ orderCreatedDate: -1 });
```

> **Usage:** Run as-is to get all current TW API failed cards, sorted newest first. Narrow results by adding filters such as `program`, `orderCreatedDate` range, or other fields.

---

### Find TW Orders by Program in partnerPharmacyAPILogs

Use this query to find ThriftyWhite orders sent with a specific program name in the API request payload. The `partnerPharmacyAPILogs` collection is a full audit trail of every API request and callback exchanged with partner pharmacies — useful for investigating what was actually sent.

```js
db.getCollection('partnerPharmacyAPILogs').aggregate(
  [
    {
      $match: {
        pharmacyName: 'Thrifty White Pharmacy',
        // Filter by program name in the request payload — adjust as needed
        'request.fulfillment_detail.program_name': 'Phil_Retail',
        // Filter by Phil program — adjust as needed
        program: 'Harrow_Vevye',
        // Adjust date range to the monitoring window
        createdDate: { $gt: ISODate('2025-09-01T00:00:00.000Z') }
      }
    },
    {
      $project: {
        orderNumber: '$orderNumber',
        rxId: '$rxId',
        program: '$program'
      }
    }
  ],
  { maxTimeMS: 60000, allowDiskUse: true }
);
```

> **Usage:** Adjust `program`, `request.fulfillment_detail.program_name`, and `createdDate` to match the scenario you are investigating. Returns `orderNumber` and `rxId` for cross-referencing with other collections.

---

### Find ThriftyWhite Transfer Records Awaiting Callback

Use this query to find ThriftyWhite fill-and-ship requests still in the `callback_initiated` state — meaning Phil has sent the request to ThriftyWhite but has not yet received a response. Useful for identifying orders stuck mid-workflow at the TW handoff.

The `thriftyWhiteTransferAndFill` collection tracks the full lifecycle of each TW fill request. `callback_initiated` is the initial waiting state after the request is sent; it transitions to `accepted`, `filled`, `shipped`, or `error` as TW sends callbacks back.

```js
db.getCollection('thriftyWhiteTransferAndFill')
  .find({
    status: 'callback_initiated',
    // Optional: filter by specific NDC (drug code) — remove if not needed
    'request.dispense.ndc': 'XXXXX',
    // Optional: filter by program name — adjust or remove as needed
    'request.fulfillmentDetail.programName': {
      $in: [
        'Phil_Retail',
        'Phil_Consignment',
        'Phil_Retail_Vevye',
        'Phil_Retail_Consignment'
      ]
    }
  })
  .sort({ createdDate: -1 });
```

> **Usage:** Remove the `ndc` and `programName` filters to get all TW orders awaiting callback. Add a `createdDate` range filter to narrow results to the monitoring window.

### Find BestRx Workflow 7 Records with Missing pharmacyNumber

Use this query to identify Workflow 7 entries in `bestRxPrescriptionUpdateLog` where the `pharmacyNumber` field is empty. This is the second resolution path in [Issue 6](#6-thriftywhite-api-fail--missing-bestrx-workflow-7-status) — the workflow 7 log exists but is missing the `pharmacyNumber`, causing the TW fill request to fail.

```js
db.getCollection('bestRxPrescriptionUpdateLog').find({
  bestRxNumber: {
    $in: [
      'XXXXX',  // Replace with BestRx number(s) for affected orders
      'XXXXX'
    ]
  },
  workflowStatus: '7',
  'request.pharmacyNumber': { $eq: '' }
})
```

> **Usage:** Replace the `bestRxNumber` values with the BestRx numbers retrieved from the [Get RX Number from Order Number](#get-rx-number-from-order-number) query. If this query returns documents, the data fix PRs ([#571](https://github.com/phil-inc/ReportingScripts/pull/571/changes), [#583](https://github.com/phil-inc/ReportingScripts/pull/583/changes)) can be used as reference to patch `pharmacyNumber` for those records. If no documents are returned, the workflow 7 entry is missing entirely — flag to the PhilRx team.

---

## Reference Links

| Resource | Link |
|----------|------|
| PP Issues Troubleshooting | [View Page](https://phildotus.atlassian.net/wiki/spaces/PE/pages/3073179652/PP+Issues+Troubleshooting) |
| One Time Action Sheet | [Open Sheet](https://docs.google.com/spreadsheets/d/194urzqhDq2jDHC3Ac0EceIcKQePmb-7OW_LYI2xd9IE/edit?gid=0#gid=0) |
| Workflow (Airflow) | [workflow.phil.us](https://workflow.phil.us) |
| Thanos — Update Tracking Details | [thanos.phil.us/tracking-details](https://thanos.phil.us/tracking-details) |
| PP Looker Report (API Failed) | [usephil.looker.com/looks/3142](https://usephil.looker.com/looks/3142) |
| ReportingScripts PR #567 — PP API status data fix | [View PR](https://github.com/phil-inc/ReportingScripts/pull/567/changes) |
| ReportingScripts PR #571 — TW workflow 7 data fix | [View PR](https://github.com/phil-inc/ReportingScripts/pull/571/changes) |
| ReportingScripts PR #583 — TW workflow 7 data fix | [View PR](https://github.com/phil-inc/ReportingScripts/pull/583/changes) |
| ReportingScripts PR #597 — Retail vs Consignment data fix | [View PR](https://github.com/phil-inc/ReportingScripts/pull/597/changes) |
| ReportingScripts PR #603 — Retail vs Consignment data fix | [View PR](https://github.com/phil-inc/ReportingScripts/pull/603/changes) |
| FFE-2843 — PP API status permanent fix | [Jira](https://phildotus.atlassian.net/browse/FFE-2843) |
| FFE-2934 — notInPPQueue permanent fix | [Jira](https://phildotus.atlassian.net/browse/FFE-2934) |
| BRUN-5486 — FuzeRx callback errors | [Jira](https://phildotus.atlassian.net/browse/BRUN-5486) |
