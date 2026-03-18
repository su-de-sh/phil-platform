---
type: "session-log"
date: "2026-02-19"
created: "2026-02-19 14:00"
domain: "phil"
tickets: ["FFE-2932"]
tags: ["#session", "#planning", "#partner-pharmacy", "#sterling", "#standard-api-pp"]
---

# Session: FFE-2932 — Sterling PP Integration Planning

## What We Did
- Deep-dived into the Standard API PP integration pattern (Carepoint, Albertsons, ThriftyWhite)
- Explored `service/partner/internal/` — common/, standard/, carepoint/, thriftywhite/ packages
- Read `partner_api.go` to understand the top-level routing
- Read `carepoint.json` config to understand the config JSON format
- Created a high-level implementation plan for Sterling (FFE-2932)
- Created a comprehensive brief for Claude Cowork to generate the implementation doc
- No code written — this was a planning-only session

## Key Learnings

### The Standard API PP Pattern
The partner pharmacy integration is a clean plugin architecture:
- **Config JSON** keyed by pharmacy NPI (`templates/config-templates/partner/<partner>.json`)
- **pspec action key** in config (`requestor`) → partner registers via `pspec.AddAction()`
- **Standard pipeline** handles queuing, logging, response routing — partner only handles the HTTP call
- `feature.standard.api.pp.enabled` = comma-separated NPI list for feature flag gating

### TriggerScriptTransferAPI Gap
`partner_api.go:147` `TriggerScriptTransferAPI()` **does NOT** have the `feature.IsStandardAPIEnabled(rx)` check — it jumps straight to a truepill switch and returns "not supported" for any other pharmacy. This needs fixing for Sterling.

Compare: `TriggerFillAndShipAPI`, `TriggerRunInsuranceAPI`, `TriggerStockCheckAPI` all check the feature flag first.

### Auth Types
- `common.APIKeyProvider` → static API key in header (Carepoint uses this)
- `common.TokenProvider` → JWT/Bearer token (Sterling will use this — 5-min TTL, needs caching)

### Partner Config Wiring
The config JSON's `requestor` key is a pspec action string. Each partner registers their handler in `init()` via `pspec.AddAction()`. The standard pipeline evaluates it with `pspec.EvaluateAttribute(ctx, ..., cfg.Requestor, rx, params)`. Params pass `logs` and `pConfig` to the handler.

Response routing: pipeline checks response type (CONFIRMED/ERROR/RECEIVED) and evaluates `cfg.OnConfirmedResponse` etc. — these can reuse standard actions or be partner-specific.

### Sterling Two-Step Flow
Unlike Carepoint (single transfer POST), Sterling requires:
1. POST /Customers — create patient record, get Sterling customer UUID
2. POST /CreateOrder — create order using the customer UUID

The `DrugId` (Sterling's drug UUID) needed for the order is a key **open question** — Phil only has NDC.

## Sterling Implementation Plan Summary

**7 files to create/modify:**
- `sterling_auth.go` — JWT cache with RWMutex, refresh < 30s before expiry
- `sterling_type.go` — LoginRequest/Response, CustomerRequest, OrderRequest structs
- `sterling_transformer.go` — TransferRequest → Customer/Order payloads
- `sterling_direct_transfer.go` — two-step HTTP calls
- `sterling_action.go` — pspec action registration
- `sterling.json` — partner config (NPI: 1225548480)
- `partner_api.go` — add feature flag check to TriggerScriptTransferAPI

**7 open questions** (mostly blocking, need Sterling input):
1. How to get Sterling DrugId UUID from NDC?
2. Is PrescriberId a Sterling UUID or can Phil pass NPI?
3. Does /Customers accept duplicate calls (idempotent)?
4. Is CustomerRxes required in POST /Customers?
5. What is Sterling's PartnerId for Phil?
6. Default StoreProfileSIGLanguageOptionId UUID?
7. Sandbox URL + test credentials?

## Key Files Referenced
- `capi/service/partner/partner_api.go` — router, lines 106-170
- `capi/service/partner/internal/carepoint/carepoint_action.go` — requestor pattern at line 335
- `capi/service/partner/internal/carepoint/carepoint_auth.go` — auth provider pattern
- `capi/service/partner/internal/common/standard_logs.go` — StandardAPIPPLogs
- `capi/service/partner/internal/common/auth.go` — Provider interface, TokenProvider vs APIKeyProvider
- `capi/templates/config-templates/partner/carepoint.json` — config format reference
- `capi/plib/data/pharmacy.go:39` — SterlingNPI constant + IsSterlingPharmacy()
- `capi/plib/feature/persistent_feature_flag.go:460` — IsStandardAPIEnabled()

## Open Questions / Next Steps
- Get answers to 7 Sterling open questions before implementing
- Sterling sandbox access needed for dev testing
- Ticket FFE-2932 — ENG READY, assigned to Sudesh
