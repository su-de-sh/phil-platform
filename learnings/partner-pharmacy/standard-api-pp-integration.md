---
title: Standard API PP Integration Framework
created: 2025-02-11
updated: 2025-02-11
tags:
  - phil
  - partner-pharmacy
  - standard-api
  - integration
  - architecture
  - deep-dive
category: engineering
status: active
---

# Standard API PP Integration Framework

The Standard API is Phil's unified, scalable framework for automating partner pharmacy (PP) operations via REST APIs. Instead of building custom integrations per partner, this layer provides a standardized contract that any PP can implement, enabling rapid onboarding.

---

## Architecture Overview

### Design Philosophy

The Standard API was built to solve two problems (from BRD):
1. **Manual effort scaling** - PPs doing manual data entry, coverage checks, etc. can't handle volume growth
2. **Custom dev per partner** - Each new PP previously required ~55 eng points; standard framework targets ~17 points

### Layered Architecture

```
partner_api.go (Public API facade)
    |
    v
standard/ (Standard API orchestration)
    |-- standard.go           (init + QueueStandardAPIRequest)
    |-- standard_task_handler  (Event handler → task queue)
    |-- standard_spec.go       (Config loader from JSON templates)
    |-- direct_transfer_*      (Transfer actions + service)
    |-- run_insurance_*        (Run insurance actions)
    |-- stock_check_*          (Stock check actions)
    |-- fill_and_ship_*        (Fill & ship actions)
    |-- auth_action.go         (Auth plugin actions)
    |
    v
common/ (Shared types, logging, auth, error handling)
    |-- standard_data.go       (All request/response types)
    |-- standard_logs.go       (Dual-write logging: Mongo + Postgres)
    |-- partner_common.go      (Utilities, retry logic, API helpers)
    |-- auth.go                (Auth provider interface)
    |-- partner_model.go       (Constants, AuthConfig)
    |-- partner_error_handling  (Error pattern catalog + sanitization)
    |-- partner_simulator.go   (Mock server support)
```

### Config-Driven Plugin System

The framework uses JSON config templates + pspec rule engine to dynamically route requests:

```
templates/config-templates/partner/
    |-- standard.json      (Default/fallback config)
    |-- personalRX.json    (PersonalRx overrides)
    |-- scriptsRx.json     (ScriptsRx overrides)
    |-- synergenRx.json    (SynergenRx overrides)
    |-- cashpharmacy.json  (Cash pharmacy overrides)
    |-- thriftywhite.json  (TW overrides)
    |-- carepoint.json     (Carepoint overrides)
    |-- amazon.json        (Amazon overrides)
```

Each config maps pharmacy NPIs to specific:
- **requestor** - pspec action to build & send the request
- **onConfirmedResponse** - pspec action for successful responses
- **onErrorResponse** - pspec action for error responses
- **onReceivedResponse** - pspec action for async/callback responses
- **auth** - Authentication method (Token vs APIKey + signature)
- **params** - Partner-specific configuration keys

### Config Resolution Priority

```go
// standard_spec.go: FindAPIConfig()
1. Check partner-specific config (by NPI)
2. Fall back to "Standard" default config
```

---

## API Operations

### 1. Prescription Transfer (TransferRx)

**Flow:**
```
Event (DashboardPhilRxTransferCompleted, etc.)
  → StandardTaskHandler.HandleEvent()
  → QueueStandardAPIRequest(ctx, rx, task.PrescriptionTransferRequest)
  → Task Queue executes SendPrescriptionTransferToPartner()
  → buildTransferAPIRequest() builds standardized payload
  → TriggerAuthHeaderAction() gets auth config
  → HTTP POST to partner URL
  → triggerTransferResponseAction() processes response
    → CONFIRMED: MoveRxToStage(TransferToPPCompleted), queue RunInsurance
    → ERROR: HandleAPIError, retry if retryable
    → RECEIVED: Await callback (processCallbackPrescriptionTransfer)
```

**pspec Actions:**
```go
// Task actions (delayed execution)
"standard.pp_api_action.requestPrescriptionTransfer"  → SendPrescriptionTransferToPartner
"standard.pp_api_action.callbackPrescriptionTransfer" → processCallbackPrescriptionTransfer

// Request plugins (partner-specific request builders)
"standard.pp_api_action.standardPrescriptionTransfer" → onSendTranferRequestAction

// Response plugins
"standard.pp_api_action.onTransferConfirmedResponse"   → onConfirmedTransferResponseAction
"standard.pp_api_action.onTransferErrorResponseByType" → onErrorTransferResponseAction
"standard.pp_api_action.onTransferReceivedResponse"    → onReceivedTransferResponseAction
```

### 2. Run Insurance (Coverage Check)

**Flow:**
```
Event (RefillTriggered, OfferPricingRerunInsurance)
  → QueueStandardAPIRequest(ctx, rx, task.RunInsuranceRequest)
  → SendRunInsuranceToPartner()
  → triggerRunInsuranceRequestAction() via pspec
  → triggerRunInsuranceResponseAction()
```

**pspec Actions:**
```go
"standard.pp.api.requestRunInsurance"            → SendRunInsuranceToPartner
"standard.pp.api.callbackRunInsurance"           → processCallbackRunInsurance

// Response plugins
"standard.pp.api.onRunInsuranceConfirmedResponse" → onConfirmedRunInsuranceResponseAction
"standard.pp.api.onRunInsuranceErrorResponse"     → onErrorRunInsuranceResponseAction
"standard.pp.api.onRunInsuranceReceivedResponse"  → onReceivedRunInsuranceResponseAction
```

### 3. Stock Check

**Flow:**
```
Event (PaymentAuthorized, PaymentAlreadyAuthorized)
  → Only for PhilRxCash or ThriftyWhite pharmacies
  → QueueStandardAPIRequest(ctx, rx, task.StockCheckRequest)
  → automateStockCheck()
  → Calls ppdash.AutoProcessStockCheck() + AutoProcessStockCheckCompleted()
```

**Key Detail:** Stock check doesn't actually call an external API - it automates the internal stock check process via ppdash functions.

**pspec Actions:**
```go
"standard.pp.api.stockCheck"                      → automateStockCheck
"standard.pp.api.standardStockCheck"              → onSendStockCheckRequestAction
"standard.pp.api.onStockCheckConfirmedResponse"   → onConfirmedStockCheckResponseAction
"standard.pp.api.onStockCheckErrorResponse"       → onErrorStockCheckResponseAction
```

### 4. Fill and Ship

**Flow:**
```
Event (DeliveryLabelGenerated)
  → QueueStandardAPIRequest(ctx, rx, task.FillAndShipRequest)
  → SendFillAndShipToPartner()
  → triggerFillAndShipRequestAction() via pspec
  → triggerFillAndShipResponseAction()
```

**pspec Actions:**
```go
"standard.pp.api.requestFillAndShip"              → SendFillAndShipToPartner
"standard.pp.api.callbackFillAndShip"             → processCallbackFillAndShip

// Response plugins
"standard.pp.api.onFillAndShipConfirmedResponse"  → onConfirmedFillAndShipResponseAction
"standard.pp.api.onFillAndShipErrorResponse"      → onErrorFillAndShipResponseAction
"standard.pp.api.onFillAndShipReceivedResponse"   → onReceivedFillAndShipResponseAction
```

---

## Event-Driven Task System

### StandardTaskHandler

Registered events that trigger standard API processing:

```go
var StandardTaskEvents = []string{
    event.DeliveryLabelGenerated,          // → Fill & Ship
    event.PaymentAuthorized,               // → Stock Check
    event.PaymentAlreadyAuthorized,        // → Stock Check
    event.ThriftyWhiteStockCheckCompleted, // → downstream processing
    event.DashboardPhilRxTransferSkipped,
    event.RefillTriggered,                 // → Run Insurance
    event.DashboardPhilRxTransferCompleted,
    event.OfferPricingRerunInsurance,
    event.RerouteProcessRequestPP1ResendFax,
    event.RerouteReasonsConfirmed,
    event.DashboardTransferBack,
    event.NewRxTransferLocalInitiated,
}
```

### Event → Task Mapping (in HandleEvent)

| Event | Task Type | Condition |
|-------|-----------|-----------|
| PaymentAuthorized/PaymentAlreadyAuthorized | StockCheckRequest | Only for PhilRxCash or ThriftyWhite |
| DeliveryLabelGenerated | FillAndShipRequest | Always |
| RefillTriggered | RunInsuranceRequest | Always |

### Guard: `feature.IsStandardAPIEnabled(rx)`

```go
// Checks config: "feature.standard.api.pp.enabled"
// Comma-separated list of NPIs that have standard API enabled
// Falls through to legacy integrations (Truepill, etc.) if disabled
```

### PP Automation Agent Bypass

```go
// When agent automation is enabled for a PP, the standard task handler
// returns nil (skips) to let the agent handle it instead
if feature.IsPPAutomationAgentEnabledForStockCheck() && feature.IsPPEnabledForAgentAutomation(rx) {
    return nil
}
```

---

## Data Models (standard_data.go)

### TransferRequest
```go
type TransferRequest struct {
    RequestMetadata    *RequestMetadata     `json:"metadata"`
    Patient            *PatientDetails      `json:"patient"`
    Prescriber         *PrescriberDetails   `json:"prescriber"`
    Prescription       *PrescriptionDetails `json:"prescription"`
    SendingPharmacy    *PharmacyDetails     `json:"sendingPharmacy"`
    ReceivingPharmacy  *PharmacyDetails     `json:"receivingPharmacy"`
    PrimaryInsurance   *InsuranceDetails    `json:"primaryInsurance"`
    SecondaryInsurance *InsuranceDetails    `json:"secondaryInsurance"`
}
```

### TransferResponse
```go
type TransferResponse struct {
    RequestID        string               `json:"requestID"`
    ResponseMetadata *ResponseMetadata    `json:"metadata"`
    Prescription     *PrescriptionDetails `json:"prescription"`
    APIError         *ResponseError       `json:"error"`
}
```

### Response Types (3 possible states)
```go
RECEIVED_RESPONSE_TYPE  = "RECEIVED"   // Async - callback will follow
CONFIRMED_RESPONSE_TYPE = "CONFIRMED"  // Success - proceed
ERROR_RESPONSE_TYPE     = "ERROR"      // Failure - handle error
```

### Error Types
```go
MISSING_INFO      = "MISSING_INFO"       // Required data missing
INVALID_INFO      = "INVALID_INFO"       // Data validation failed
RX_EXPIRED        = "RX_EXPIRED"         // Prescription expired
SPEC_MISMATCH     = "SPEC_MISMATCH"      // Data spec mismatch
DUPLICATE_REQUEST = "DUPLICATE_REQUEST"  // Already processed
OTHER             = "OTHER"              // Unclassified error
```

### RunInsuranceRequest / StockCheckRequest / FillAndShipRequest
```go
type RunInsuranceRequest struct {
    RequestMetadata    *RequestMetadata  `json:"metadata"`
    PrimaryInsurance   *InsuranceDetails `json:"primaryInsurance"`
    SecondaryInsurance *InsuranceDetails `json:"secondaryInsurance"`
    Coupon             *CouponDetails    `json:"coupon"`
}

type StockCheckRequest struct {
    RequestMetadata *RequestMetadata `json:"metadata"`
}

type FillAndShipRequest struct {
    RequestMetadata *RequestMetadata `json:"metadata"`
}
```

### RequestMetadata
```go
type RequestMetadata struct {
    RequestID          string    `json:"requestID"`          // UUID
    RequestTimestamp   time.Time `json:"requestTimestamp"`
    RetryCount         int       `json:"retryCount"`
    PatientReferenceID string    `json:"patientReferenceID"` // SHA256 hash of patient ID
}
```

### Sub-types (shared)
- **PatientDetails** - name, DOB, gender, address, email, phone, allergies
- **PrescriberDetails** - NPI, DEA, name, address, fax, phone
- **PrescriptionDetails** - rxNumber, NDC (prescribed/dispensed), medication, strength, quantity, refills, dates
- **PharmacyDetails** - NPI, DEA, name, pharmacist, address
- **InsuranceDetails** - planName, cardHolderID, BIN, PCN, groupNumber
- **CouponDetails** - couponID, BIN, PCN, groupNumber

---

## Logging System (standard_logs.go)

### StandardAPIPPLogs

Dual-write to MongoDB (`standardAPIPPLogs` collection) and PostgreSQL (`standard_api_pp_logs` table).

```go
type StandardAPIPPLogs struct {
    data.BaseData   `bson:",inline"`
    OrderNumber     string                 `json:"orderNumber"`
    RxID            string                 `json:"rxId"`
    RequestID       string                 `json:"requestId"`
    ResponseID      string                 `json:"responseId"`
    CallbackID      string                 `json:"callbackId"`
    PharmacyID      string                 `json:"pharmacyId"`
    APIType         string                 `json:"apiType"`
    Request         map[string]interface{} `json:"request"`
    Response        map[string]interface{} `json:"response"`
    Callback        map[string]interface{} `json:"callback"`
    ErrorResponse   map[string]interface{} `json:"errorResponse"`
    ErrorMessage    string                 `json:"errorMessage"`
    HasError        bool                   `json:"hasError"`
    Config          map[string]interface{} `json:"config"`
    CallbackEnabled bool                   `json:"callbackEnabled"`
    PharmacyName    string                 `json:"pharmacyName"`
    Program         string                 `json:"program"`
    FillType        string                 `json:"fillType"`
    PharmacyNPI     string                 `json:"pharmacyNPI"`
    MetaData        map[string]interface{} `json:"metaData"`
}
```

### Update Types
- `UpdateTypeResponse` - Updates response + metadata in Postgres
- `UpdateTypeCallback` - Updates callback data
- `UpdateTypeError` - Updates error info (response_id, metadata, error_response, error_message, has_error)
- `UpdateTypeRetry` - Updates request data for retry
- `UpdateTypeRequest` - Updates request + api_type
- `UpdateTypeConfig` - Updates config + api_type

### Query Methods
```go
FindLogsByRequestID(ctx, requestID)              // By request UUID
FindByOrderNumberAndRequestType(ctx, reqType, orderNumber) // By order
FindByReferenceIDAndRequestType(ctx, referenceID) // By response reference
FindCountByRequestTypeAndNPI(ctx, npi, reqType)  // Count for rate limiting
```

### Postgres Debug Queries

```sql
-- Find logs for a specific order
SELECT * FROM standard_api_pp_logs
WHERE order_number = 'ORD-XXXXX'
ORDER BY created_date DESC;

-- Error rate by pharmacy and API type
SELECT pharmacy_name, api_type,
  COUNT(*) FILTER (WHERE has_error = false) AS success,
  COUNT(*) FILTER (WHERE has_error = true) AS failure
FROM standard_api_pp_logs
WHERE created_date >= NOW() - INTERVAL '7 days'
GROUP BY pharmacy_name, api_type;
```

---

## Authentication (auth.go)

### Provider Interface
```go
type Provider interface {
    GetAuthType() Type                    // Token or APIKey
    GenerateAuthConfig(ctx, rx, pConfig)  // Build auth config
    GenerateSignature(rx, body, pConfig)  // Sign request body
}
```

### Auth Types

| Type | Description | Example Partner |
|------|-------------|-----------------|
| **Token** (BaseProvider) | Simple bearer token from config | Standard default |
| **APIKey** (Signature-based) | SHA256(body + signingKey) | PersonalRx |

### PersonalRx Signature Generation
```go
// personalRx_action.go
func (p *Provider) GenerateSignature(rx, body, pConfig) (string, error) {
    signingKey := pconfig.GetString(pConfig.Auth.Params.SignatureConfigKey)
    rawRequest := fmt.Sprintf("%s%s", body, signingKey)
    h := sha256.New()
    h.Write([]byte(rawRequest))
    return hex.EncodeToString(h.Sum(nil)), nil
}
```

### Auth pspec Actions
```go
"standard.pp_api_action.getTokenAuthConfig" → Token-based auth
"standard.pp_api_action.getApiAuthConfig"   → APIKey/Signature-based auth
```

---

## Error Handling (partner_error_handling.go)

### Error Sanitization Pipeline

```go
SanitizeAPIError(rx, err) string
  1. Match against known error patterns (50+ patterns)
  2. Check if retryable (HTTP 408/429/500/502/503/504, "deadline exceeded")
  3. Fall back to generic "unexpected error" with debug info
```

### Error Output Format
```
Error Info: Summary: <user-friendly summary>
Resolution: <what to do>
Action: <specific steps>
Reference: <doc link>
Debug: Order Number + original error message
```

### Standard API Error Enhancement
For MISSING_INFO/INVALID_INFO errors, the system extracts field-level descriptions and appends them to the resolution text.

### Retry Logic
```go
// partner_common.go
MAX_RETRY_COUNT = 3
BASE_RETRY_WAIT_TIME_IN_MINUTES = 3

// Exponential backoff: 3^retryCount minutes
// Retry 1: 3 min, Retry 2: 9 min, Retry 3: 27 min

func ShouldRetryAPIRequest(ctx, errorMsg, metadata) bool {
    if retryCount + 1 > MAX_RETRY_COUNT { return false }
    return CheckRetryableError(errorMsg)
}

// Retryable: HTTP 408, 429, 500, 502, 503, 504
// Also: "context deadline exceeded", "Please try again"
```

---

## Mock/Simulator Support (partner_simulator.go)

For testing without hitting real partner APIs:

```go
func IsAPISimulator(url string) bool {
    return strings.Contains(url, "mock")
}

// Mock server uses Redocly headers to control response:
// x-redocly-response-body-example: <example name>
// x-redocly-response-status: <HTTP status>
```

Per-NPI mock config via: `mock.<NPI>.api.pp.response.config`

---

## Partner Config Template Examples

### Standard Default (standard.json)
```json
{
    "partnerName": "Standard",
    "pharmacyNPIs": ["Standard"],
    "apiConfigs": [{
        "apiType": "prescriptionTransfer",
        "isCallbackExpected": false,
        "requestor": "standard.pp_api_action.standardPrescriptionTransfer",
        "onConfirmedResponse": "standard.pp_api_action.onTransferConfirmedResponse",
        "onErrorResponse": "standard.pp_api_action.onTransferErrorResponseByType",
        "auth": {
            "key": "Token",
            "params": {
                "authActionKey": "standard.pp_api_action.getTokenAuthConfig",
                "authConfigKey": "standard.transfer.api.pp.key",
                "urlConfigKey": "standard.transfer.api.pp.url"
            }
        }
    }]
}
```

### PersonalRx Override (personalRX.json)
```json
{
    "partnerName": "PersonalRx",
    "pharmacyNPIs": ["1699003905"],
    "apiConfigs": [{
        "apiType": "prescriptionTransfer",
        "auth": {
            "key": "APIKey",
            "params": {
                "htmlSignatureRequired": true,
                "signatureConfigKey": "personalRx.transfer.api.pp.signature",
                "authActionKey": "standard.pp_api_action.getApiAuthConfig",
                "urlConfigKey": "personalRx.transfer.api.pp.url"
            }
        }
    }, {
        "apiType": "runClaim",
        "suppress": true  // PersonalRx doesn't support run insurance API
    }]
}
```

### Available Partner Configs
| Config File | Partner | NPIs |
|-------------|---------|------|
| standard.json | Default fallback | "Standard" |
| personalRX.json | PersonalRx | 1699003905 |
| scriptsRx.json | ScriptsRx | partner-specific |
| synergenRx.json | SynergenRx | partner-specific |
| cashpharmacy.json | Cash Pharmacies | partner-specific |
| thriftywhite.json | Thrifty White | partner-specific |
| carepoint.json | Carepoint | partner-specific |
| amazon.json | Amazon | partner-specific |

---

## Public API Facade (partner_api.go)

Entry points that other services call:

```go
// Standard API operations
partner.QueueTransferRequest(ctx, rx)
partner.QueueRunInsuranceRequest(ctx, rx)
partner.QueueFillAndShipRequest(ctx, rx)
partner.QueueStockCheckRequest(ctx, rx)

// Smart routing (checks IsStandardAPIEnabled, falls back to legacy)
partner.TriggerFillAndShipAPI(ctx, agentID, rx)
partner.TriggerRunInsuranceAPI(ctx, agentID, rx)
partner.TriggerStockCheckAPI(ctx, agentID, rx)
partner.TriggerScriptTransferAPI(ctx, agentID, rx)  // Truepill-only

// Config queries
partner.FindPartnerTrasferAPIConfig(ctx, rx)
partner.FindPartnerAPIConfig(ctx, rx, apiName)
partner.HasAPIConfigForColumn(ctx, rx, column)  // Check if PP supports automation
```

### Routing Decision Tree (TriggerFillAndShipAPI example)
```go
func TriggerFillAndShipAPI(ctx, agentID, rx) error {
    if feature.IsStandardAPIEnabled(rx) {
        return QueueFillAndShipRequest(ctx, rx)  // Standard path
    }
    if truepill.IsTruePillSupportedPharmacy(pp) {
        return truepill.TriggerFillAndShip(ctx, agentID, rx)  // Legacy path
    }
    return nil  // Unsupported
}
```

---

## OneTime Job Actions (partner_actions.go)

For re-triggering failed API calls:

```go
"onetime.action.pp.queueTransferRequest"     → QueueTransferRequest
"onetime.action.pp.queueFillAndShipRequest"  → QueueFillAndShipRequest
"onetime.action.pp.queueRunInsuranceRequest" → QueueRunInsuranceRequest
"onetime.action.pp.queueStockCheckRequest"   → QueueStockCheckRequest
```

---

## Payload Comparison System (partner_common.go)

Tracks changes between original and updated API payloads:

```go
type PartnerAPIPayloadComparison struct {
    data.BaseData
    RxID, PartnerID, OrderNumber, OrderID string
    ProgramName, PharmacyName, PharmacyNPI string
    FillType string
    OriginalPayload  map[string]interface{}
    UpdatedPayload   map[string]interface{}
    ComparisonResult map[string]interface{}
    IsDifferent      bool
}
// Collection: "partnerAPIPayloadComparison"
```

Used to detect conflicts when transfer response prescription data differs from request.

---

## Routing System

### Pharmacy Routing Settings

Each PP has routing settings controlling visibility during order routing:

| Setting | Effect |
|---------|--------|
| Availability | Available/Unavailable for new Rx |
| State filter | PP filtered if patient state not included |
| Skip BestRx transfer | PP never receives transfer during Transfer Pending (e.g., TW) |
| Distance filter | Filter by miles from patient (lat/long comparison) |
| No Covered Rx | Label shown for pay-out-of-pocket orders by state |
| Channel filter | Filter by Rx channel (MD, etc.) |
| Coverage categories | Filter by Covered/Not Covered/Unknown |
| Program exclusions | Filter out specific programs |
| FSA/HSA support | Filter by patient payment type |
| NDC exclusions | Filter out specific NDCs |
| Insurance type | Filter by insurance type |
| BIN exclusions | Filter by insurance BIN |
| Consignment | NDC-level consignment participation |
| Digital program support | Filter for digital programs |
| Insurance not contracted | BIN+Group+State display label (not a filter) |
| Notes | Free-text notes on routing list |

### Sorting Logic (Routing Suggestions)
1. **Overall Priority Score** - Composite score from labels (capacity, wholesale, iPledge, etc.)
2. **State Priority Score** (1-9) - Per-state ranking, can be NDC-specific
3. **State Rx Count** - Lower count = higher priority (load balancing)

### Predicted Routing (Recommended Channel)
Auto-filters PPs by BIN/Group/State to recommend Local vs National channel.

---

## Feature Flags

| Flag | Purpose |
|------|---------|
| `feature.standard.api.pp.enabled` | Comma-separated NPIs with standard API enabled |
| `IsStandardAPIPPValidationEnabled()` | Enable request/response validation |
| `IsPPAutomationAgentEnabledForStockCheck()` | Agent-based stock check automation |
| `IsPPAutomationAgentEnabledForFillAndShip()` | Agent-based fill & ship automation |
| `IsPPAutomationAgentEnabledForRunInsurance()` | Agent-based run insurance automation |
| `IsPPEnabledForAgentAutomation(rx)` | Per-Rx agent automation check |
| `GetCashPharmacyRunInsuranceCountThreshold()` | Rate limit for cash pharmacy claims |

---

## Shipping Override (partner_common.go)

When PP sends tracking info via callback:

```go
func OverrideShippingDetails(ctx, rx, trackingNumber, carrierName) error {
    // 1. Update delivery milestone with tracking info
    // 2. Register shipment tracking with carrier (Shippo)
    // 3. Set shipping costs ($8 first fill, $6 refills)
    // 4. Update Phil shipment record
    // 5. Log internal comment
}
```

---

## Key Code Locations

| Component | Path |
|-----------|------|
| Public API facade | `capi/service/partner/partner_api.go` |
| OneTime job actions | `capi/service/partner/partner_actions.go` |
| Standard orchestration | `capi/service/partner/internal/standard/` |
| Common types & utils | `capi/service/partner/internal/common/` |
| Partner-specific auth | `capi/service/partner/internal/personalRx/`, `scriptsRx/`, `synergenRx/` |
| Config templates | `capi/templates/config-templates/partner/*.json` |
| Feature flags | `capi/plib/feature/persistent_feature_flag.go` |
| Task types | `capi/plib/task/` (PrescriptionTransferRequest, RunInsuranceRequest, etc.) |
| Event definitions | `capi/plib/event/` (StandardAPIPP* events) |
| PP Dashboard automation | `capi/app/ppdash/` |
| Data models | `capi/plib/data/` (PartnerAPIConfig, PartnerPharmacyAPIStatus, etc.) |
| ADR documents | `capi/adrs/fulfillment/pp-api-documentation-index.md` |

---

## Debugging Workflow

1. **Find logs:** Query `standard_api_pp_logs` in Postgres by order_number or request_id
2. **Check task queue:** Query by rx_id and task type for execution status
3. **Grafana:** Filter `app: capi_task`, environment, order number
4. **Event history:** Check timing between events in event_history collection
5. **Config check:** Verify partner config template exists and isn't suppressed
6. **Feature flag:** Confirm NPI is in `feature.standard.api.pp.enabled` list
7. **Error pattern:** Check `partner_error_handling.go` errorPatterns map for known issues

---

## Confluence References

- **BRD:** "BRD - Standard API Framework for TransferRx PP APIs" (DWMC-5828)
- **Routing Settings:** "Partner Pharmacy Routing Settings Overview"
- **Routing Suggestions:** "Partner pharmacy routing suggestions"
- **PP Issues:** "PP Issues Troubleshooting"
- **Claims Docs:** "Claims Documentation"

---

## ADR References

- `capi/adrs/fulfillment/pp-api-documentation-index.md` - Master index
- `capi/adrs/fulfillment/pp-queries-and-procedures.md` - Debug queries
- `capi/adrs/fulfillment/automate-run-insurance.md` - Auto-run insurance
- `capi/adrs/fulfillment/pp-predicted-routing-channel.md` - Smart routing
- `capi/adrs/fulfillment/primary-reimbursement-optional.md` - Optional reimbursement
- `capi/adrs/fulfillment/surface-previous-claim-refill.md` - Claim surfacing
- `capi/adrs/fulfillment/order-level-patient-consent.md` - Consent storage
- `capi/adrs/fulfillment/patient-consent-audit.md` - Audit documentation
