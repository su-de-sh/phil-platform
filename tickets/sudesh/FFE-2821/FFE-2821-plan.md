---
type: "plan"
ticket: "FFE-2821"
title: "FFE-2821 Plan"
created: "2026-02-09"
tags: ["#plan", "#phil", "#payments", "#l2l3"]
---

# FFE-2821: Plan

> Parent ticket: [[FFE-2821]]

## Goal
Reduce interchange fees ($70K-$120K savings) by enriching payment transactions with Level 2 and Level 3 data for both NMI and Braintree gateways.

## Approach
- Build L2/L3 data enrichment as an optional, non-blocking step during card transaction creation
- Implement per-gateway builders (NMI uses Direct Post API form encoding, Braintree uses Java SDK via PhilServer)
- Extract shared logic (product codes, commodity codes, sanitization, UOM mapping) into `gateway/common/payment_util.go`
- Gate each level independently per gateway via feature flags
- Failures are logged but never block the payment — L2/L3 is best-effort optimization
- Publish events on success for observability

## Alternatives Considered
- **Single unified builder for both gateways** — Rejected because NMI uses string/form-encoded amounts while Braintree uses float/JSON. The field formats and constraints differ enough that a shared builder would be more complex than separate ones with shared utilities.
- **Upgrade PhilServer Braintree SDK to v3.36.0+** — Would unlock `shippingTaxAmount` support, but carries risk of regression in a rarely-changed service. Deferred; we send 0 which is handled fine.

## Implementation Steps
1. Add L2/L3 field structs to `ChargePaymentRequest` model
2. Create NMI level helper with `buildLevel2Data` and `buildLineItems`
3. Create Braintree level helper with `BuildLevel2Data`, `BuildLevel3Data`, `buildLineItems`
4. Create shared `payment_util.go` for common logic
5. Wire L2/L3 blocks into `nmi_service.go` and `braintree_service.go` with error handling + event publishing
6. Add feature flags (4 total: L2/L3 x NMI/Braintree)
7. Add PhilServer endpoint mapping for Braintree Java SDK
8. Write unit tests for NMI builders
9. Add PhilServer tests (pending)
10. Release NMI first, monitor, then enable Braintree

## Dependencies
- PhilServer PR #394 must be deployed alongside CAPI PR #23457
- Feature flags must be configured in each environment before enabling
- Need confirmation from Shampa/Abhyuday on FinalCharge semantics before fixing amount mismatch bug
