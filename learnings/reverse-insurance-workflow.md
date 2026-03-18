---
type: "learning"
created: "2026-02-17"
last_updated: "2026-02-17"
domain: "phil"
tags: ["#learning", "#reverse-insurance", "#claim", "#workflow", "#background-job"]
---

# Reverse Insurance / Cash Claim Workflow

## What It Is
When Phil submits a claim to a partner pharmacy (PP) on a patient's behalf, the claim must be reversed if the patient does not approve payment within a set number of days. This releases the patient's insurance benefit so it is not consumed by an unshipped order.

## Time Thresholds
- **TruePill pharmacies** → reverse after **10 days** from claim date
- **All other pharmacies** → reverse after **13 days** from claim date
- A 90-day outer window is used as a safety net for Rxs missed in prior job runs

TruePill is identified by matching the pharmacy NPI against the `truepill.pharmacies.details` config list.

## Scheduled Job: `REVERSE_INSURANCE`
**File:** `capi/app/job/rxworkflow/reverse_insurance.go`

Runs daily. Steps:
1. Queries orders where `paymentMilestone.claimDate` is between 90 days ago and 10 days ago, excluding statuses `COMPLETED`, `CASH_REVERSED`, `PAYMENT_AUTHORIZED`
2. Applies partner-specific thresholds (10 vs 13 days) in a second pass
3. Runs each order through `ShouldReverseClaim()` to confirm eligibility
4. Moves eligible orders to `StartClaimReversal` stage
5. Logs "Reverse insurance/cash (job)" comment on Rx

## Eligibility: `ShouldReverseClaim`
**File:** `capi/service/rxprocess/internal/rx_claim.go`

Returns `true` (should reverse) only when:
- Order has NOT shipped
- Claim is NOT already reversed or being reversed
- Payment is NOT authorized or complete
- NOT a cash order marked "ship for later"
- AND at least one claim type was applied (single-checkout, cash/consignment offer, pre-routing, PP-processed claim)

## Process Stages

### `StartClaimReversal`
- Insurance orders → sets `InsuranceMilestone.Status = REVERSE_INSURANCE`
- Cash orders → sets `ShouldReverseCashClaim = true`
- PP picks up the flag and performs the actual B1 reversal automatically
- If no PP claim exists yet → skips directly to `ClaimReversalCompleted`

### `ClaimReversalCompleted`
Triggered by PP callback (`POST /api/cs/v1/prescriptions/:rxID/claim-reversed`) or immediately if no PP claim existed.
- Insurance orders → `InsuranceMilestone.Status = INSURANCE_REVERSED`
- Cash orders → `PaymentMilestone.Status = CASH_REVERSED`
- Resets stock check and delivery milestones (Rx re-enters fulfilment pipeline)
- Clears attached claims and partner claim data
- Publishes `DashboardInsuranceReversed` event

## The Flow Is Fully Automated
- Phil sets the reversal flag → PP performs the B1 reversal → PP calls back Phil to confirm → Phil completes the stage
- No manual intervention needed in the standard path
- Manual path via OPS dashboard ("Put Back and Reverse") exists as an exception

## Other Trigger Points for `StartClaimReversal`
| Trigger | Context |
|---|---|
| Scheduled job | Standard daily automated path |
| OPS dashboard | "Put Back and Reverse" — ops agent action |
| Rx archive | Reversal triggered when archiving an Rx |
| Rx pause | Reversal triggered when pausing an Rx |
| One-time action | Manual automation action |

## Milestone Status Reference
| Status | Meaning |
|---|---|
| `REVERSE_INSURANCE` | Reversal in progress — PP is processing |
| `INSURANCE_REVERSED` | Insurance claim fully reversed |
| `CASH_REVERSED` | Cash claim fully reversed |
| `PAYMENT_AUTHORIZED` | Patient approved — reversal skipped |
| `COMPLETED` | Payment settled — reversal skipped |
| `NOT_INITIATED` | Milestone reset (e.g. ship-for-later) |

## Key Files
- `capi/app/job/rxworkflow/reverse_insurance.go` — Job definition
- `capi/service/rxprocess/internal/rx_claim.go` — `ShouldReverseClaim`, `TriggerReverseClaimProcess`, `ClaimReversalCompleted`
- `capi/service/prescription_action_service.go` — Orchestrator routing for claim stages
- `capi/service/partner/internal/truepill/truepill_util.go` — `IsTruePillSupportedPharmacy`
- `capi/service/partner/internal/carepoint/carepoint_b1_claim.go` — CarePoint B1 reversal API
- `capi/plib/data/orchestrator.go` — Stage constants (`StartClaimReversalStage`, `ClaimReversalCompletedStage`)
- `capi/plib/data/milestones.go` — Milestone status constants
