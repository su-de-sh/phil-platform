---
type: "session-log"
date: "2026-02-19"
created: "2026-02-19 16:00"
domain: "phil"
tickets: ["FFE-2932", "FFE-2946", "FFE-2947", "FFE-2948", "FFE-2949"]
tags: ["#session", "#jira", "#sterling", "#partner-pharmacy", "#ticket-creation"]
---

# Session: Sterling — Jira Subtask Creation (FFE-2932)

## What We Did
- Created 4 Jira Sub-tasks under FFE-2932 for each Sterling API endpoint
- Renamed all 4 tickets to Option C naming convention (domain: area - description)
- Updated FFE-2932 scope: Refill endpoint `/RxCreateRefill` is now accessible (was blocked)
- Decided to fold infrastructure work (sterling_action.go, sterling.json, partner_api.go fix, pconfig) into FFE-2932 itself

## Subtasks Created

| Ticket | Title | Endpoint |
|--------|-------|----------|
| FFE-2946 | Sterling: Auth - JWT token provider | `POST /Login` |
| FFE-2947 | Sterling: Transfer - Patient registration | `POST /Customers` |
| FFE-2948 | Sterling: Transfer - Prescription order | `POST /CreateOrder` |
| FFE-2949 | Sterling: Refill - Submit refill request | `POST /RxCreateRefill` |

## Key Decisions
- **Subtasks vs sibling tickets**: Used Sub-task type so all 4 are children of FFE-2932 (each gets own key, shows under parent)
- **Naming convention**: Option C `"Domain: Area - description"` over API-path-based names — cleaner, context-appropriate
- **Infrastructure stays in FFE-2932**: auth wiring, pspec action, config JSON, partner_api.go fix, pconfig keys — not broken out separately
- **Dependency chain in descriptions**: Login → Customers → CreateOrder; Login → Refill (noted in each ticket body)

## Key Learnings

### Jira Sub-task Required Fields (FFE project)
Creating Sub-tasks in the FFE project requires 3 custom fields beyond summary/description:
- `customfield_10046` — Strategic Theme (e.g., `{"id": "11372"}` = "1 - PP Capacity")
- `customfield_10035` — Type Of Work (e.g., `{"id": "10028"}` = "Roadmap Feature")
- `customfield_10047` — Mfr - Client (e.g., `{"id": "10206"}` = "All Clients")
- Copy these from the parent ticket to be safe

### Jira MCP Tool — Use `mcp__atlassian__` Not `mcp__claude_ai_Atlassian__`
The `mcp__claude_ai_Atlassian__` tool set fails with "Server not found". Use `mcp__atlassian__` for all Jira/Confluence operations in this project.

### Refill Endpoint Now Unblocked
Sterling's `/RxCreateRefill` endpoint is now accessible via API docs. Was previously blocked.
The `Out of Scope` section in FFE-2932 needs updating.

## Open Questions / Next Steps
- Open questions from previous session still pending (DrugId UUID from NDC, PartnerId, etc.)
- Implementation can begin on FFE-2946 (Auth) as it has no blockers
- FFE-2947 and FFE-2949 both depend on FFE-2946
- FFE-2948 depends on FFE-2946 + FFE-2947
