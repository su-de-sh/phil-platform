---
type: "ticket"
ticket: "TBD-TW-NOT-SUPPORTED"
title: "Investigation: \"partner pharmacy is not supported\" error for ThriftyWhite API PP"
created: "2026-03-11"
last_updated: "2026-03-11"
status: "in-progress"
pr: ""
tags: ["#ticket", "#phil"]
---

# Investigation: "partner pharmacy is not supported" error for ThriftyWhite API PP

## Jira
_(Ticket not yet created — update with Jira link once available)_

## Summary
Orders routed to ThriftyWhite that are subsequently rerouted encounter a "partner pharmacy is not supported" error. This ticket tracks the investigation into the root cause and fix.

## Approach
Under investigation.

## Work Log

### 2026-03-11
- Opened investigation into "partner pharmacy is not supported" error occurring on ThriftyWhite reroute flow

## Steps to Reproduce
1. Route an order to a ThriftyWhite API PP location
2. Initiate a reroute from ThriftyWhite
3. Observe "partner pharmacy is not supported" error in Rx comments / logs

## Investigation Checklist
- [ ] Identify affected orders in Grafana (`app: capi_task`, `environment: phil_prod`)
- [ ] Check Rx comments on Ops Dashboard for error context and timestamps
- [ ] Check `thriftyWhiteWebhookCallbackLog` for callback history around reroute
- [ ] Check `thriftyWhiteDiscontinuePrescription` record status and referenceId
- [ ] Check `task_queue` in Postgres for task status at time of error
- [ ] Check event history (Admin > Dev Ops > Rx History) for event ordering

## Files Modified
_(None yet — under investigation)_

## Testing Notes
_(To be filled post-fix)_

## Linked Notes
- [[TBD-TW-NOT-SUPPORTED-todo]] — Actionable checklist
- [[TBD-TW-NOT-SUPPORTED-questions]] — Open questions & blockers
- [[TBD-TW-NOT-SUPPORTED-learnings]] — Lessons learned & gotchas

## PR
_(Not yet created)_

## Related
- ADR: `capi/adrs/fulfillment/thrifty-white-api-integration.md`
