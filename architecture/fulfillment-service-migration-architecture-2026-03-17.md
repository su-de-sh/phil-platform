---
type: architecture
created: 2026-03-17
source: codebase-exploration
repo: phil-inc/fulfillment
ticket: FFE-2089
status: in-progress
---

# Fulfillment Service Migration Architecture

## TL;DR

The `fulfillment` repo extracts fulfillment orchestration from CAPI into AWS Step Functions + Lambda + DynamoDB. CAPI stays as the data store (no data migration in Phase 1). Currently greenfield — many Lambda stubs exist but aren't implemented yet. Cash Pharmacy is the first partner to migrate.

## Repo Structure

```
fulfillment/
├── orchestration/
│   ├── lambdas/interfaces.go      # Lambda contracts (THE key file)
│   ├── workflows/
│   │   └── fulfillment-workflow/
│   │       └── definition.asl.json # Step Functions state machine (925 lines)
│   └── README.md                   # Workflow architecture docs
├── functions/                      # Go Lambda implementations
│   ├── fulfillment_handler/        # API entry point (reference impl)
│   ├── fulfillment_validation/     # Stub — TODO
│   ├── fulfillment_automation/     # Stub — TODO
│   ├── fulfillment_webhook/        # Webhook notifications
│   ├── fulfillment_api_key_authorizer/ # API Gateway auth
│   ├── card_enqueuer/              # MongoDB → SQS bridge
│   └── card_processor/             # SQS batch → Step Functions
├── infrastructure/
│   ├── modules/
│   │   ├── fulfillment_automation/ # Main Terraform module (13 files)
│   │   └── fulfillment-workflow/   # Step Function state machine TF
│   ├── sandbox/                    # Sandbox env
│   ├── stage/                      # Stage env (disabled)
│   └── prod/                       # Prod env (disabled)
├── fulfillment-service-migration/
│   ├── design.md                   # 47KB design doc (comprehensive)
│   ├── requirements.md             # 5 formal requirements
│   └── tasks-phase1.md             # 10-task implementation plan
├── tests/
│   └── workflow_validation_test.go # ASL structure validation
└── build_fulfillment_lambdas.sh    # Compiles all Lambdas (ARM64)
```

## Architecture

### Stack
- **Orchestration:** AWS Step Functions (ASL state machine)
- **Compute:** Go Lambda functions (ARM64)
- **State:** DynamoDB single-table design + audit log table
- **Events:** EventBridge for async events, SQS for batch processing
- **Infra:** Terraform (script-store pattern)
- **Data store:** CAPI MongoDB (no migration — CAPI owns the data)

### Workflow States (Step Functions)

```
Initialize → Load Ticket → Validate Rx → Transfer (async) → Coverage (async) → Evaluate Reroute → Fill & Ship (async) → Complete
```

8 workflow states: INITIALIZED, TRANSFER_STARTED, COVERAGE_STARTED, PENDING_PA, FILL_STARTED, COMPLETED, REROUTED, FAILED

### Async Pattern (Critical)

Uses `waitForTaskToken` for long-running partner operations:

1. Step Function invokes Lambda with task token
2. Lambda stores token in CAPI (`POST /api/fulfillment/v1/task-token`)
3. Partner sends callback to CAPI webhook
4. CAPI looks up token, calls `SendTaskSuccess/Failure`

Timeouts: Transfer=24h, Coverage=48h. Heartbeat every 1 hour.

**Gotcha:** If task token is lost/not persisted, workflow hangs forever.

### CAPI Integration Points (5 endpoints — not yet built)

1. `POST /api/fulfillment/v1/state-log` — log state transitions
2. `GET /api/fulfillment/v1/ticket/{id}` — load fulfillment ticket
3. `POST /api/fulfillment/v1/task-token` — store task tokens
4. `GET /api/fulfillment/v1/task-token/{fulfillmentId}` — retrieve tokens
5. `POST /api/fulfillment/v1/callback` — handle partner callbacks

### Idempotency

Key format: `ff-{rxId}-{orderId}`. Lambdas should check for in-flight operations and return cached results.

## Key Patterns

### Lambda Pattern (Go)
- AWS clients initialized in `init()` (NOT per invocation)
- Error wrapping with `fmt.Errorf("msg: %w", err)`
- SQS batch: return `BatchItemFailures` for partial success
- HTTP clients must have explicit timeouts
- Env vars: `FULFILLMENT_TABLE`, `STEP_FUNCTION_ARN`, `AUDIT_LOG_TABLE`

### Step Function Retry Config
- Lambda errors: 3 retries, exponential backoff (2x multiplier)
- Business retries: 3 attempts, 5-minute wait between
- Each state has both `Retry` (transient) and `Catch` (application) blocks

### DynamoDB Design
- Single-table: `fulfillment` (status + data)
- Audit table: `fulfillment_audit_log` (immutable compliance trail)
- GSI1: Patient queries, GSI2: PP queries, GSI3: Status queries
- TTL: 2-year auto-archival

## Current State (March 2026)

- **Working:** Step Function definition, workflow validation tests, card_processor, card_enqueuer, fulfillment_handler, build script
- **Stubs:** fulfillment_validation, fulfillment_automation, API key authorizer
- **Not started:** CAPI endpoints, Lambda business logic (transfer, coverage, fill-and-ship handlers)
- **Environments:** Sandbox active. Stage and prod disabled.
- **Design doc:** Has corrupted content (LLM function call XML leaked in) — partially cleaned up

## Design Doc Notes

The design doc (`fulfillment-service-migration/design.md`) is comprehensive but aspirational:
- Describes TypeScript interfaces but actual code is Go
- Lists Python 3.12 Lambda functions but actual Lambdas are Go
- Includes billing/coupon services not yet scoped for Phase 1
- DynamoDB data model is well-designed but not yet implemented
- Phase 1 scope: Cash Pharmacy only, Step Functions orchestration extraction

## Related ADRs (in CAPI repo)

Most relevant to this migration:
- `capi/adrs/fulfillment/truepill-api-integration.md` — Direct Transfer flow
- `capi/adrs/fulfillment/carepoint-api-integration.md` — Transfer + claim automation
- `capi/adrs/fulfillment/thrifty-white-api-integration.md` — BestRx + webhook pattern
- `capi/adrs/fulfillment/automate-run-insurance.md` — Auto-run insurance flag
- `capi/adrs/fulfillment/shippo-api-migration.md` — Shipping label generation

## Dev Workflow

```bash
# Build all Lambdas
./build_fulfillment_lambdas.sh

# Run tests
go test ./tests/...

# Deploy to sandbox
cd infrastructure/sandbox && terraform plan && terraform apply
```

No local dev server — this is entirely serverless. No package.json, no SAM template, no docker-compose.
