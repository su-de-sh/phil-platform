---
type: "learnings"
ticket: "FFE-2821"
title: "FFE-2821 Learnings"
created: "2026-02-09"
tags: ["#learnings", "#phil", "#payments", "#l2l3"]
---

# FFE-2821: Learnings

> Parent ticket: [[FFE-2821]]

## Gotchas
- `DeliveryChargef()` and `FinalChargef()` return `-1` on empty/parse error — always use `ClampToZero()` to guard against negative values
- PhilServer Braintree SDK is v3.14.0 — `shippingTaxAmount` method not available until v3.36.0+, but sending 0 is handled gracefully
- NMI product code max is 12 (Visa) / 15 (Mastercard) — we use 12 to be safe across all card networks
- Braintree `name` max is 35 chars, NMI `description` max is 50 chars — `SanitizeProductName` takes a `maxLength` param to handle both
- NMI uses string amounts (form-encoded), Braintree uses float amounts (JSON) — different formatting paths required
- NMI L2 discount uses `PromoDiscountf() + OneTimeDiscountf()`, Braintree uses `GetTotalDiscountf()` — same calculation but different call sites
- L3 data requires L2 to also be present for interchange qualification — L3 without L2 is pointless
- Error 95809 "Product code is too long" was fixed by using `ndc.Sanitize()` to strip dashes before truncating

## Key Insights
- L2/L3 enrichment should always be non-blocking — if it fails, the payment still goes through. This is a cost optimization, not a functional requirement.
- Braintree's amount matching formula: `TotalAmount = (Qty x UnitAmount) - DiscountAmount`. Getting this wrong doesn't reject the payment but prevents interchange downgrade.
- Zero values for `taxAmount`/`discountAmount` are now allowed by Braintree (deprecated `MUST_BE_GREATER_THAN_ZERO` errors) — no need to skip L2/L3 for tax-exempt orders.
- Release strategy matters: NMI first to monitor cost savings before enabling Braintree reduces blast radius.

## Useful References
- [Braintree L2/L3 Required Fields](https://developer.paypal.com/braintree/docs/reference/general/level-2-and-3-processing/required-fields/java/)
- [Braintree L2/L3 Overview](https://developer.paypal.com/braintree/docs/reference/general/level-2-and-3-processing/overview)
- Field mapping doc: linked in Jira ticket description
