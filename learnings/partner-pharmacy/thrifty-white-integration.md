---
title: Thrifty White (TW) Partner Pharmacy Integration
type: reference
created: 2026-02-12
updated: 2026-02-15
tags: [phil, partner-pharmacy, thrifty-white, integration, fulfillment, API]
---

# Thrifty White (TW) Partner Pharmacy Integration

## About Thrifty White

- **Employee-owned pharmacy chain** headquartered in Plymouth, MN
- Operates **90+ locations** across 6 states: MN, ND, SD, IA, MT, WI
- Focused on **rural Midwest** communities (5k-50k population)
- Services: prescriptions, long-term care, specialty, telepharmacy (8 stores)
- Founded 1957 (Thrifty Drug + White Drug merged 1985)

## TW's Role in Phil's Ecosystem

TW is a **national API partner pharmacy** — one of four API-integrated PPs alongside Truepill, Carepoint, and Albertsons.

### Key Characteristics vs Other Partners

| Aspect | Thrifty White | Truepill | Carepoint | Albertsons |
|--------|--------------|----------|-----------|------------|
| Coverage | **Uncovered only** | All types | All types | Covered + OCC3 |
| Cash/Consignment | Yes | Limited | Yes | No |
| Script Transfer | **API only** | API + Fax | API + Fax | API + Fax |
| Claim Check | **No** | Yes | Yes | Yes |
| HSA/FSA | **Does NOT accept** | Varies | Yes | Yes |
| PP Dash | **No PP Dash** | Only on API fail | For run insurance | For run insurance + shipping |
| API Capacity | **1 endpoint** (shipping) | 3 endpoints | 2 endpoints | 1 endpoint |
| Onboard Speed | ~1 month | Fast | Fast | ~3 months |
| Reimbursement | Provides reimbursement | No (third-party audit) | Provides | Capped payout |
| eBV Claim | Yes (uncovered) | No | No | No |

### Routing Priority
- TW gets **+5 routing score** when order is **out-of-pocket (OOP) or PA denied**
- For PA denied/OOP orders, TW is placed at the **top of the routing list**
- TW uses "Skip Transfer Pending" — never receives a transfer fax during Transfer Pending step
- Not filtered by distance (national partner)

---

## Architecture Overview

### API Communication Pattern

TW uses a **single REST endpoint** that returns **204 No Content**. All actual status updates come back via **webhooks** (async callbacks).

```
Phil → POST /philuswebservice/webresources/api/receive → TW (returns 204)
TW → POST /api/v1/thrifty/partners/{callback_type} → Phil (async webhooks)
```

**Authentication:** Basic Auth — `"Basic " + base64(username:password)`
- Config keys: `thriftywhite.apis.AuthUser.Value`, `thriftywhite.apis.AuthPass.Value`
- Callback security: IP whitelist (`thriftywhite.callback.ipAddress`) + API key header

---

## Codebase & Implementation

### File Structure

```
capi/service/partner/internal/thriftywhite/
  thriftywhite_action.go           # Task definitions + pspec action registration
  thriftywhite_transfer_and_fill.go # Fill & Ship request logic + data models
  thritywhite_refill_request.go    # Refill request handling (note: typo in filename)
  thriftywhite_discontinue_request.go # Discontinuation logic (3 types)
  thriftywhite_callback_handler.go # Webhook callback processing
  thriftywhite_task_handler.go     # Event-driven task creation
  thriftywhite_auth.go             # Basic Auth configuration
  thriftywhite_health.go           # Health check endpoints
  thriftywhite_shipping.go         # Shipping/tracking integration
  thriftywhite_util.go             # Utility functions + data models + constants

capi/controller/thriftywhite_rx_controller.go  # HTTP callback endpoints
capi/app/job/trigger_thrifty_white_requests.go # Batch trigger job
capi/adrs/fulfillment/thrifty-white-api-integration.md  # ADR
capi/adrs/fulfillment/automate-run-insurance.md  # Auto Run Insurance ADR
```

### Key Constants (`thriftywhite_util.go`)

```go
// Order attribute keys (new naming convention)
const (
    StockCheckStatusNew             = "thriftywhite_stockCheck_status"
    TransferAndFillRequestStatusNew = "thriftywhite_transferAndFill_status"
    RefillRequestStatusNew          = "thriftywhite_refill_status"
    DiscontinueRequestStatusNew     = "thriftywhite_discontinuePrescription_status"
    AwaitingCallbackStatusNew       = "thriftywhite_awaitingCallback_status"
    AwaitingStatusTransferAndFill   = "transferAndFill"
    AwaitingStatusRefill            = "refill"
    AwaitingStatusDiscontinue       = "discontinue"
    Completed                       = "COMPLETED"
    Started                         = "STARTED"
)

// Retry configuration
const (
    MAX_RETRY_COUNT                 = 2
    BASE_RETRY_WAIT_TIME_IN_MINUTES = 120  // 120min * retryCount
)

// Error types
const (
    ExpiredError      = "Expired"
    OutOfRefillsError = "Out of Refills"
    RxTransferredOut  = "Rx Transferred Out"
)
```

### Authentication Implementation (`thriftywhite_auth.go`)

```go
type Provider struct {
    common.APIKeyProvider
}

func AuthProvider() *Provider {
    return &Provider{APIKeyProvider: *common.SignatureBasedAuthProvider()}
}

func (p *Provider) GenerateAuthConfig(ctx context.Context, rx *data.Prescription,
    pConfig *data.PartnerAPIConfig) (*common.AuthConfig, error) {
    authKey := pconfig.GetString(pConfig.Auth.Params.AuthConfigKey)
    encodedKey := base64.StdEncoding.EncodeToString([]byte(authKey))
    return &common.AuthConfig{
        Header: map[string]string{
            "Authorization": "Basic " + encodedKey,
            "Content-Type":  "application/json",
        },
        URL: pconfig.GetString(pConfig.Auth.Params.UrlConfigKey),
    }, nil
}
```

### Config Singleton (`thriftywhite_util.go`)

```go
type ConfigInfo struct {
    TransferAndFillURL string `json:"transferAndFillURL" bson:"transferAndFillURL"`
    Uname              string `json:"uname" bson:"uname"`
    Pwd                string `json:"pwd" bson:"pwd"`
}

var config *ConfigInfo

func GetConfig() *ConfigInfo {
    if config != nil { return config }
    config = getConfigInfos()
    return config
}
```

### Request/Response Data Models (`thriftywhite_transfer_and_fill.go`)

```go
// Fill statuses
const (
    CallbackInitiated = "callback_initiated"
    Accepted          = "accepted"
    Filled            = "filled"
    Shipped           = "shipped"
    Error             = "error"
    Discontinued      = "discontinued"
)

type AddressInfo struct {
    Address1 string `json:"address_1" bson:"address1"`
    Address2 string `json:"address_2" bson:"address2"`
    City     string `json:"city" bson:"city"`
    State    string `json:"state" bson:"state"`
    ZipCode  string `json:"zip_code" bson:"zipCode"`
}

type InsuranceInfo struct {
    PlanName     string `json:"plan_name" bson:"planName"`
    PlanBin      string `json:"plan_bin" bson:"planBin"`
    PlanPCN      string `json:"plan_pcn" bson:"planPcn"`
    PlanGroup    string `json:"plan_group" bson:"planGroup"`
    CardholderID string `json:"cardholder_id" bson:"cardholderId"`
}

type TransferAndFillRequest struct {
    data.BaseData        `bson:",inline"`
    Status               string                    `json:"status" bson:"status"`
    ReferenceID          string                    `json:"reference_id" bson:"referenceId"`
    Note                 string                    `json:"note" bson:"note"`
    Prescription         *PrescriptionInfo         `json:"prescription"`
    PrescriptionTransfer *PrescriptionInfoTransfer `json:"prescription_transfer"`
    Prescriber           *PrescriberInfo           `json:"prescriber"`
    Payment              *PaymentInfo              `json:"payment"`
    Patient              *PatientInfo              `json:"patient"`
    FulFillmentDetail    *FulfillmentDetailInfo    `json:"fulfillment_detail"`
    Dispense             *DispenseInfo             `json:"dispense"`
}
```

### pspec Action Registration (`thriftywhite_action.go`)

```go
var actions = map[string]interface{}{
    "queue.thriftywhite.run_insurance.action":          executeThriftyWhiteAutoRunInsuraceAction,
    "queue.thriftywhite.stock_check.action":            executeThriftyWhiteStockCheckAction,
    "queue.thriftywhite.stock_check_completion.action": executeThriftyWhiteStockCheckCompletionAction,
    "queue.thriftywhite.filled.callback.action":        executeThriftyWhiteFilledCallback,
    "queue.thriftywhite.shipment.action":               executeThriftyWhiteShippedCallback,
    "queue.thriftywhite.discontinued.action":           executeThriftyWhiteDiscontinueAction,
    "queue.thriftywhite.transferback.action":           executeThriftyWhiteTransferbackAction,
    "queue.thriftywhite.transfer_out.action":           executeThriftyWhiteTransferOutAction,
    "onetime.action.addTWFilledAndShippedCallback":     addTWFilledAndShippedCallback,
    "thriftywhite.fillAndShip.action":                  sendThriftyWhiteFillAndShipAction,
    "queue.thriftywhite.fill_callback_check.action":    executeThriftyWhiteFillCallbackCheck,
}

func init() {
    for k, v := range actions {
        pspec.AddAction(k, v)
    }
    event.RegisterHandler(ThriftyWhiteTaskHandler{})
}
```

### Task Creation Logic (`thriftywhite_action.go`)

Key guards before creating a task:
```go
func createTask(ctx context.Context, rx *data.Prescription, taskType data.TaskType) error {
    // Guard 1: Auto-run insurance eligibility check
    if internal.IsTaskMatched(taskType, task.ThriftyWhiteRunInsurance) {
        isEligibleToCreateTask, err := isEligibleToCreateAutoRunInsuranceTask(ctx, rx, taskType)
        if !isEligibleToCreateTask || err != nil { return errors.New(...) }
    }
    // Guard 2: Must be in stock check column for stock check tasks
    if internal.IsTaskMatched(taskType, task.ThriftyWhiteStockCheck) && !rx.IsInStockCheckColumn() {
        return errors.New(...)
    }
    // Guard 3: EOY coverage check - skip discontinue for eRx reroutes
    if feature.IsEOYCoverageCheckEnabled() &&
       (task is Discontinue or TransferBack) && rx.CurrentOrder.IsRerouteViaErx() {
        return errors.New(...)
    }
    // Guard 4: Prevent duplicate tasks
    taskCount, _ := task.GetTaskCountByRxIDAndTaskType(ctx, rx, taskType)
    if taskCount > 0 { return errors.New(...) }
    // ... create and push task
}
```

### Controller / Webhook Endpoints (`thriftywhite_rx_controller.go`)

```go
func setThriftyWhiteIntegrationRoutes(ctx context.Context, c pweb.Controller) {
    c.Post("/api/v1/thrifty/partners/accept",       data.ThriftyWhiteCallbackAcceptRequest{}, handleThriftyCallbackForAccept)
    c.Post("/api/v1/thrifty/partners/error",         data.ThriftyWhiteCallbackErrorRequest{}, handleThriftyCallbackForError)
    c.Post("/api/v1/thrifty/partners/filled",        data.ThriftyWhiteCallbackFilledRequest{}, handleThriftyCallbackForFilled)
    c.Post("/api/v1/thrifty/partners/shipped",       data.ThriftyWhiteCallbackShippedRequest{}, handleThriftyCallbackForShipped)
    c.Post("/api/v1/thrifty/partners/dataentry",     data.DataEntryRequest{}, handleThriftywhiteDataEntryCallback)
    c.Post("/api/v1/thrifty/partners/batched",       data.BatchedRequest{}, handleThriftywhiteBatchedCallback)
    c.Post("/api/v1/thrifty/partners/transferback",  data.TransferBackRequest{}, handleThriftywhiteTransferBackCallback)
}
```

**Important pattern:** All callback handlers return `DataResponse("OK")` even on error (non-blocking). Errors are logged but don't fail the webhook response.

### Callback Auth Middleware (`thriftywhite_rx_controller.go`)

```go
func ThriftyWhiteAPIKeyAuth(e pweb.ErrorHandler, apiKey string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Step 1: IP whitelist check
            ip := pweb.GetRemoteIP(r)
            if ip != pconfig.GetString("thriftywhite.callback.ipAddress") {
                pweb.WriteError(w, pweb.UnAuthorized)
                return
            }
            // Step 2: API key from "ApiKey <key>" header format
            key, err := extractThriftyWhiteAPIKeyFromAuthHeader(r)
            if err != nil || key != apiKey {
                pweb.WriteError(w, pweb.UnAuthorized)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

### Discontinue Types (`thriftywhite_discontinue_request.go`)

```go
const (
    discontinueTransferType  = "discontinue"    // TW stops, order returns to Phil
    transferBackTransferType = "transfer_back"   // TW sends fax to origin pharmacy
    transferOutTransferType  = "transfer_out"    // Transfer to different pharmacy
)

type DiscontinuePrescriptionRequest struct {
    Status               string     `json:"status"`                // Always "transfer"
    Type                 string     `json:"type"`                  // One of the 3 types above
    ReferenceID          string     `json:"reference_id"`
    PartnerRxNumber      string     `json:"partner_rx_number"`
    TwRxNumber           string     `json:"tw_rx_number"`
    TransferToPharmacist string     `json:"transfer_to_pharmacist"`
    ToPharmacy           ToPharmacy `json:"to_pharmacy"`
}
```

### 24-Hour Missing Callback Safeguard (`thriftywhite_discontinue_request.go`)

Critical edge-case prevention:

```go
// IsFilledCallbackMissingButDataEntryExists checks if TW started processing
// but never sent the Fill callback
func IsFilledCallbackMissingButDataEntryExists(ctx context.Context, rx *data.Prescription) bool {
    dataEntryExists := IsDataEntryCallbackPresent(ctx, rx)
    if !dataEntryExists { return false }
    fc, err := getFilledCallbackByReferenceID(ctx, rx)
    return fc == nil  // DataEntry exists but Fill doesn't
}

// GenerateFillCallbackFromDataEntry creates a synthetic Fill callback
// using data from the DataEntry callback when TW didn't send one
func GenerateFillCallbackFromDataEntry(ctx context.Context, rx *data.Prescription) error {
    de, _ := FindDataEntryCallbackByReferenceID(ctx, rx.CurrentOrderID)
    filledRequest := data.ThriftyWhiteCallbackFilledRequest{
        ReferenceID:        de.ReferenceID,
        PartnerRxNumber:    de.PartnerRxNumber,
        PrescriptionNumber: de.PrescriptionNumber,
        // ... maps all fields from DataEntry to Fill
    }
    callbackLog := &CallbackRequest{ReferenceID: filledRequest.ReferenceID, Filled: &filledRequest}
    SaveCallback(ctx, callbackLog)
    rxlog.SaveInternalRxAPIComment(ctx, rx,
        "Fill callback auto-generated from DataEntry callback (TW didn't send Fill callback)", true)
    return nil
}
```

### Shipping Integration (`thriftywhite_shipping.go`)

Carrier detection priority:
1. Check `ShippingCarrier` field (FedEx, UPS, USPS, USP-PM)
2. Fallback: detect from tracking number pattern
3. Fallback: parse from `ShippingMethod` string prefix

After carrier detection:
- Register tracking with **Shippo** via `carrier.RegisterShipmentTracking()`
- Update `deliveryMilestone` (tracking number, URL, shipped date)
- If already delivered → move to delivered status automatically

### Insurance & Coupon Logic (`thriftywhite_util.go`)

```go
// addInsuranceAndCoupon attaches insurance and coupon info:
// - If NOT pay-out-of-pocket AND has insurance → insurance as primary, coupon as secondary
// - If no insurance → coupon as primary
```

---

## Complete Order Flow

### 1. First Fill (Transfer and Fill)

```
Routing → TW selected → Payment Authorized
  → ThriftyWhiteStockCheck task created
  → Stock check completed
  → ThriftyWhiteStockCheckCompletion task
  → Patient charged (if applicable)
  → SendFillAndShipRequest() → POST to TW API
  → Save thriftyWhiteTransferAndFill record (status: "callback_initiated")

TW processes prescription asynchronously...

Callbacks received:
  1. Accept → status: "accepted"
  2. DataEntry → TW started processing (intermediate)
  3. Filled → Rx number updated, insurance/payment milestones updated
  4. Shipped → tracking registered with Shippo, order confirmed shipped
```

### 2. Refill

```
RefillTriggered event
  → ThriftyWhiteRunInsurance task created
  → Auto run insurance (if eligible)
  → shouldSendRefillRequest() check
  → GetFillAndShipRefillRequest() builds refill schema
  → SendFillAndShipRefillRequest()
  → Same callback flow (Accept → Filled → Shipped)
```

**Refill schema rule:** If script was previously sent to TW, use refill schema with reference ID. If not, use fulfillment schema.

### 3. Discontinuation / Reroute

Three transfer types:
- **`discontinue`** — TW stops processing, order returns to Phil for reroute
- **`transfer_back`** — TW sends transfer back fax to origin pharmacy
- **`transfer_out`** — Transfer to a different pharmacy entirely

```
RerouteReasonsConfirmed event → ThriftyWhiteDiscontinue task
  → GetDiscontinueRequest() → SendDiscontinueRequest()
  → TransferBack callback
  → HandleDiscontinue() or TransferOutOfPhil()
```

---

## Event-Driven Task System

### Events That Trigger TW Tasks

| Event | Task Created | Purpose |
|-------|-------------|---------|
| `PaymentAuthorized` | ThriftyWhiteStockCheck | Start stock verification |
| `DashboardPhilRxTransferCompleted` | ThriftyWhiteRunInsurance | Auto-run insurance |
| `RefillTriggered` | ThriftyWhiteRunInsurance | Process refill insurance |
| `ThriftyWhiteStockCheckCompleted` | ThriftyWhiteStockCheckCompletion | Charge + send to TW |
| `RerouteReasonsConfirmed` | ThriftyWhiteDiscontinue | Send discontinue request |
| `DashboardTransferBack` | ThriftyWhiteTransferOut | Transfer back/out |

---

## Data Models & MongoDB Collections

### Collections

| Collection | Purpose |
|-----------|---------|
| `thriftyWhiteTransferAndFill` | First fill request records |
| `thriftyWhiteRefill` | Refill request records |
| `thriftyWhiteDiscontinuePrescription` | Discontinue request records |
| `thriftyWhiteWebhookCallbackLog` | All callback logs |
| `partnerPharmacyAPILogs` | Cross-partner API logs (also in Postgres) |

### Key Query Patterns for Debugging

```javascript
// Find TW callback logs by order
db.thriftyWhiteWebhookCallbackLog.find({
  "request.dataEntry.referenceId": "<order-id>"
})

// Find fill callback
db.thriftyWhiteWebhookCallbackLog.find({
  "request.fill.referenceId": "<rx-id>"
})

// Find shipped callback
db.thriftyWhiteWebhookCallbackLog.find({
  "request.shipped.referenceId": "<rx-id>"
})

// Find transfer and fill record
db.thriftyWhiteTransferAndFill.find({ "referenceId": "<rx-id>" })

// Find refill record
db.thriftyWhiteRefill.find({ "referenceId": "<rx-id>" })

// Find discontinue record
db.thriftyWhiteDiscontinuePrescription.find({ "rxId": "<rx-id>" })
```

### Postgres Queries

```sql
-- API logs for TW orders
SELECT order_number, pharmacy_name, request_type, has_error, request, response
FROM partner_pharmacy_api_logs
WHERE pharmacy_name = 'Thrifty White' AND order_number = '<order-number>';

-- Task queue for TW orders
SELECT created_date, updated_date, execution_time, meta->>'type' as type,
       status, order_number, meta
FROM task_queue
WHERE order_number = '<order-number>'
ORDER BY status;
```

### Order Attribute Tracking

| Attribute | Values | Purpose |
|-----------|--------|---------|
| `thriftywhite_transferAndFill_status` | STARTED, COMPLETED | Fill request status |
| `thriftywhite_refill_status` | STARTED, COMPLETED | Refill status |
| `thriftywhite_discontinuePrescription_status` | STARTED, COMPLETED | Discontinue status |
| `thriftywhite_awaitingCallback_status` | "transferAndFill", "refill", "discontinue" | Which callback is expected |
| `PartnerPharmacyAPIStatus` | COMPLETED, RETRY, ERROR | Overall API status |

---

## Error Handling & Retry Logic

### Retry Configuration
- **Max retries:** 2
- **Backoff:** 120 minutes * retryCount (120min, 240min)
- **Retryable errors:** 500, 502, 503, 504, timeout, context deadline exceeded

### Auto Run Insurance Automation

Feature flag: `IsAutoRunInsuranceEnabled`
Function: `ShouldAutoRunClaim()` in `app/ppdash/ppaction/pharmacy_auto_run_claim.go`

**Validation rules that fail automation:**
- No WAC price, required fields empty, DOS/qty mismatch
- Coupon applied but no coupon attached, DAC is 0
- Primary reimbursement > $0 but claim rejected
- Order is in rerun insurance, claim empty/invalid
- Single checkout claim attached, order in Rx transfer

---

## Common Issues & Troubleshooting

### Recurring Bug Categories (from Jira)

1. **Stuck orders in Fill & Ship** — TW not sending callbacks
2. **Expired scripts sent to TW** — Old Rx sent instead of updated
3. **Missing BestRx record** — "missing valid bestRx record for api call, workflow status 7"
4. **Incorrect auto-discontinue** — Fired before fill callback (24hr safeguard exists)
5. **Wrong program details sent** — Incorrect program in API request
6. **Reroute timing issues** — Reroute before transfer back callback
7. **Stock outage charging** — Patient charged before stock verified
8. **Out of refills** — TW has no remaining refills
9. **PO Box delivery issues** — TW shipping to PO boxes
10. **Caremark reroute issues** — Caremark orders incorrectly at TW

### Debugging Workflow

1. **Check Rx comments** on Ops Dashboard for API error messages
2. **Query MongoDB** `thriftyWhiteWebhookCallbackLog` for callback history
3. **Query Postgres** `partner_pharmacy_api_logs` for request/response data
4. **Check Grafana** — Label filters: `app: capi_task`, `environment: phil_prod`, search by order number
5. **Check task_queue** in Postgres for failed/errored tasks
6. **Check event history** via Admin > Dev Ops > Rx History

### OneTime Job Recovery

| Action Key | Purpose |
|-----------|---------|
| `thriftywhite.fillAndShip.action` | Retrigger fill and ship |
| `queue.thriftywhite.discontinued.action` | Retrigger discontinue |

**Process:** Load order numbers to Google Sheet → Trigger `ONE_TIME_JOB_LOADER` job
**Auto-process:** Trigger `PP_FAILURE_SHEET_GENERATION` → then `ONE_TIME_JOB_LOADER`

### Data Fix Tools
- **Thanos:** https://thanos.phil.us/order-state — Update Rx/Order state
- **ReportingScripts** — Multiple TW-specific fix scripts exist

---

## ReportingScripts for TW Issues

```
scripts/thrifty-white-urgent-bugs-correction.js
scripts/thrifty-white-caremark-reroute-fix.js
scripts/thrifty-white-caremark-issue-monitoring.js
scripts/thriftywhite-shipped-callback-deliverymilestone.js
scripts/update-TW-missing-pharmacy-bestrxupdatelog.js
scripts/update-TW-failed-workflowstatus-to-success.js
scripts/tw-bestrx-workflow-status-fix.js
scripts/tw-callback-as-a-task-issue.sql
scripts/tw-delete-record-for-reroute.js
scripts/tw-discontinue-fix.js
scripts/tw-filled-reference-id-wrong.js
scripts/tw-missing-callback-fix.js
scripts/tw-reroute-fix-march-12.js
scripts/tw-thea-consignment-move.js
scripts/tw-update-delivery-milestone.js
scripts/tw-rxnumber-update-fix.js
scripts/fulfillment/thrifty-white-identify-incorrect-reroute.sql
```

---

## Quick Reference: When Things Go Wrong

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Order stuck in Fill & Ship | Missing TW callback | Check `thriftyWhiteWebhookCallbackLog`, retrigger via OneTime Job |
| "missing valid bestRx record" | Transfer not completed in BestRx | Check BestRx workflow status, data fix via Thanos |
| Order auto-discontinued incorrectly | Fill callback never received | 24hr check should create synthetic callback; if not, manual retrigger |
| Wrong Rx sent to TW / Expired | Refill sent without updated dates after annual renewal | Proactive fix in `shouldProcessRefillRequest()` compares BestRx DateWritten vs last TransferAndFill WrittenDate |
| Payment charged but no fill | Stock outage at TW | Monitor stock status, consider moving payment AFTER stock check |
| Caremark order at TW | Routing logic issue | TW only for uncovered; check routing score calculation |
| API error: Out of Refills | TW has no remaining refills | Need new Rx from doctor, trigger refill authorization |
| Callback IP rejected | TW IP changed | Update `thriftywhite.callback.ipAddress` config |

---

## Key Confluence Pages

- [TW API Integration Workflow](https://phildotus.atlassian.net/wiki/spaces/PE/pages/2677866497)
- [TW API Integration Tasks](https://phildotus.atlassian.net/wiki/spaces/PE/pages/2499510298)
- [PP Issues Troubleshooting](https://phildotus.atlassian.net/wiki/spaces/PE/pages/3073179652)
- [API Error Messages](https://phildotus.atlassian.net/wiki/spaces/PP/pages/2637463557)
- [Pharmacy Routing Logic](https://phildotus.atlassian.net/wiki/spaces/PP/pages/2512650277)
- [Partner Pharmacy Routing Settings](https://phildotus.atlassian.net/wiki/spaces/PP/pages/2801532979)
- [Nationals Partner Review](https://phildotus.atlassian.net/wiki/spaces/PP/pages/2727411713)
- [ThriftyWhite API Documentation](https://phildotus.atlassian.net/wiki/spaces/DI/pages/3202449463)

## ADRs

- `capi/adrs/fulfillment/thrifty-white-api-integration.md` — Main TW integration ADR
- `capi/adrs/fulfillment/automate-run-insurance.md` — Auto run insurance for TW
- `capi/adrs/fulfillment/pp-api-documentation-index.md` — API endpoint index

## External References

- [Thrifty White Website](https://www.thriftywhite.com)
- [API Schema Sheet](https://docs.google.com/spreadsheets/d/1sEv1oxiwHZECzMQgz2QYTzc_JocnUIaY4tqLp4k65qA)
- [Flowchart (Lucidchart)](https://lucid.app/lucidchart/97c3daee-97f4-43d0-8159-9606753cb607)

---

## Update — 2026-02-15: Refill Expired Rx Root Cause (BRUN-5368)

### The Bug
When a patient's Rx is renewed (annual), Phil sends a **Refill** request instead of a new **Transfer & Fill**. The `RefillRequest` struct has **no prescription dates** — no `DateWritten`, no `ExpirationDate`. TW validates against stale dates from the original transfer and rejects as "Expired."

### Struct Comparison
| Field | TransferAndFillRequest | RefillRequest |
|-------|----------------------|---------------|
| Prescription.ExpirationDate | Yes | **No** |
| PrescriptionTransfer.WrittenDate | Yes | **No** |
| Payment | Yes | Yes |
| Patient | Yes | Yes |
| Dispense | Yes | Yes |

### Why the Existing Check Is Insufficient
`hasSendNewTransferValidationErrorCallback()` in `thriftywhite_util.go:378` is **reactive** — it queries `thriftyWhiteWebhookCallbackLog` for past "Expired"/"Out of Refills" error callbacks. This means:
1. First refill after renewal: TW rejects (no prior error to detect)
2. Second attempt: reactive check catches it, forces new Transfer & Fill
3. Result: one wasted cycle, delayed order, ops ticket

### Fix (Planned)
Add **proactive** date comparison in `shouldProcessRefillRequest()`:
- Compare `bestRxLog.Request.DateRxWritten` with last `TransferAndFill.Request.PrescriptionTransfer.WrittenDate`
- If dates differ → new Rx detected → return false (force new Transfer & Fill)
- Uses existing `FindTransferAndFillByRxID()` — no new DB queries

### Related
- Ticket: [[BRUN-5368]]
- Session: [[session-2026-02-15-1800]]
- Bug category #2 in "Recurring Bug Categories" above
