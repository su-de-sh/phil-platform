---
type: "learning"
date: "2026-02-09"
tags: ["#payments", "#nmi", "#level2", "#level3"]
---

# NMI Level 2/3 Field Naming Convention

## The Gotcha
NMI uses `item_` prefix for Level 3 line items, NOT `product_`. This is easy to get wrong because some documentation examples show different patterns.

## Correct Field Names

### Level 2 Fields (Required for US)
```
tax                    # Total tax amount
ponumber               # Purchase order number
shipping_postal        # Destination ZIP code
```

### Level 2 Fields (Optional)
```
shipping               # Shipping amount
summary_commodity_code # MCC code (5912 for pharmacy)
ship_from_postal       # Origin ZIP code
discount_amount        # Total discount
```

### Level 3 Line Item Fields (1-based indexing)
```
item_product_code_1     # NDC or product identifier
item_description_1      # Product name (max 50 chars for NMI)
item_unit_cost_1        # Unit price
item_quantity_1         # Quantity
item_unit_of_measure_1  # EA, BTL, BX, PK, KT, etc.
item_commodity_code_1   # UNSPSC code (51101500 for pharmaceutical)
item_tax_amount_1       # Tax for this line
item_tax_rate_1         # Tax rate percentage
item_discount_amount_1  # Discount for this line
item_discount_rate_1    # Discount rate percentage
item_total_amount_1     # Line total
```

## Common Mistakes
- Using `product_sku_#` instead of `item_product_code_#`
- Using `product_description_#` instead of `item_description_#`
- Using 0-based indexing instead of 1-based
- Including VAT fields for US transactions (not needed)

## Duplicate Charge Protection

NMI rejects charges with the **same amount on the same card** if attempted too quickly — throws a payment exception. The cooldown period is **~20 minutes** before retrying the same amount.

## Line Item TotalAmount — Excludes Tax

`item_total_amount_#` is the **pre-discount, pre-tax** line item total.

**Formula in `nmi_level_helper.go`:**
```
TotalAmount = FinalCharge + DiscountAmount   (pre-discount amount)
TaxAmount   = StateSalesTaxf()               (separate field)
```

NMI expects to apply: `(Qty × UnitCost) - Discount + Tax = Final Charge`

Tax is sent separately at two levels:
- **Level 2**: `tax` field (transaction-level total tax)
- **Level 3**: `item_tax_amount_#` and `item_tax_rate_#` (per line item)

This is consistent with Braintree's approach — see [[braintree-l2l3-field-validation]].

## Reference
- [[session-2026-02-09-1430]] - Session where field naming was discovered and fixed
- [[session-2026-02-17-1900]] - Session confirming TotalAmount excludes tax
