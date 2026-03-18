---
type: "questions"
ticket: "FFE-2821"
title: "FFE-2821 Questions"
created: "2026-02-09"
tags: ["#questions", "#phil", "#payments", "#l2l3"]
---

# FFE-2821: Questions

> Parent ticket: [[FFE-2821]]

## Open
- [ ] **Is `PaymentMilestone.FinalCharge` pre-discount or post-discount?** — Critical for line item amount matching. If post-discount, we're double-counting the discount in `TotalAmount`. Ask Bidur/Abhyuday or trace the code path.
- [ ] **Should `UnitAmount` use 4 decimal places instead of 2?** — Braintree allows 4. Rounding to 2 causes `Qty x UnitAmount != TotalAmount` which may disqualify L3. Need to check if NMI also supports 4 decimals.
- [ ] **Should apostrophe be added to `SanitizeProductName` allowed chars?** — Braintree spec allows `'` but our regex strips it. Minor but technically non-compliant.
- [ ] **What's the rollback plan if L2/L3 causes processor rejections?** — Feature flags can disable, but should we add alerting thresholds?

## Answered
