---
type: "learning"
date: "2026-02-09"
tags: ["#payments", "#braintree", "#level2", "#level3", "#validation"]
---

# Braintree Level 2/3 Field Validation Reference

## Amount Matching — The Most Important Thing

Braintree processors verify this formula:
```
Transaction Amount = Sum(LineItem.TotalAmount) + TaxAmount + ShippingAmount + ShippingTaxAmount
```

And per line item:
```
LineItem.TotalAmount = (Quantity × UnitAmount) - LineItem.DiscountAmount
```

If these don't balance, the transaction still goes through but **won't qualify for L2/L3 interchange rates**.

## Level 2 Required Fields

| Field | Constraints | Our Implementation |
|-------|------------|-------------------|
| `taxAmount` | 0.1%–22% (Visa), 0.1%–30% (Mastercard) | `StateSalesTaxf()` clamped to ≥ 0 |
| `purchaseOrderNumber` | Max length varies | `OrderNumber` |
| `shippingAmount` | ≥ 0 | `DeliveryChargef()` clamped to ≥ 0 |
| `taxExempt` | Boolean | `true` when taxAmount ≤ 0 |

**Note:** Tax-exempt transactions may not qualify for L2 rates but can still get L3 rates.

## Level 3 Transaction Fields

| Field | Constraints | Our Implementation |
|-------|------------|-------------------|
| `discountAmount` | ≥ 0 | `GetTotalDiscountf()` clamped |
| `shipsFromPostalCode` | String | Partner pharmacy zip, sanitized |
| `shippingPostalCode` | String | Order address zip, sanitized |
| `shippingCountryCode` | Alpha-3 | Hardcoded `"USA"` |
| `shippingTaxAmount` | ≥ 0 | `0` (SDK v3.14.0 doesn't support it) |

## Line Item Fields

| Field | Type | Constraints | Max Length |
|-------|------|------------|-----------|
| `name` | String | Alphanumeric + `' . - space` | 35 chars |
| `kind` | Enum | `"debit"` or `"credit"` | — |
| `quantity` | BigDecimal | > 0, up to 4 decimals | — |
| `unitAmount` | BigDecimal | ≥ 0, up to **4 decimals** | — |
| `totalAmount` | BigDecimal | Up to 2 decimals | — |
| `taxAmount` | BigDecimal | ≥ 0, up to 2 decimals | — |
| `discountAmount` | BigDecimal | ≥ 0, up to 2 decimals | — |
| `productCode` | String | Alphanumeric + `' . - space` | **12 chars** |
| `commodityCode` | String | Alphanumeric | **12 chars** |
| `unitOfMeasure` | String | Alphanumeric | 12 chars |

## Key Gotchas

### Zero Values Are Now OK
Braintree deprecated `MUST_BE_GREATER_THAN_ZERO` for `taxAmount` and `discountAmount`. Now only `CANNOT_BE_NEGATIVE` is enforced. Zero is safe.

### UnitAmount Allows 4 Decimal Places
Using only 2 decimals causes `Qty × UnitAmount ≠ TotalAmount` for non-round divisions. Use 4 decimals to minimize rounding error.

### Character Allowlist Includes Apostrophe
Braintree allows `'` in name, productCode, commodityCode, unitOfMeasure. Our sanitizer strips it.

### ShippingTaxAmount SDK Limitation
Braintree Java SDK v3.14.0 doesn't have `shippingTaxAmount()`. Needs v3.36.0+. For US merchants, zero shipping tax is fine. EU/UK may reject zero when shipping amount is non-zero.

### PhilServer Guards
PhilServer's `addLineItem()` skips fields with null/zero values using `compareTo(BigDecimal.ZERO)` guards. So CAPI sending `0.00` for taxAmount means PhilServer still calls `lineItem.taxAmount(0.00)` (it checks `>= 0`).

## Reference
- [Braintree L2/L3 Overview](https://developer.paypal.com/braintree/docs/reference/general/level-2-and-3-processing/overview)
- [Braintree L2/L3 Required Fields](https://developer.paypal.com/braintree/docs/reference/general/level-2-and-3-processing/required-fields)
- [Braintree Line Item Reference](https://developer.paypal.com/braintree/docs/reference/response/transaction-line-item)
- [[nmi-level23-field-naming]] — NMI equivalent reference
- [[session-2026-02-09-1900]] — Session where this was compiled
