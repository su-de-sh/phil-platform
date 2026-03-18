---
title: Sterling PP Transfer API - Integration Plan
created: 2026-02-15
updated: 2026-02-15
tags: [phil, partner-pharmacy, sterling, transfer-api, standard-api, integration-plan]
status: planning
jira: FFE-2776
---

# Sterling PP Transfer API - Integration Plan

## Overview

Sterling (NPI: `1225548480`) Transfer API integration using the Standard API Framework. Sterling already has `IsSterlingPharmacy()` helper in `capi/plib/data/pharmacy.go` but no integration code exists yet. Jira epic: FFE-2776.

## Integration Approach: Standard API Framework

Using the config-driven Standard API pattern (same as ScriptsRx, PersonalRx, SynergenRx, Albertsons) — NOT the legacy custom-code pattern (Truepill, Carepoint, TW).

## Pre-Dev Checklist

### 1. Sterling API Contract
- [ ] Obtain Sterling's API documentation (endpoints, auth, schemas)
- [ ] Clarify auth type: Token-based (default) vs API Key / Signature-based
- [ ] Confirm sync (CONFIRMED) vs async (RECEIVED + callback) response model
- [ ] Get sandbox/test environment credentials

### 2. Key Questions Before Coding
1. Does Sterling's Transfer schema match standard `TransferRequest`? Custom transformers needed?
2. What auth mechanism? Token refresh? Static API key? HMAC signature?
3. Sync vs Async? Immediate result or callback later?
4. Callback format? New webhook endpoint needed?
5. Error codes? Map to existing types (`MISSING_INFO`, `INVALID_INFO`, `RX_EXPIRED`, etc.)?
6. Test environment? Sandbox URL + test credentials?

### 3. Standard API Framework - Files to Study

| Priority | File | Purpose |
|----------|------|---------|
| 1 | `service/partner/internal/common/standard_data.go` | Shared request/response types |
| 2 | `service/partner/internal/standard/standard.go` | Orchestration layer |
| 3 | `service/partner/internal/standard/direct_transfer_service.go` | Transfer-specific flow |
| 4 | `service/partner/internal/common/auth.go` | Auth Provider interface |
| 5 | `service/partner/internal/standard/auth_action.go` | Provider registration map |
| 6 | `service/partner/internal/common/partner_common.go` | Error handling & retry |
| 7 | `service/partner/internal/common/standard_logs.go` | StandardAPIPPLogs |

### 4. Reference Implementations (Pick One)
- **ScriptsRx** (`internal/scriptsRx/`) — simplest, token-based auth
- **PersonalRx** (`internal/personalRx/`) — signature-based auth example
- **Albertsons** (`internal/albertsons/`) — single-endpoint model

## Files to Create

| File | Purpose |
|------|---------|
| `service/partner/internal/sterling/sterling_auth.go` | Auth provider implementation |
| `service/partner/internal/sterling/sterling_action.go` | pspec action registration (if custom transformations needed) |
| `templates/config-templates/partner/sterling.json` | Config template |
| `controller/sterling_rx_controller.go` | Callback endpoint (only if async) |

## Files to Modify

| File | Change |
|------|--------|
| `service/partner/internal/standard/auth_action.go` | Add `data.SterlingNPI: sterling.AuthProvider()` to providers map |

## Configuration Setup
- Create `PartnerAPIConfig` in DB with Sterling endpoints, auth, callback config
- Enable feature flag: `feature.standard.api.pp.enabled` for Sterling NPI
- Add config properties: `sterling.apiUrl`, credentials

## Implementation Order

1. Read & understand Standard API framework (files above)
2. Get Sterling's API docs, map to standard `TransferRequest`/`TransferResponse`
3. Create auth provider (`sterling_auth.go`)
4. Register in providers map (`auth_action.go`)
5. Create config template (`sterling.json`)
6. Handle custom transformations if schema differs
7. Add callback endpoint if async
8. Test in sandbox with feature flag for Sterling NPI
9. Write unit + integration tests (Ginkgo BDD)

## Standard API Flow (for reference)

```
QueueTransferRequest(ctx, rx)
  -> QueueStandardAPIRequest(ctx, rx, PrescriptionTransferRequest)
    -> buildTransferAPIRequest(ctx, rx, logs)
      -> sendTransferRequestToPartnerAPI(ctx, rx, req, logs, pConfig)
        -> Response type determines next step:
           CONFIRMED -> processConfirmedTransferResponse()
           RECEIVED  -> wait for callback
           ERROR     -> processErrorTransferResponse()
```

## Key Data Types

```go
// Standard Transfer Request
type TransferRequest struct {
    RequestMetadata    *RequestMetadata
    Patient            *PatientDetails
    Prescriber         *PrescriberDetails
    Prescription       *PrescriptionDetails
    SendingPharmacy    *PharmacyDetails
    ReceivingPharmacy  *PharmacyDetails
    PrimaryInsurance   *InsuranceDetails
    SecondaryInsurance *InsuranceDetails
}

// Response Types
RECEIVED  -> Callback follows
CONFIRMED -> Immediate success
ERROR     -> Failure (check retryable)
```

## Error Handling & Retry
- Retryable HTTP errors: 408, 429, 500, 502, 503, 504
- Exponential backoff: `3^retryCount` minutes
- Max retry count defined in `MAX_RETRY_COUNT`
- Non-retryable: move to error state, ops manual intervention

## Confluence References
- [BRD - Standard API Framework](https://phildotus.atlassian.net/wiki/spaces/PP/pages/3334668299)
- [Standard API Prescription Transfer](https://phildotus.atlassian.net/wiki/spaces/PE/pages/3781296132)
- ADR: `capi/adrs/fulfillment/pp-api-documentation-index.md`

## Testing Strategy
- Use test PP config pattern (`Famous Test Pharmacy NPI: 4211421112`)
- Mock auth provider for unit tests
- Full flow test: queue -> build -> send -> handle response/callback
- Verify StandardAPIPPLogs written to both MongoDB + Postgres

## Related Notes
- [[standard-api-pp-integration]] — Standard API framework deep-dive
- [[carepoint-integration]] — Legacy PP integration reference
- [[thrifty-white-integration]] — Legacy PP with async callback pattern
