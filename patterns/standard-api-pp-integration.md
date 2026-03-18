---
type: "pattern"
created: "2026-02-19"
domain: "phil"
tags: ["#pattern", "#partner-pharmacy", "#standard-api-pp", "#pspec", "#architecture"]
---

# Pattern: Standard API PP Integration

## What It Is
Phil's plugin-based partner pharmacy integration framework. Adding a new partner = 5 new files + 1 config JSON. The shared pipeline handles queuing, logging, response routing, and retries.

## Architecture

```
TriggerScriptTransferAPI / QueueTransferRequest
  → feature.IsStandardAPIEnabled(rx)  ← NPI-gated feature flag
    → standard.QueueStandardAPIRequest → Task Queue
      → standard.SendPrescriptionTransferToPartner
        → pspec.EvaluateAttribute(cfg.Requestor)  ← calls partner's pspec action
          → Partner action: transform → HTTP call → TransferResponse
        → pspec.EvaluateAttribute(cfg.OnConfirmedResponse | OnErrorResponse | OnReceivedResponse)
```

## Files Needed Per Partner

| File | Purpose |
|------|---------|
| `<partner>_auth.go` | Auth provider: APIKeyProvider or TokenProvider |
| `<partner>_type.go` | Partner-specific request/response structs |
| `<partner>_transformer.go` | `common.TransferRequest` → partner payload |
| `<partner>_direct_transfer.go` | HTTP calls + StandardAPIPPLogs |
| `<partner>_action.go` | pspec.AddAction() registration in init() |
| `templates/config-templates/partner/<partner>.json` | Config keyed by NPI |

## Config JSON Format
```json
{
    "partnerName": "...",
    "pharmacyNPIs": ["<NPI>"],
    "apiConfigs": [{
        "apiType": "prescriptionTransfer",
        "isCallbackExpected": false,
        "requestor": "<partner>.transfer.prescriptionAction",
        "onConfirmedResponse": "standard.pp_api_action.onTransferConfirmedResponse",
        "onErrorResponse": "standard.pp_api_action.onTransferErrorResponseByType",
        "onReceivedResponse": "standard.pp_api_action.onTransferReceivedResponse",
        "auth": { "key": "APIKey"|"Token", "params": {...} }
    }]
}
```

## Auth Types
- `common.APIKeyProvider` — static key in header (Carepoint: `Ocp-Apim-Subscription-Key`)
- `common.TokenProvider` — JWT/Bearer token with caching (Sterling: 5-min TTL)

## Feature Flag
`feature.standard.api.pp.enabled` = comma-separated NPI list. Add new partner NPI to enable.

## pspec Action Pattern
Partner registers its requestor action in `init()`:
```go
var actions = map[string]interface{}{
    "<partner>.transfer.prescriptionAction": sendPartnerPrescriptionTransferAction,
}
func init() {
    for k, v := range actions { pspec.AddAction(k, v) }
}
```
Action receives `(ctx, rx, params)` where params contains `PARTNER_LOGS_PARAM` and `PARTNER_CONFIG_PARAM`. Uses `common.GetTransferRequestFromLogs(logs)` to get the pre-built TransferRequest.

## StandardAPIPPLogs
Dual-write: MongoDB (`standardAPIPPLogs` collection) + PostgreSQL (`standard_api_pp_logs`).
Init with `logs.Init(rx, apiType)`, update with `logs.Update(ctx, updateType)`.
Update types: `"response"`, `"callback"`, `"errorInfo"`, `"retry"`, `"request"`, `"config"`.

## Important Gap (Found 2026-02-19)
`partner_api.go:TriggerScriptTransferAPI()` does NOT check `feature.IsStandardAPIEnabled(rx)` — only `TriggerFillAndShipAPI`, `TriggerRunInsuranceAPI`, `TriggerStockCheckAPI` do. Any new Standard API partner using script transfer **must** add the feature flag check here or it will fall through to "not supported".

## References
- Carepoint: best reference implementation
  - `service/partner/internal/carepoint/carepoint_action.go:335` — requestor action
  - `service/partner/internal/carepoint/carepoint_auth.go` — APIKey auth
  - `templates/config-templates/partner/carepoint.json` — config format
- Common types: `service/partner/internal/common/`
  - `auth.go` — Provider interface
  - `standard_data.go` — TransferRequest, TransferResponse
  - `standard_logs.go` — StandardAPIPPLogs
- Router: `service/partner/partner_api.go`
- Feature flag: `plib/feature/persistent_feature_flag.go:460`
