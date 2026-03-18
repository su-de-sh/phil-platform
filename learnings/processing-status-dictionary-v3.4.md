---
type: learning
date: 2026-03-11
created: 2026-03-11
domain: phil-platform
tags: [processing-status, order-status, data-dashboard, reference]
source: "Revised Phil Processing Status Dictionary 3.4 (Jan 23, 2026)"
---

# Phil Processing Status Dictionary v3.4

> Reference document for all processing statuses and sub-statuses shown in the Data Dashboard. Version date: Jan 23, 2026.

## Status Overview

Processing statuses appear in one column in the Data Dashboard. Sub-statuses appear in the next column for additional granularity. Sub-status is blank when the order is in typical workflow steps.

## In Progress: Script Review

Script received from provider — PhilRx reviews, asks patient/prescriber for clarifications if needed, prepares enrollment.

**Sub-statuses:**
- **Clarification with Patient about information provided** — PhilRx needs more info from patient (DOB, name spelling, etc.)
- **Following up with Patient about contact info** — Initial SMS failed, using alternate contact method
- **New Rx Received for Existing Medication** — New script for existing med; determining if it replaces current Rx or goes on hold

## In Progress: Patient Enrollment

Waiting for patient to confirm insurance, delivery address, and coupon enrollment authorization.

**Sub-statuses:**
- **Patient has not yet enrolled - PhilRx is following up** — Multiple reminders being sent
- **Need Patient HIPAA Authorization** — Patient declined or hasn't accepted HIPAA auth
- **Need Patient Coupon Enrollment** — Patient didn't enroll in coupon during My.Phil enrollment (only if coupon required)
- **Following up with Patient about contact info** — Initial SMS failed, using alternate method
- **Need Patient Info from Prescriber** — Waiting for HCP to provide patient contact info
  - *Missing phone number* — HCP contacted for phone number
  - *SMS failed* — HCP contacted for alternate phone/email
  - *Incorrect/Landline phone number* — HCP contacted for alternate phone/email

## In Progress: Obtaining Coverage

Patient enrolled, insurance provided. PhilRx verifying insurance, checking price, initiating PAs/Appeals, transferring to partner pharmacy.

**Sub-statuses:**
- **Insurance Exception, open question with patient** — Missing info, reaching out to patient
- **Insurance Exception, open question with prescriber** — Missing info, reaching out to prescriber
- **PhilRx checking coverage** — Verifying patient benefits
- **PhilRx reviewing price correctness** — Final price check
- **PhilRX prepping a PA** — Preparing Prior Authorization
- **PhilRx moving this order forward** — Transitioning to next phase
- **Need chart notes from prescriber** — PA submitted; payer requesting chart notes from HCP
- **Need ICD-10/TF From prescriber** — Payer needs ICD-10 or Tried-and-Failed docs for PA/TE/FE
- **Need PA Clinical Questions Completed** — Provider needs to answer medical questions for PA
- **Need PA submission from prescriber** — PA prepared; pending MD submission
- **Need appeal submission from prescriber** — Appeal prepared; pending MD submission
- **Need TE submission from prescriber** — Tier Exception prepared; pending MD submission
- **Need FE submission from prescriber** — Formulary Exception prepared; pending MD submission
- **Need PA determination from Payer** — PA submitted by MD; waiting on insurance
- **Need appeals determination from Payer** — Appeal submitted by MD; waiting on insurance
- **Need TE determination from Payer** — TE submitted by MD; waiting on insurance
- **Need FE determination from Payer** — FE submitted by MD; waiting on insurance
- **PAP in progress** — Patient Assistance Program application initiated (if offered)
- **Need Rx substitution from prescriber** — Awaiting alternate medication from MD
- **Waiting on patient insurance info** — Patient indicated current insurance is outdated; providing new info
- **Need Patient Coupon Enrollment** — Following up with patient to enroll in coupon
- **Insurance Exception** — Troubleshooting insurance with patient
- **PA not determined** — No PA decision received; order continuing without it
- **PA approved** — Insurance approved previously rejected claim
- **PA denied** — Insurance rejected claim again; remains uncovered

## In Progress: Payment Approval

Prescription copay available for patient review. Patient provides credit card and approves payment.

**Sub-statuses:**
- **Waiting for patient to approve payment** — Copay provided, notification sent
- **Patient has not yet paid - PhilRx is following up** — Multiple reminders being sent

## In Progress: Preparing to Ship

Prescription being dispensed and prepared for shipment. Includes time awaiting carrier pickup.

**Sub-statuses:**
- **Following up with patient on payment issue** — Original payment failed; pending new payment info
- **Awaiting Carrier Pickup** — Packaged, ready for next carrier pickup
- **Pharmacy waiting for more stock from Phil** — Partner pharmacy out of stock; awaiting replenishment

## Fulfilled: Shipped by Phil

Rx has been shipped to the patient.

**Sub-statuses:**
- **Order shipped** — In transit to patient
- **Order delivered** — Delivery confirmed
- **Open question with patient: Delivery failed** — Delivery issue (failed delivery, returned package)
- **Following up with patient for delivery** — Reaching out to confirm receipt
- **Patient requested refund** — Refund being issued (lost shipment, patient doesn't want refill, medication returned)

## Paused by Patient

Patient chose to pause or reschedule. Can unpause anytime via MyPhil or Patient Support.

**Sub-statuses:**
- **Rescheduled until [date]** — Patient rescheduled to a future date
- **Patient Paused Order** — Patient paused; refill reminders may still be sent

## Refill Not Due

Too early to refill — open claim at another pharmacy or recent pickup within 30/90 days.

**Sub-statuses:**
- **Refill not due** — Shows updated refill date
- **On hold** — New Rx received; on hold until current Rx completes all fills

## Pended

Prescription pended due to inactivity thresholds. Can be un-pended if resolved.

**Sub-statuses:**
- **Pended: Insurance exception** — Insurance exception for extended period
- **Pended: Payment exception** — Payment exception for extended period (e.g., failed CC, no response)
- **Pended: Patient decision** — Waiting on patient to decide fill method (program-specific)
- **Pended: Prescriber action** — Waiting on prescriber action
- **Pended: Coverage denied** — Coverage denied by insurer (program-specific)
- **Pended: No enrollment response** — Patient hasn't enrolled for extended period
- **Pended: No payment approval** — Patient hasn't approved payment for extended period
- **Pended: Prescriber denied request for more refills** — Prescriber denied refills (office visit needed, patient no longer taking Rx, no response)
- **Pended: No refill request** — No refills remaining; prescriber requested no refill auth prompts
- **Pended: Pharmacies not contracted** — Patient's insurance not contracted with Phil network pharmacies; transfer offered
- **Pended: Prescriber did not respond to refill request** — No refills remaining; prescriber unresponsive to refill auth

## Archived

Prescription canceled or not moved forward by patient or HCP.

**Sub-statuses:**
- **Archived: Transfer Out - SP Mandated Transfer** — Payer-mandated specialty pharmacy
- **Archived: Transfer Out - Patient Canceled** — Patient requested cancellation
- **Archived: Transfer Out - Pharmacy Not Contracted** — No contracted partner pharmacy
- **Archived: Transfer Out - Patient Local Pickup Transfer** — Patient opted for local pickup
- **Archived: Transfer Out - Other** — Other transfer-out reasons
- **Archived: Patient Unresponsive** — Archived due to no response (3 variants below)
  - *Enrollment* — Not enrolled for 14+ days
  - *Payment* — Not approved copay for 14+ days
  - *PAP* — Not responded since PAP initiated for 14+ days
- **Archived: No refills** — No refills on file
- **Archived: Duplicate Rx** — Duplicate prescription received
- **Archived: Alt med Prescribed - HCP** — Prescriber canceled; prescribing alternative
- **Archived: Govt Insurance cannot be filled** — Government insurance (if program doesn't accept)
- **Archived: No Prescriber Response** — HCP unresponsive for 14+ days

## General Sub-statuses (can appear in any status)

- **Open question with patient for transfer** — Waiting for patient to provide transfer pharmacy
- **Following up with patient about communications** — Patient may have unsubscribed; support reaching out
- **Open question with patient** — Miscellaneous clarifications needed from patient
- **Open question with prescriber** — Miscellaneous clarifications needed from prescriber
- **Transfer in progress** — Script being transferred out of Phil
- **Need Rx Clarification from Prescriber** — Waiting for HCP to provide Rx info (sig, quantity, DOS)
- **Need Patient Info from Prescriber** — Waiting for HCP to provide patient contact info
- **Need Info from Prescriber - Other** — Waiting for miscellaneous info from HCP

## Next Fill Statuses (appear after shipment, before next refill)

- **Archived (Detailed Reason)** — Order archived; no refill will process (see Archived section)
- **Active: Next Refill (Date)** — Refill will begin processing on listed date
- **Rescheduled by Patient until (Date)** — Patient rescheduled to future date
- **Patient Paused** — Patient paused the order
- **Pended: (reason) (Date)** — Issue processing next refill (see Pended section)
- **No refills / refill auth** — No refills remaining; Phil reaching out to prescriber. Detailed reasons:
  - *Need Office Visit* — Patient must see provider for more refills
  - *No longer taking Medication* — HCP says patient stopped
  - *Patient not on file* — Patient no longer with this HCP
  - *No response from MD* — HCP unresponsive to refill request
  - *Prescriber preference no refill authorizations* — HCP prefers no refill contact from Phil
  - *Refill denied* — Prescriber denied without specific reason
  - *Refills not applicable* — Refills not applicable for patient/medication
