---
type: "learning"
created: "2026-02-19"
tags: ["#data-fix", "#mongodb", "#medication-price", "#reporting-scripts"]
---

# Medication Price Data Fix Pattern

When correcting a medication price for an order, update all 3 collections:

```js
db.order.updateOne(
  { orderNumber: "<order-number>" },
  {
    $set: {
      "paymentMilestone.medicationPrice": "<price>",
      "paymentMilestone.finalCharge": "<price>",
    }
  }
);

db.reconciliationItem.updateOne(
  { orderNumber: "<order-number>" },
  { $set: { "finalCharge": "<price>" } }
);

db.claimLog.updateOne(
  { orderNumber: "<order-number>" },
  { $set: { "price": "<price>" } }
);
```

Do **not** update `prescription` directly — `order` collection is the source of truth for pricing records.

Reference: BRUN-5353, also seen in another script updating order 3742-2712-9557.
