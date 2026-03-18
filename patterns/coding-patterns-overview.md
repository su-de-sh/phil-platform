---
type: "code-patterns"
date: "2026-02-08"
created: "2026-02-08 22:00"
tags: ["#patterns", "#phil", "#reference"]
---

# Phil Platform Coding Patterns Overview

All patterns documented in `CLAUDE.md` under "Coding Patterns & Best Practices" section.

## Quick Reference

### Error Handling by Service
| Service | Pattern | Key Function |
|---------|---------|-------------|
| CAPI (Go) | `perror.Wrap(err)` + structured logging | `perror.LogWarnfWithFields()` |
| AAPI (Ruby) | `begin/rescue` + structured error hash | `error_logging()` |
| Phil-Me (React) | try/catch in sagas + callbacks | `console.error()` |
| Phil-AI (Python) | try/except + HTTPException | `logger.error()` |

### API Response Envelope (All Services)
```json
{ "status": "OK"|"ERROR", "error": "message", "data": {} }
```

### Utility Lookup Order
1. `pcommon/pkg/util/` — shared Go utilities
2. `plib/pcore/` — CAPI-specific core utilities
3. `src/services/` or `src/utils/` — Phil-Me utilities
4. Only create new if nothing exists

### Key Architectural Rule
```
Never put business logic in controllers/routes — always delegate to service layer
```

See [[CLAUDE.md]] for full details with code examples.
