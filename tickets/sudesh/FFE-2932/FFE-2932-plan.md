---
type: "plan"
ticket: "FFE-2932"
title: "FFE-2932 Plan"
created: "2026-02-20"
tags: ["#plan", "#phil"]
---

# FFE-2932: Implementation Plan

> Parent ticket: [[FFE-2932]]

## Goal
Implement Sterling PP Transfer API using the Standard API PP framework. Sterling's `CreateOrder` endpoint = Phil Transfer API.

## Architecture

```
QueueStandardAPIRequest()                     [standard/standard.go]
  → saveRequestDataInAPILogs()                builds TransferRequest, saves logs
  → task.CreateWithAttributes()               queues background task
      ↓ (task runner)
SendPrescriptionTransferToPartner()           [standard/direct_transfer_action.go]
  → triggerTransferRequestAction()
      → pspec.EvaluateAttribute("sterling.transfer.prescriptionAction", ...)
          ↓ (Sterling-specific, registered in sterling_action.go init())
      → sterlingPrescriptionTransferAction()
          → JWT auth (cache 5-min) + transform + HTTP POST
          → return common.TransferResponse
  → triggerTransferResponseAction()
      → pspec.EvaluateAttribute("standard.pp_api_action.onTransferConfirmedResponse", ...)
          → standard confirmed/error handlers (reused as-is)
```

## Key Design Decisions

**Reuse standard confirmed/error response handlers** — Sterling's response maps cleanly to `common.TransferResponse` (CONFIRMED/ERROR/RECEIVED), so `standard/direct_transfer_service.go:processConfirmedTransferResponse()` and `processErrorTransferResponse()` work without modification.

**JWT caching at package level** — Use a package-level `sync.RWMutex` + struct `{token string; expiry time.Time}`. Refresh when TTL < now. Avoids a login call on every transfer.

**Common TransferRequest as source of truth** — The standard framework always builds `common.TransferRequest` via `buildTransferAPIRequest()`. Sterling's transformer consumes this and produces a Sterling-native payload. This keeps the standard framework generic.

**No new MongoDB collections for logs** — `standardAPIPPLogs` already used by all partners. Sterling logs go there with `apiType = "prescriptionTransfer"` and `pharmacyNPI = "1225548480"`. Only `sterlingTransfers` is new (stores the Sterling-native request/response for auditability, same as carepoint's `Transfer` collection).

## Implementation Steps (Session by Session)

### Session 1 — Foundation (compilable skeleton)
1. Create `sterling/sterling_type.go` — Sterling request/response types + Transfer log model
2. Create `sterling/sterling_auth.go` — JWT provider with 5-min token cache
3. Create `sterling/sterling_action.go` — `init()` registering `"sterling.transfer.prescriptionAction"` with a stub action
4. Modify `standard/standard.go` — add blank import `_ ".../sterling"`
5. Verify: `go build ./...` passes

### Session 2 — Transformer
6. Create `sterling/sterling_transformer.go` — `transformToSterlingRequest(ctx, rx, req *common.TransferRequest) (*CreateOrderRequest, error)`
7. Connect transformer in the action stub (replace stub body)
8. Unit tests for transformer

### Session 3 — Transfer Handler + Config
9. Create `sterling/sterling_direct_transfer.go` — `sendPrescriptionTransferRequest()` with HTTP POST
10. Complete action handler: full flow (auth → transform → send → save → return response)
11. Add Sterling NPI to `feature.standard.api.pp.enabled` config
12. Add Sterling config keys to `.properties`
13. MongoDB datafix: add `PartnerAPIConfig` to Sterling pharmacy doc

### Session 4 — Tests + Sandbox Validation
14. Unit test auth (mock HTTP)
15. Integration test against Sterling sandbox
16. End-to-end: queue transfer for a Sterling order, verify log + stage transition

## Key Reuse Points

| Utility | File | What it does |
|---------|------|-------------|
| `common.TransferRequest` | `common/standard_data.go:178` | Source request model |
| `common.TransferResponse` | `common/standard_data.go:262` | Response to return to standard framework |
| `common.GetTransferRequestFromLogs()` | `common/partner_common.go` | Extract request from StandardAPIPPLogs |
| `common.TransformPartnerResponse()` | `common/partner_common.go` | Build TransferResponse from partner raw response |
| `common.TriggerAuthHeaderAction()` | `common/partner_common.go` | Calls Provider.GenerateAuthConfig() |
| `common.StandardAPIPPLogs` | `common/standard_logs.go:26` | Log model (reused as-is) |
| `common.HandleAPIError()` | `common/partner_error_handling.go` | Standard error handling |
| `network.HTTPJsonPost()` | `pcommon/pkg/network/http.go` | HTTP client |
| `feature.IsStandardAPIEnabled()` | `plib/feature/persistent_feature_flag.go:460` | NPI-list feature flag |
| `data.SterlingNPI` / `IsSterlingPharmacy()` | `plib/data/pharmacy.go:39` | Sterling identification |

## MongoDB PartnerAPIConfig for Sterling Pharmacy

```json
{
  "apiType": "prescriptionTransfer",
  "isCallbackExpected": false,
  "requestor": "sterling.transfer.prescriptionAction",
  "onConfirmedResponse": "standard.pp_api_action.onTransferConfirmedResponse",
  "onErrorResponse": "standard.pp_api_action.onTransferErrorResponseByType",
  "onReceivedResponse": "standard.pp_api_action.onTransferReceivedResponse",
  "auth": {
    "params": {
      "urlConfigKey": "sterling.apiUrl",
      "clientIdKey": "sterling.clientId",
      "clientSecretKey": "sterling.clientSecret"
    }
  }
}
```

## Config Keys to Add

```properties
# Sterling API
sterling.apiUrl=<sandbox URL from API docs>
sterling.authUrl=<login endpoint>
sterling.clientId=<from secure store>
sterling.clientSecret=<from secure store>

# Feature flag — add to existing list
feature.standard.api.pp.enabled=<existing>,1225548480
```

## References
- API docs: https://philrxnewleafapi.docs.apiary.io
- Standard transfer spec: https://docs.partner-api.phil.us/apis/partner-apis/rx-transfer
- Carepoint action pattern: `capi/service/partner/internal/carepoint/carepoint_action.go:335`
- Albertsons transfer: `capi/service/partner/internal/albertsons/albertsons_direct_transfer.go`



## Steps to Follow to configure to api integration
- put all the configs of sterling in platform config collection (eg. api url, etc)
- 