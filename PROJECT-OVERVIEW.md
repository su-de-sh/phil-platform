---
type: "project-overview"
project: "Phil Platform"
slug: "phil-platform"
created: "2026-02-09"
status: "active"
tags: ["#project", "#phil", "#healthcare", "#go", "#react", "#ruby"]
---

# Phil Platform

## What is this project?
Comprehensive healthcare/pharmaceutical platform handling prescription management, fulfillment, patient services, and pharmacy operations. End-to-end prescription services through multiple interconnected services.

## Tech Stack
- **CAPI** — Go 1.23 monolith (core API, MongoDB + PostgreSQL)
- **AAPI** — Ruby/Sinatra + AngularJS (ops dashboard)
- **Phil-Me** — React 16 + Redux (patient app)
- **Phil-AI** — Python/FastAPI (AI/ML orchestration)
- **Phil-Enroll** — Go Buffalo (enrollment)
- **Thanos** — Go Buffalo (internal tools)
- **PhilServer** — Java/Spring (third-party integrations)

## Repository
`/Users/sudesh/Developer/phil` — monorepo

## Key Areas
- Prescription flow (ingestion -> validation -> insurance -> pricing -> fulfillment -> shipping)
- Partner pharmacy integrations
- Patient-facing app
- Ops dashboard
- AI-assisted automation

## Project Resources
- [[braindumps/|Braindumps]]
- [[architecture/|Architecture Decisions & Notes]]
- [[tickets/|Ticket Work Logs]]
- [[learnings/|Codebase Learnings]]
- [[debugging/|Debugging Notes]]
- [[patterns/|Code Patterns & Conventions]]

---

*This overview helps COG organize Phil platform-related thoughts and updates.*
