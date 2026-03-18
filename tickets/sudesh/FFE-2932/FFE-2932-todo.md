---
type: "todo"
ticket: "FFE-2932"
title: "FFE-2932 TODO"
created: "2026-02-20"
tags: ["#todo", "#phil"]
---

# FFE-2932: TODO

> Parent ticket: [[FFE-2932]]

## Session 1 — Foundation
- [ ] Create `sterling/sterling_type.go` — Sterling CreateOrder request/response types + Transfer log model
- [ ] Create `sterling/sterling_auth.go` — JWT provider with 5-min token cache (`sync.RWMutex`)
- [ ] Create `sterling/sterling_action.go` — `init()` with stub pspec action `"sterling.transfer.prescriptionAction"`
- [ ] Modify `standard/standard.go` — add blank import `_ ".../sterling"` to trigger init
- [ ] Verify `go build ./...` passes

## Session 2 — Transformer
- [ ] Create `sterling/sterling_transformer.go` — `transformToSterlingRequest()`
- [ ] Connect transformer in `sterling_action.go` (replace stub)
- [ ] Write unit tests for transformer
- [ ] Confirm Sterling date format requirements from API docs

## Session 3 — Transfer Handler + Config
- [ ] Create `sterling/sterling_direct_transfer.go` — `sendPrescriptionTransferRequest()`
- [ ] Complete action handler: auth → transform → send → save Transfer record → return `TransferResponse`
- [ ] Add `1225548480` to `feature.standard.api.pp.enabled` in config
- [ ] Add Sterling config keys to `.properties` (apiUrl, authUrl, clientId, clientSecret)
- [ ] Write MongoDB datafix script to add `PartnerAPIConfig` to Sterling pharmacy doc

## Session 4 — Tests + Validation
- [ ] Unit test auth provider (mock HTTP, verify token cache hit/miss + refresh)
- [ ] Integration test against Sterling sandbox
- [ ] End-to-end: queue transfer for a Sterling order, verify `StandardAPIPPLogs` + `sterlingTransfers` + stage transition

## Code Review — Pre-Merge (2026-03-03)

### Must fix
- [ ] **OData filter injection** — `sterling_transformer.go:52-55`: patient names with single quotes (e.g. `O'Brien`) break the OData `$filter`. Escape `'` → `''` before interpolating into the filter string.

### Should fix
- [ ] **`apiTimeoutSeconds = 150` is very high** — `sterling_transformer.go:19`: 2.5-min timeout per HTTP call. Consider lowering or making configurable via pconfig.
- [ ] **Duplicate defer `logs.Save` + `logs.Update`** — `sterling_direct_transfer.go:25` and `:44`: verify this isn't double-saving. Other partners (Carepoint) only use `Update`.
- [ ] **Silent panic swallow** — `sterling_direct_transfer.go:46`: `recover()` in defer catches panics but doesn't log or re-panic. Masks root cause in prod.

### Resolve before merge
- [ ] **TODO(FFE-2932)** — `sterling_transformer.go:16`: populate `sterling.sig.language.option.id` in pconfig once confirmed with Sterling
- [ ] **TODO(FFE-2932)** — `sterling_type.go:21`: confirm `StoreProfileSIGLanguageOptionId` UUID with Sterling
- [ ] **TODO(FFE-2932)** — `sterling_type.go:53`: confirm whether Sterling accepts prescriber NPI or Sterling-specific UUID for `PrescriberId`

### Minor / cosmetic
- [ ] `mapGender` doesn't handle lowercase `"m"` / `"f"` — consider `strings.ToUpper` for robustness
- [ ] Event name `SterlingNewTransferSucceed` — grammatically `Succeeded`, but matches existing Carepoint pattern

## Open Questions (see [[FFE-2932-questions]])
- [ ] Confirm Sterling API field names for CreateOrder request (check API docs)
- [ ] Confirm Sterling response format for error cases (type mapping to ERROR/CONFIRMED/RECEIVED)
- [ ] Get sandbox credentials
