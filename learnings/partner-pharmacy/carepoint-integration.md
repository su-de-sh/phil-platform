---
title: Carepoint Partner Pharmacy Integration
date: 2026-02-12
tags: [phil, partner-pharmacy, carepoint, integration, fulfillment, api, troubleshooting]
type: knowledge
status: active
---

# Carepoint Partner Pharmacy Integration

## About Carepoint

Carepoint Pharmacy is a full-service independent specialty pharmacy headquartered in **Schaumburg, Illinois**. They operate 6 pharmacy locations across the US (Florida, Georgia, Indiana, Ohio, Texas) and serve patients in all 50 states. They are **URAC accredited** and focus on specialty medications for complex conditions.

**Key contacts:**
- API contact: Brian Prigge <bprigge@carepointrx.com>
- PPM: John Pergiel

---

## Architecture Overview

### Integration Type
- **API + Fax** (dual transfer methods)
- **RESTful API** hosted on Azure API Management
- **Authentication**: API Key via `Ocp-Apim-Subscription-Key` header
- **Callback Auth**: `Authorization: ApiKey {key}` header

### Capabilities (vs Other Partners)

| Feature | Carepoint | TW | Truepill | Albertsons |
|---------|-----------|-----|----------|------------|
| Coverage | All types | Uncovered only | All types | Covered & OCC3 |
| Cash/Consignment | Yes | Yes | Yes (no new consignment) | No |
| B1 Claim Check | Yes | No | Yes | Yes |
| Script Transfer | API & Fax | API only | API & Fax | API & Fax |
| PP Dash Use | Run insurance | No PP Dash | Only on API fail | Run insurance + shipping |
| HSA/FSA | Yes | No | Yes | Yes |
| Patient Consent | Custom language required | Standard | Standard | Standard |
| Reimbursement | Yes | Yes | No (3rd party audit) | No (capped payout) |
| Programs | All | All | All | One program |
| Onboarding Speed | Fast | Medium (~1 month) | Fast | Slow (~3 months) |

---

## Complete API Endpoints

### Phil -> Carepoint (Outbound)

| # | Endpoint | Method | Purpose |
|---|----------|--------|---------|
| 1 | `/RxTransfer/Transfer/Prescription/{patientMRN}` | POST | Transfer prescription |
| 2 | `/Patient/MedicationHistory/{patientMRN}` | GET | Get CarepointRxID for B1 claims |
| 3 | `/Billing/BillPrescription` | POST | Submit B1 insurance claim |
| 4 | `/Billing/ReverseClaim/{claimId}` | POST | Reverse a rejected claim |
| 5 | `/Refill/RxId/{rxId}` | POST | Request refill |

### Carepoint -> Phil (Inbound Webhook)

| Endpoint | Auth | Purpose |
|----------|------|---------|
| `POST /api/v1/carepoint/shipment-tracking` | `ApiKey` header | Shipping callback with tracking info |

**API Docs**: https://cp-stage.developer.azure-api.net/api-details#api=cphub-partner-api

---

## Codebase & Implementation

### File Structure

```
capi/service/partner/internal/carepoint/
  carepoint_action.go          - pspec actions & task registration (~200 lines)
  carepoint_auth.go            - API key auth provider
  carepoint_b1_claim.go        - B1 claim submission (~1400 lines, core logic)
  carepoint_direct_transfer.go - Prescription transfer + data models (~300 lines)
  carepoint_health.go          - Health check endpoint
  carepoint_run_insurance.go   - Insurance claim data transformation
  carepoint_segmented_order.go - Cohort tracking (covered/uncovered)
  carepoint_shipping.go        - Shipping callback handler (~200 lines)
  carepoint_transformer.go     - Request/response transformation
  carepoint_type.go            - API response type definitions
  carepoint_util.go            - Utilities, error parsing, known errors

capi/controller/carepoint_rx_controller.go  - Webhook endpoints
capi/app/job/carepoint_data_feed_from_ftps_to_philS3.go  - Daily FTPS data sync
capi/templates/config-templates/partner/carepoint.json  - Partner config
capi/adrs/fulfillment/carepoint-api-integration.md  - ADR document
```

### Key Constants & Enums (`carepoint_direct_transfer.go`)

```go
const centralPharmacyNPI = "1598013864"

var supportedLayouts = []string{"2006-01-02", time.RFC3339}

// Refill status codes from Carepoint
type RefillStatusCode string
const (
    Refillable        RefillStatusCode = "Refillable"
    AutoRefillable    RefillStatusCode = "AutoRefillable"
    NonRefillable     RefillStatusCode = "NonRefillable"
    Suspended         RefillStatusCode = "Suspended"
    TransferOut       RefillStatusCode = "TransferOut"
    OnHold            RefillStatusCode = "OnHold"
    Canceled          RefillStatusCode = "Canceled"
    Expired           RefillStatusCode = "Expired"
    AwaitingInsurance RefillStatusCode = "AwaitingInsurance"
)

// Delivery codes
type DeliveryCodeEnum string
const (
    Standard          DeliveryCodeEnum = "Standard"
    Overnight         DeliveryCodeEnum = "Overnight"
    TwoDay            DeliveryCodeEnum = "TwoDay"
    USPSPriority      DeliveryCodeEnum = "USPSPriority"
)

// Order statuses from Carepoint
type OrderStatus string
const (
    OrderStatusError                      OrderStatus = "Error"
    OrderStatusCreated                    OrderStatus = "Created"
    OrderStatusProcessing                 OrderStatus = "Processing"
    OrderStatusShipped                    OrderStatus = "Shipped"
    OrderStatusCanceled                   OrderStatus = "Canceled"
    OrderStatusAwaitingPriorAuthorization OrderStatus = "AwaitingPriorAuthorization"
)

// B1 Claim statuses
const (
    Open           = "open"
    Failed         = "failed"
    Reversed       = "reversed"
    ReversalFailed = "reversal_failed"
)

// Claim types
const (
    PrimaryClaimType   = "Primary"
    SecondaryClaimType = "Secondary"
)
```

### pspec Action Registration (`carepoint_action.go`)

```go
var actions = map[string]interface{}{
    "queue.carepoint.update_missing_tracking_number.action": executeCarepointMissingTrackingNumberAction,
    "queue.carepoint.handle_shipping_callback.action":       executeCarepointShippingCallbackAction,

    // Standard Actions
    "carepoint.transfer.prescriptionAction":            sendCarepointPrescriptionTransferAction,
    "carepoint.runInsurance.action":                    sendCarepointRunInsuranceAction,
    "carepoint.action.onRunInsuranceErrorResponse":     onErrorRunInsuranceResponseAction,
    "carepoint.action.onRunInsuranceConfirmedResponse": onConfirmedRunInsuranceResponseAction,
}

func init() {
    for k, v := range actions {
        pspec.AddAction(k, v)
    }
}
```

### Task Creation (`carepoint_action.go`)

```go
func CreateCallbackTask(ctx context.Context, rx *data.Prescription,
    taskType data.TaskType, callbackReq interface{}) error {
    // Guard 1: Skip paused/archived prescriptions
    if rx.IsPausedArchived() { return nil }

    // Guard 2: Prevent duplicate tasks
    taskCount, _ := task.GetTaskCountByRxIDAndTaskType(ctx, rx, taskType)
    if taskCount > 0 { return errors.New("already exists") }

    // Create task with callback data in attributes
    attr := map[string]interface{}{
        "taskType": taskType.Str(),
        "callback": callbackReq,
    }
    dt, _ := task.PrepareTask(ctx, rx, taskType, attr)
    return task.PushToQueue(ctx, dt)
}
```

### Transfer Request/Response Models (`carepoint_direct_transfer.go`)

```go
type TransferRequest struct {
    Prescriber        Prescriber        `json:"prescriber"`
    Patient           Patient           `json:"patient"`
    SendingPharmacy   SendingPharmacy   `json:"sendingPharmacy"`
    ReceivingPharmacy ReceivingPharmacy `json:"receivingPharmacy"`
    Prescription      Prescription      `json:"prescription"`
}

type TransferResponse struct {
    Prescription *CPrescription `json:"prescription" bson:"prescription"`
    Claim        *ClaimResponse `json:"claim" bson:"claim"`
}

type CPrescription struct {
    StoreID                int    `json:"storeID"`
    RxNumber               int    `json:"rxNumber"`
    RfNumber               int    `json:"rfNumber"`
    BillingReferenceNumber string `json:"billingReferenceNumber"`
    // ... many more fields
}

// Transfer data model saved to MongoDB
type Transfer struct {
    data.BaseData `bson:",inline"`
    Request       *TransferRequest  `json:"request" bson:"request"`
    Response      *TransferResponse `json:"response" bson:"response"`
    RxNumber      string            `json:"rxNumber" bson:"rxNumber"`
    RxID          string            `json:"rxId" bson:"rxId"`
    OrderNumber   string            `json:"orderNumber" bson:"orderNumber"`
    OrderID       string            `json:"orderId" bson:"orderId"`
    PatientID     string            `json:"patientId" bson:"patientId"`
}
func (t Transfer) CollectionName() string { return "carepointNewTransfer" }
```

### Request Transformation (`carepoint_transformer.go`)

```go
func transformToCarepointRequestPayload(ctx context.Context, rx *data.Prescription,
    req *common.TransferRequest) (*TransferRequest, error) {
    // Maps Phil's standard request to Carepoint's format
    transformedReq := &TransferRequest{
        Prescriber: Prescriber{...},
        Patient: Patient{
            // Allergies default to ["none"] if empty
            Allergies: formatAllergies(patient.AllergyDetails.Allergies),
            // Phone: adds "+1" prefix if missing
            PhoneNumber: formatPhoneNumber(ctx, patient.ContactInfo.PhoneNumber),
        },
        ReceivingPharmacy: ReceivingPharmacy{
            Name:       "Carepoint Pharmacy",
            PharmacyID: centralPharmacyNPI,  // "1598013864"
            Pharmacist: "Bhavesh Patel",
        },
        Prescription: Prescription{
            PrescribedNDC: ndc.Sanitize(prescription.DispensedNDC),
            RefillsLeft:   prescription.RefillsRemaining + 1,  // CP expects total including original
            DAW:           prescription.DawCode == 1,
        },
    }
    // Non-prod overrides for testing
    if !util.IsProd() {
        transformedReq.Prescription.PrescribedNDC = "80610013060"
        transformedReq.Prescriber.NPI = "1417920810"
    }
    return transformedReq, nil
}
```

### B1 Claim Models (`carepoint_b1_claim.go`)

```go
type BillingRequest struct {
    Insurance         InsuranceInfo `json:"insurance"`
    Overrides         []OverrideInfo
    PAOverride        string
    PATypeCode        string
    ClarificationCode interface{}
    TSN               string
    UACOverride       string
}

type InsuranceInfo struct {
    IDNumber    string `json:"idNumber"`
    GroupNumber string `json:"groupNumber"`
    BIN         string `json:"bin"`
    PCN         string `json:"pcn"`
    PersonCode  string `json:"personCode"`
}

type ClaimResponse struct {
    ID                     int32   `json:"id"`
    TransmissionID         int32   `json:"transmissionId"`
    RxNumber, RfNumber     int32
    BillingReferenceNumber string
    TransactionStatus      string  // "P" (Paid), "R" (Rejected), "D" (Denied)
    ResponseStatus         string  // "P", "R", "D"
    TotalPriceSubmitted    float32
    Copay, PatientPay      float32
    Adjudicated, PlanPaid  float32
    EVoucherPaid           float32
    RejectCode             string
    RejectCodeList         []string
    ApprovalCodeList       []string
    // MPPP fields
    OtherPayerIdQualifier  string
    OtherPayerId           string
    OtherPayerPcn          string
    OtherPayerGroupId      string
    OtherPayerCardholderId string
    // ... 40+ financial fields total
}

// B1 claim log saved to MongoDB
type SubmitB1ClaimLog struct {
    data.BaseData                `bson:",inline"`
    Request                      *BillingRequest `json:"request" bson:"request"`
    Response                     *ClaimResponse  `json:"response" bson:"response"`
    RxID                         string          `json:"rxId" bson:"rxId"`
    PhilOrderNumber              string          `json:"philOrderNumber" bson:"philOrderNumber"`
    Status                       string          // "open", "failed", "reversed", "reversal_failed"
    CarepointRxID                string          `json:"carepointRxId" bson:"carepointRxId"`
    ClaimType                    string          // "Primary" or "Secondary"
    IsDuplicateRejectionCode     bool
}
func (b SubmitB1ClaimLog) CollectionName() string { return "carepointSubmitB1ClaimLog" }
```

### B1 Claim Eligibility (`carepoint_b1_claim.go`)

```go
func EvaluateClaimEligibility(ctx context.Context, rx *data.Prescription) error {
    if rx.CurrentOrder.IsReplacementOrder {
        return errors.New("Unable to process replacement orders")
    }
    if !rx.IsInRunInsuranceColumn() {
        return errors.New("not in run insurance column")
    }
    if rxprocess.IsRerunInsuranceFromDashboard(ctx, rx) {
        return errors.New("rerun insurance from dashboard")
    }
    eligible, err := checkRunInsuranceEligibility(ctx, rx)
    // checkRunInsuranceEligibility verifies:
    // - No recent B1 claims within 5 minutes
    // - Not exceeding 5 B1 claims per day
    if !eligible { return errors.New("not eligible") }
    return nil
}
```

### B1 Claim Processing Flow (`carepoint_b1_claim.go`)

```go
// Covered flow
func processClaims(ctx context.Context, rx *data.Prescription, ...) error {
    // 1. Send Primary claim
    primaryClaim, err = sendClaim(ctx, rx, config, PrimaryClaimType, req, logs, true)
    if primaryClaim == nil || primaryClaim.hasRejection(ctx, rx) { return nil }

    // 2. Check e-voucher (abort if found)
    if primaryClaim.hasEVoucherPaid(ctx, rx) {
        return fmt.Errorf("e-voucher found on primary claim")
    }

    // 3. Optionally send Secondary (coupon) claim via pspec rule
    resp, _ := pspec.ResolveProcessKey("automation.carepoint.run_occ8_claim", rx)
    if cast.ToBool(resp) {
        secondaryClaim, err = sendClaim(ctx, rx, config, SecondaryClaimType, ...)
    }

    // 4. Check for "D" (Denied) status - cannot process further
    if primaryClaim.ResponseStatus == "D" || secondaryClaim.ResponseStatus == "D" {
        return errors.New("response status is D, cannot process insurance")
    }
    return nil
}

// Uncovered flow
func handleUncoveredClaim(ctx context.Context, rx *data.Prescription, ...) error {
    // 1. Generate/attach dummy claim
    // 2. Check coupon eligibility
    if (couponApplied || couponEligible) {
        primaryClaim, _ := sendClaim(ctx, rx, config, PrimaryClaimType, ...)  // ignored
        secondaryClaim, _ := sendClaim(ctx, rx, config, SecondaryClaimType, ...)
        // Process if approved
    } else {
        claim.RemoveAttachedClaim(ctx, rx, ...)  // Remove dummy
    }
    // 3. Request new refill if needed
    getLatestCarepointRxID(ctx, rx)
    return nil
}
```

### Claim Rejection Handling (`carepoint_b1_claim.go`)

```go
func handleClaimRejection(ctx context.Context, rx *data.Prescription,
    resp *ClaimResponse, b1Log *SubmitB1ClaimLog, claimType string, agentID string) (*ClaimResponse, error) {
    // 1. Reverse the claim
    reverseB1Claim(ctx, rx, resp.ID)

    // 2. Check if same as previous rejection (prevent loops)
    oldRejectionCodes := getLatestB1ClaimLogRejectionCodes(ctx, rx)
    if resp.isSameToPreviousB1ClaimRejection(oldRejectionCodes) {
        b1Log.IsDuplicateRejectionCode = true
        return nil, nil  // Skip re-processing
    }

    // 3. Handle the insurance exception
    handleInsuranceException(ctx, rx, resp, claimType)
    // Routes to ppdash.ProcessInsuranceExceptionByCode()
    // Priority: Code 79 > PA codes (75, MR, 70, 608, 569, AC) > others
    return resp, nil
}
```

### MPPP Detection (`carepoint_b1_claim.go`)

```go
func (c *ClaimResponse) isMPPPPayer() bool {
    return c.ResponseStatus == "P" &&
           c.OtherPayerId != "" &&
           strings.Contains(strings.ToLower(c.OtherPayerPcn), "mppp")
}
```

### Shipping Types (`carepoint_type.go`)

```go
type CarepointOrderResponse struct {
    ID      int    `json:"id"`
    Created string `json:"created"`
    RxRfs   string `json:"rxRfs"`
}

type ShippingDetails struct {
    TrackingNumber          string `json:"trackingNumber"`
    ServiceType             string `json:"serviceType"`     // Used for carrier detection
    TrackingURL             string `json:"trackingUrl"`
    Delivered               bool   `json:"delivered"`
    AnticipatedDeliveryDate string `json:"anticipatedDeliveryDate"`
    ActualDeliveryDate      string `json:"actualDeliveryDate"`
    Address1, City, State, Zip string
    PackageType             string `json:"packageType"`
}
```

### Shipping Data Model (`plib/data/pharmacy.go`)

```go
type CarepointShippingLineItem struct {
    ContactName     string `json:"contactName" bson:"contactName"`
    Address1        string `json:"address1"`
    TrackingNumber  string `json:"trackingNumber"`
    GlobalRx        string `json:"globalRx"`    // Format: "PHIL-{original-rx-number}"
    TotalPrice      string `json:"totalPrice"`
    PaidByPlan1     string `json:"paidByPlan1"`
    CashPaid        string `json:"cashPaid"`
    ShipDate        string `json:"shipDate"`
    RxNbr           string `json:"rxNbr"`
    Ndc             string `json:"ndc"`
    DrugName        string `json:"drugName"`
    DocNPI          string `json:"docNpi"`
    PharmacyNPI     string `json:"pharmacyNpi"`
    Carrier         string `json:"carrier"`
}

type CarepointTrackingShipmentLog struct {
    data.BaseData `bson:",inline"`
    Callback      *CarepointShippingLineItem `json:"callback" bson:"callback"`
    RawData       interface{}                `json:"rawData" bson:"rawData"`
    // + error tracking fields
}
func (t CarepointTrackingShipmentLog) CollectionName() string { return "carepointTrackingShipmentLog" }
```

### Shipping Callback Handler (`carepoint_shipping.go`)

```go
func HandleCarepointShippingCallback(ctx context.Context,
    req *data.CarepointShippingLineItem, rawBody interface{}) error {
    // 1. Save raw callback log
    apiLog := new(data.CarepointTrackingShipmentLog)
    apiLog.Callback = req
    apiLog.RawData = rawBody
    SaveShipmentTrackingLog(ctx, apiLog)

    // 2. Find matching prescriptions
    rxs := GetRxsToUpdateShippingInfo(ctx, req)
    if len(rxs) == 0 { return errors.New("no prescription found") }

    // 3. Create callback tasks for each matched Rx
    for _, rx := range rxs {
        CreateCallbackTask(ctx, rx, task.CarepointShipmentCallback, req)
    }
    return nil
}

func GetRxsToUpdateShippingInfo(ctx context.Context, s *data.CarepointShippingLineItem) []*data.Prescription {
    originalRxNumber := strings.Replace(s.GlobalRx, "PHIL-", "", -1)

    // Priority 1: Match by GlobalRx (original rx number)
    rxs, _ := prescription.FindAllByOriginalRxNumber(ctx, originalRxNumber)

    // Priority 2: Fallback to RxNbr (claim rx number)
    if len(rxs) == 0 && s.RxNbr != "" {
        rx, _ := prescription.FindByClaimRxNumber(ctx, s.RxNbr)
        // ... also FindAllByRxNumber
    }

    // Filter: must be Carepoint, validate NDC match
    for _, rx := range rxs {
        if !rx.CurrentOrder.PartnerPharmacy.IsCarePoint() { continue }
        // NDC exceptions for Winlevi Companion and Axsome Auvelity
        if !data.IsSameMedicationNDC(rx.DispensedNDC, s.Ndc) &&
           !rx.IsProgram(data.WinleviCompanion) && !rx.IsProgram(data.AxsomeAuvelity) {
            // Log mismatch alert
            continue
        }
    }
    return filteredRxs
}
```

### Segmented Order Tracking (`carepoint_segmented_order.go`)

```go
type SegmentedOrder struct {
    data.BaseData `bson:",inline"`
    RxID          string `json:"rxId" bson:"rxId"`
    OrderNumber   string `json:"orderNumber" bson:"orderNumber"`
    ProgramName   string `json:"programName" bson:"programName"`
    CoverageType  string `json:"coverageType" bson:"coverageType"`  // "covered" or "uncovered"
}
func (so SegmentedOrder) CollectionName() string { return "carepointSegmentedOrder" }
```

### Controller / Webhook Endpoint (`carepoint_rx_controller.go`)

```go
func setCarepointIntegrationRoutes(ctx context.Context, c pweb.Controller) {
    c.Post("/api/v1/carepoint/shipment-tracking",
        data.CarepointShippingLineItem{}, handleCarepointShipmentTracking)
}

func handleCarepointShipmentTracking(w http.ResponseWriter, r *http.Request) pweb.Response {
    req := pweb.RequestBody(r).(*data.CarepointShippingLineItem)
    err := partner.HandleCarepointShippingCallback(r.Context(), req, pweb.RequestBody(r))
    if err != nil { return pweb.ErrorResponse(err) }
    return pweb.DataResponse("OK")
}
```

### Callback Auth Middleware (`carepoint_rx_controller.go`)

```go
func CarepointAPIKeyAuth(ctx context.Context, e pweb.ErrorHandler, apiKey string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            // Extract "ApiKey <key>" from Authorization header
            key, err := extractCarepointAPIKeyFromAuthHeader(r)
            if err != nil || key != apiKey {
                pweb.WriteError(w, pweb.UnAuthorized)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```

### FTPS Data Sync Job (`carepoint_data_feed_from_ftps_to_philS3.go`)

```go
var ftpsSrcFile = "./Phil Shipped And Sales Detail.csv"
var carepointPrefix = "carepoint-shipped-and-sales"
var tableName = "carepoint_shipped_sales"

type CarepointCsvData struct {
    StoreName        string    `json:"store_name"`
    ProgramName      string    `json:"program_name"`
    BillDate         time.Time `json:"bill_date"`
    RxNumber         string    `json:"rx_number"`
    DrugName         string    `json:"drug_name"`
    NDC              string    `json:"ndc"`
    Dispensed        float64   `json:"dispensed"`
    TotalPrice       float64   `json:"total_price"`
    Cost             float64   `json:"cost"`
    PatientPay       float64   `json:"patient_pay"`
    PrimaryPayment   float64   `json:"primary_payment"`
    SecondaryPayment float64   `json:"secondary_payment"`
    VoucherPaid      float64   `json:"voucher_paid"`
    PrimaryIns       string    `json:"primary_ins"`
    PrimaryBin       string    `json:"primary_bin"`
    ClaimStatus      string    `json:"claim_status"`
    RejectionCodes   []string  `json:"rejection_codes,omitempty"`
    TrackingNumber   string    `json:"tracking_number"`
    Carrier          string    `json:"carrier"`
    // ... 46 total fields
}

// Job name: "CAREPOINT_DATA_FROM_FTPS_TO_PHILS3"
// Config: carepoint.ftps.username, carepoint.ftps.password, carepoint.ftps.server
```

### Known Errors (`carepoint_util.go`)

```go
var knownErrors = []string{
    "There are unshipped refills that already exist for this prescription",
    "e-voucher found on primary claim",
    "Prescription cannot be filled. No remaining quantity",
}
```

### Partner Config Template (`carepoint.json`)

```json
{
    "partnerName": "Carepoint Pharmacy",
    "pharmacyNPIs": ["1598013864"],
    "apiConfigs": [
        {
            "apiType": "prescriptionTransfer",
            "isCallbackExpected": true,
            "requestor": "carepoint.transfer.prescriptionAction",
            "onConfirmedResponse": "standard.pp_api_action.onTransferConfirmedResponse",
            "onErrorResponse": "standard.pp_api_action.onTransferErrorResponseByType"
        },
        {
            "apiType": "runClaim",
            "requestor": "carepoint.runInsurance.action",
            "onConfirmedResponse": "carepoint.action.onRunInsuranceConfirmedResponse",
            "onErrorResponse": "carepoint.action.onRunInsuranceErrorResponse"
        }
    ]
}
```

### pspec Facts

```go
// Registered in pspec
"is_carepoint_pp"                        → Check if Rx is at Carepoint
"is_latest_carepoint_claim_approved"     → Check latest claim status
"latest_carepoint_insurance_claim_price" → Get latest claim price
"is_carepoint_mppp_payer_exist"          → Check for MPPP payer
```

### Feature Flags

- `automation.carepoint.run_occ8_claim` - Enable OCC8 (coupon) claim for covered Rx
- `carepoint.uncovered.coupon.eligible.check` - Enable coupon eligibility for uncovered Rx

---

## Complete Order Flow

### Phase 1: Transfer
1. Order enters fulfillment, routed to Carepoint
2. **pspec action**: `carepoint.transfer.prescriptionAction`
3. Phil sends `POST /RxTransfer/Transfer/Prescription/{patient-id}`
4. Receiving pharmacy always: **"Carepoint Pharmacy"**, NPI: **1598013864**
5. On success: returns `CarepointRxID`, `RxNumber`, `OrderNumber`
6. Logged to MongoDB: `carepointNewTransfer`
7. Card enters **5-minute sleep mode**

### Phase 2: Run Insurance (B1 Claim)
1. After 5-min sleep, card wakes up in Run Insurance column
2. **pspec action**: `carepoint.runInsurance.action`
3. Eligibility check → Primary claim → Secondary claim (if eligible) → Process

**Covered:** Primary → check e-voucher → check pspec `automation.carepoint.run_occ8_claim` → Secondary
**Uncovered:** Dummy claim → coupon check → Primary (ignored) → Secondary (coupon)
**Rejection:** Reverse → duplicate check → `handleInsuranceException()` → priority sort

### Phase 3: Shipping
1. Carepoint sends webhook → `HandleCarepointShippingCallback()`
2. Match Rx by GlobalRx → RxNbr fallback → NDC validate → name validate
3. Create `CarepointShipmentCallback` task → update tracking → confirm shipment

---

## Data Models & Debug Queries

### MongoDB Collections

```javascript
// 1. carepointNewTransfer - Transfer logs
db.carepointNewTransfer.find({ rxId: "<rx-id>" })

// 2. carepointSubmitB1ClaimLog - B1 claim submissions
db.carepointSubmitB1ClaimLog.find({ rxId: "<rx-id>", philOrderNumber: "<order-number>" })
db.carepointSubmitB1ClaimLog.find({ status: "open", response: null })  // API failures

// 3. carepointB1ClaimReversalLog - Claim reversals
db.carepointB1ClaimReversalLog.find({ rxId: "<rx-id>" })

// 4. carepointTrackingShipmentLog - Shipping callbacks
db.carepointTrackingShipmentLog.find({ "callback.globalRx": "PHIL-<rx-number>" })

// 5. carepointSegmentedOrder - Cohort tracking
db.carepointSegmentedOrder.find({ rxId: "<rx-id>" })
```

### PostgreSQL

```sql
-- API failures
SELECT request_type, count(id) AS failures,
  STRING_AGG(order_number::text, ', ') AS order_numbers
FROM partner_pharmacy_api_logs
WHERE has_error = true AND pharmacy_name = 'Carepoint Pharmacy'
  AND created_date >= NOW() - INTERVAL '7 days'
GROUP BY request_type;

-- Shipped sales data
SELECT * FROM carepoint_shipped_sales
WHERE created_date >= NOW() - INTERVAL '7 days';
```

---

## B1 Claim Phased Rollout (Confluence)

### V1 - Auto-Triage Rejected Claims
- **Impact**: 20.63% reduction in touches

### V2 - Pre-fill + Refills
- **Impact**: 7% reduction first fill + 15.55% refills

### V3 - Full Automation
- **Impact**: Additional 3.26% (10.26% cumulative)

**Limitation**: If Transfer API was not run for first fill, refills can't use B1 claim (no CarepointRxID).

---

## Testing Carepoint Locally/Dev

Config key: `db.platformConfig.find({key: "mock.carepoint.b1.claims"})`

**To simulate rejected claims:**
1. Update mock config with `responseStatus: "R"`, `rejectCodeList: ["<codes>"]`
2. Reload config from Ops Dash
3. Create mock order with BIN `008472`, Coupon ID `111111`
4. Complete transfer with BestRx status code: 7

**Environment**: Dev uses Carepoint Sandbox, Local uses API simulator.

---

## Common Issues & Resolutions

| Issue | Symptoms | Debug | Resolution |
|-------|----------|-------|------------|
| **Transfer API failure** | Stuck in Transfer Pending | `partner_pharmacy_api_logs` | OneTime Job: `carepoint.transfer.prescriptionAction` |
| **B1 claim null response** | Open claims, no response | `carepointSubmitB1ClaimLog` | Retrigger: `queue.carepoint.run_insurance.action` |
| **Stuck PHARMACY_API_FAILED** | Order blocked | `philRxSentBackToPhilStatus` | Data fix: clear field |
| **Missing tracking** | Dummy tracking persists | `carepointTrackingShipmentLog` | Check NDC/name mismatch |
| **Duplicate rejection** | Same rejection re-processed | `isDuplicateRejectionCode` | System auto-prevents |
| **E-voucher on claim** | Stuck with voucher comment | `EVoucherPaid > 0` | Manual resolution |
| **Daily limit exceeded** | Claims fail after 5/day | Count B1 logs for Rx today | Wait or manual |
| **NDC mismatch** | Callback can't match Rx | Tracking log errors | Winlevi/Auvelity exceptions exist |

### OneTime Job Actions

| Action | Endpoint | Use Case |
|--------|----------|----------|
| `carepoint.transfer.prescriptionAction` | `/RxTransfer/Transfer/Prescription/:id` | Retrigger failed transfer |
| `queue.carepoint.run_insurance.action` | `/Patient/MedicationHistory/:id` + `/Billing/:id` | Retrigger failed B1 claim |

---

## ReportingScripts Catalog

| Script | Purpose |
|--------|---------|
| `carepoint-integration-data-fix.js` | Fixed 23 orders stuck in PHARMACY_API_FAILED |
| `carepoint-bug-datafix.js` | Query B1 claim logs for payment approval issues |
| `carepointSubmitB1ClaimLog_query.js` | Find open B1 claims with null responses |
| `carepointTrackingShipmentLog_query.js` | Find failed shipping callbacks |
| `SQL/carepoint-b1 claim.js.sql` | B1 failures by NPI, grouped by month |
| `SQL/carepoint-shipment-missing.js.sql` | Shipments with dummy tracking across 6 NPIs |

---

## Routing Notes

- Carepoint is **deprioritized**: if top suggestion, system switches with second
- Supports all coverage types and programs
- Custom patient consent language required
- Pharmacy NPI: **1598013864**

---

## Quick Reference

**Config keys:** `carepoint.apiUrl`, `carepoint.new.apiKey`, `carepoint.transfer.api.pp.auth.template`, `carepoint.b1claim.api.pp.auth.template`, `carepoint.ftps.*`

**Key collections**: `carepointNewTransfer`, `carepointSubmitB1ClaimLog`, `carepointB1ClaimReversalLog`, `carepointTrackingShipmentLog`, `carepointSegmentedOrder`

**PostgreSQL**: `partner_pharmacy_api_logs`, `carepoint_shipped_sales`

## Key Confluence Pages

- [Carepoint API Integration Testing](https://phildotus.atlassian.net/wiki/spaces/PE/pages/3318087690)
- [Carepoint B1 Claim API](https://phildotus.atlassian.net/wiki/spaces/PE/pages/2945646593)
- [PP Issues Troubleshooting](https://phildotus.atlassian.net/wiki/spaces/PE/pages/3073179652)
- [Nationals Partner Review](https://phildotus.atlassian.net/wiki/spaces/PP/pages/2727411713)
- [PP Queries & Procedures ADR](capi/adrs/fulfillment/pp-queries-and-procedures.md)

## Recent Jira Issues (as of Feb 2026)

- **FFE-2742**: Transfer Pending API failures
- **FFE-2795**: Low automation rates
- **FFE-2675**: Possible refactor
- **FFE-2753**: Shipped incorrectly alerts
- **FFE-2869**: eBV capability investigation
- **FFE-2727**: Rerun insurance issues
