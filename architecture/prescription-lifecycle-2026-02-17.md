---
type: "architecture"
created: "2026-02-17"
last_updated: "2026-02-17"
domain: "phil"
tags: ["#architecture", "#prescription-flow", "#lifecycle", "#reference"]
---

# Prescription Lifecycle — Complete Reference

## Ingestion Channels

| Channel | System | Entry Point |
|---------|--------|-------------|
| eRx | BestRx API callback | `controller/bestrx_controller.go` |
| Fax | Phaxio → PhilRx | Fax: (888) 975-0603 |
| Phone | Call → manual BestRx entry | Phone: (855) 977-0975 |
| MD Dashboard | Doctor submits | `controller/md_dashboard_*.go` |
| PP Dashboard | Partner pharmacy | `controller/pp_dash_*.go` |
| CS Dashboard | Ops manual entry | `controller/cs_dash_rx_controller.go` |

All converge into `CreateNewRx()` in `capi/service/rxprocess/internal/rx_ingest.go`.

## Processing Stages (Sequential)

```
Intake → Enrollment → Scrub → Route → Transfer → Claims → Price Check → Payment → Stock → Fill/Ship → Delivery
                                                                                                        ↓
                                                                                              Refill (loops to Claims)
```

### 1. Script Intake & Validation
- BestRx data entry → API callback → CAPI
- `HandleRxValidation()` runs pspec rules OR AI validation
- Validates patient (name, DOB, phone, address), drug (NDC, qty, SIG, DAW), prescriber (NPI)
- Failures → 12+ MissingInfo exception types

### 2. Patient Enrollment
- Auto-comm sent (Twilio SMS / Mandrill email)
- Patient provides: insurance cards, address, HIPAA auth, coupon enrollment
- Patient merge: two-pass algorithm (strict then fuzzy)
- Insurance auto-ranking: Commercial > Medicare > Tricare > Medicaid

### 3. Scrub
- Insurance verification (active, valid, not DNB)
- Coupon eligibility check
- DNB detection: substrings "Do not bill", "DNB", "Discount card", "Coupon"

### 4. Route
- Select partner pharmacy based on: active status, insurance contracts, location, capacity, program rules, cash-only capability
- Attach routing instructions (which insurance to bill, coupon handling)

### 5. Script Transfer
- `QueueTransferRequest()` → async task queue
- 99% via BestRx workflow code 7 (TransferredOut)

### 6. Claim Adjudication
- `QueueRunInsuranceRequest()` → PP runs claim
- BestRx codes: 0=Entered, 15=Approved, 16=Rejected, 21=Reversed, 24=Hold
- 6 claim types: BestRx (hard), EZScript (soft), Virtual, Dummy, Pharmacy, Single Checkout

### 7. Price Verification
- Triggers: no pre-routing claim, price mismatch >$1, special drugs, first fill, Sprout rules, SSC mismatch, Rx modified
- Checks copay accuracy, gross profit, reimbursement

### 8. Payment Approval
- Patient sent approval link (SMS/email)
- Reviews and approves copay
- Stripe/Braintree processing

### 9. Stock Check
- `QueueStockCheckRequest()` → PP confirms availability
- Out of stock → StockException → may reroute

### 10. Fill & Ship
- `QueueFillAndShipRequest()` → PP dispenses
- Shippo generates shipping label
- Carriers: USPS, GSO

### 11. Delivery & Refill Cycle
- Shippo webhooks → PhilServer → CAPI event handler
- Statuses: PRE_TRANSIT → TRANSIT → DELIVERED
- Refill triggered at ~86% of days of supply
- `TriggerRefillDue` job → loops back to Stage 6

## Exception Flows

| Exception | Trigger | Resolution |
|-----------|---------|------------|
| Prior Auth (PA) | Claim rejected, PA required | CoverMyMeds → MD submits → Payer decides |
| Appeal | PA denied | Appeal submitted → Payer re-reviews |
| Tier Exception | Higher-tier pricing | Request lower-tier |
| Formulary Exception | Non-formulary drug | Request coverage |
| Insurance Exception | PP can't bill | Returns to Phil → resolve → re-route |
| Payment Exception | Charge fails | Patient contacted for new payment |
| Stock Exception | Drug unavailable | Reroute to another PP |
| Alternative Med | Patient wants cheaper | MD consulted |
| Reroute | Address change (new state) | New PP selected |
| Missing Info | Invalid patient/drug/MD data | Ops resolves or MD contacted |

## Data Model

Each **Prescription** has `CurrentOrder` with 5 milestones:
1. **NewRxMilestone** — Script review, routing, transfer
2. **InsuranceMilestone** — Claims, PA, appeals
3. **PaymentMilestone** — Approval, charging
4. **DeliveryMilestone** — Shipping, tracking, delivery
5. **RefillMilestone** — Refill auth, fax tracking

Central dispatcher: `MoveRxToStage` in `capi/plib/data/orchestrator.go` (30+ stages)

## Ops Dashboard Card Columns

```
ScrubAndRoute → RunInsurance → StockCheck → FillAndShip → ChargeAndShipReady → Shipped
       ↓               ↓             ↓
  CallCustomer    PA/Appeal     StockException
  InsuranceExc    AltMed        Reroute
  Transfer        HCP Support   NegativeMargin
```

## SLA Thresholds

| Queue | Card | SLA |
|-------|------|-----|
| PhilRx | New Orders (Data Entry) | 20 min |
| PhilRx | Route New Orders | 2 hrs |
| PhilRx | Start PA | 8 hrs |
| PhilRx | Transfer Pending | 2 hrs |
| PhilRx | Charge and Ship | 2 hrs |
| PP | Any | 6 hrs (business hours) |
| MDO | Any | 4 hrs |
| Insurance | Any | 3 days |
| Patient | Any | 8 hrs |

## Systems Involved

**Core:** CAPI (Go), AAPI (Ruby), Phil-Me (React), Phil-AI (Python), PhilServer (Java), pspec (rules engine)
**Pharmacy:** BestRx
**Comms:** Twilio (SMS), Mandrill (email), Slybroadcast (voicemail), Phaxio (fax)
**Payment:** Stripe, Braintree
**Shipping:** Shippo → USPS, GSO
**PA:** CoverMyMeds
**Support:** Zendesk
**Database:** MongoDB (primary), PostgreSQL (reporting, via Phil-Data-Stream)
**AI:** AWS Bedrock, Claude, Gemini
**Monitoring:** DataDog, Mixpanel
