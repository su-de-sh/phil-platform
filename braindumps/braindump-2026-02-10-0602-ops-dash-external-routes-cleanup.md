---
type: "braindump"
domain: "project-specific"
project: "phil-platform"
date: "2026-02-10"
created: "2026-02-10 18:02"
themes: ["code-cleanup", "dead-code", "ops-dashboard", "external-api"]
tags: ["#braindump", "#raw-thoughts", "#phil-platform", "#cleanup"]
status: "captured"
energy_level: "medium"
emotional_tone: "neutral"
confidence: "high"
---

# Braindump: Investigate OpsDash External Routes for Removal

## Raw Thoughts
Bidur BK asked me to check if the `setOpsDashExternalRoutes` endpoints are still in use and can be removed:

```go
func setOpsDashExternalRoutes(c pweb.Controller) {
    c.Get("/api/cs/v1/external/users/:userId/cards/:cardType", GetCardsForExternalAPI)
    c.Get("/api/cs/v1/external/prescriptions/:rxId/rx-overview", getRxOverviewForExternalAPI)
    c.Post("/api/cs/v1/external/prescriptions/:rxId/stock-check/completed", ppdash.StockCheckCompletedRequest{}, stockCheckCompleted)
}
```

## Action Items

### Immediate
- [ ] Investigate if these 3 external API routes are still being called by any client 📅 2026-02-12
  - `GET /api/cs/v1/external/users/:userId/cards/:cardType` → `GetCardsForExternalAPI`
  - `GET /api/cs/v1/external/prescriptions/:rxId/rx-overview` → `getRxOverviewForExternalAPI`
  - `POST /api/cs/v1/external/prescriptions/:rxId/stock-check/completed` → `stockCheckCompleted`
- [ ] Check API logs/metrics for recent traffic on these endpoints 📅 2026-02-12
- [ ] If unused, create PR to remove the routes and handler code 📅 2026-02-14

## Investigation Notes
*To be filled during investigation:*
- [ ] Check Datadog/logs for hits on these endpoints
- [ ] Search codebase for any internal callers
- [ ] Check if any external service (e.g., ops dashboard frontend) calls these

## Connections
- **Requested by:** Bidur BK
- **Relevant Projects:** [[04-projects/phil-platform/PROJECT-OVERVIEW|Phil Platform]]

---

*Processed by COG Brain Dump Analyst*
