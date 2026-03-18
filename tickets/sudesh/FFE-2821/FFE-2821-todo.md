---
type: "todo"
ticket: "FFE-2821"
title: "FFE-2821 TODO"
created: "2026-02-09"
tags: ["#todo", "#phil", "#payments", "#l2l3"]
---

# FFE-2821: TODO

> Parent ticket: [[FFE-2821]]

## Bugs / Fixes (High Priority)
- [x] **Resolve FinalCharge pre/post-discount question** — Verify if we're double-counting discount in TotalAmount (HIGH)
- [x] **Fix UnitAmount precision** — Use 4 decimal places to avoid `Qty x UnitAmount != TotalAmount` mismatch (MEDIUM)
- [x] **Apply TotalAmount/Discount and precision fixes to NMI** — Same issues as Braintree

## Enhancements
- [x] **Add apostrophe to SanitizeProductName** — Minor cosmetic fix
- [x] **Fire events when L2/L3 data is sent** — Per Abhyuday's request

## Testing
- [x] **Add PhilServer tests** — Per Puran's request to prevent regressions
- [ ] **Write testing notes for QA** — Usha requested these before it goes to QA
- [ ] **Verify in dev/stage** — Check DataDog logs for amount matching warnings

## Release
- [ ] **Scope release to NMI only first** — Per Shampa's direction, keep Braintree flags off
- [ ] **Get PRs out of Draft** — CAPI #23457 and PhilServer #394
- [x] **Release NMI/Braintree to feature env with feature flags enabled** 📅 2026-02-10 ✅ 2026-02-11
- [x] **Thoroughly test NMI/Braintree in feature env** 📅 2026-02-10 ✅ 2026-02-11
- [x] **Resolve PR comments from Santosh on payment PR** 📅 2026-02-10 ✅ 2026-02-11
- [ ] **Monitor payments after release** 📅 2026-02-10

## Docs
- [ ] **Write ADR for L2/L3 interchange optimization** — Create `capi/adrs/payment/l2-l3-interchange-optimization.md` covering architecture, field mappings, feature flags, release strategy, and known limitations. Match format of existing `payment-cloud-integration.md`. Reference links:
    - https://secure.nmi.com/merchants/resources/integration/integration_portal.php#methodology
    - https://www.nmi.com/developers/sdks-apis/
    - https://www.nmi.com/products/payment-gateway/
    - https://developer.paypal.com/braintree/docs/reference/general/level-2-and-3-processing/overview
    - https://developer.paypal.com/braintree/docs/reference/general/level-2-and-3-processing/required-fields/java/


