---
type: "questions"
ticket: "FFE-2932"
title: "FFE-2932 Questions"
created: "2026-02-20"
tags: ["#questions", "#phil"]
---

# FFE-2932: Questions

> Parent ticket: [[FFE-2932]]

## Open
- [ ] What are the exact Sterling CreateOrder request field names and structure? (check https://philrxnewleafapi.docs.apiary.io)
- [ ] How does Sterling signal CONFIRMED vs RECEIVED vs ERROR in the response? (sync response or async callback?)
- [ ] What is the Sterling sandbox base URL and auth URL?
- [ ] Where are Sterling clientId/clientSecret stored for local dev? (Vault / .properties.local?)
- [ ] Does Sterling's `CreateOrder` return `orderUuid`, `patientUuid`, `prescriptionUuid` in the immediate response, or only after async processing? (impacts whether we need a callback)
- [ ] Do we need to store Sterling UUIDs for future refill requests? If so, which field on the Order/Rx model?

## Answered
- [x] Token expiry duration — **5 minutes** (confirmed in Jira ticket)
- [x] UUID ownership — **Sterling-generated** (not Phil-provided) (confirmed in Jira ticket)
- [x] Refill API access — **not yet available**, need to request access from Sterling API docs portal
- [x] Transfer API access — **available now**, no blockers to start (Sudesh comment 2026-02-17)
