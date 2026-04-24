# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**TCTN** — B2B integration platform between external partners (TCGP) and internal core system (CORE). Not a simple proxy — acts as contract owner, policy enforcer, and mediation layer. Financial-grade reliability requirements.

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Gateway Runtime | PHP/Laravel |
| Cache | Redis (rate limit, idempotency, compiled config, nonce, token) |
| Database | SQL Server |
| Load Balancer | nginx |
| Deployment | Docker + Kubernetes |
| Auth | API Key + HMAC SHA-256 signature |
| Config DSL | JSON (pipeline definitions, mapping rules) |

## Commands

No implementation code exists yet. Once development begins:

```bash
# Install
composer install

# Test all
php artisan test

# Test single file
php artisan test tests/Unit/SomeTest.php

# Test single method
php artisan test --filter methodName

# Lint
./vendor/bin/pint

# Queue worker (for async tasks)
php artisan queue:work

# Docker — local dev
docker compose up -d          # start all services (app, redis, sqlserver, nginx)
docker compose down           # stop
docker compose logs -f app    # tail app logs
docker compose exec app bash  # shell into app container

# Docker — build
docker build -t tctn-gateway .
docker compose build --no-cache
```

## Architecture

### Control Plane / Data Plane Separation

```
Control Plane  →  (config push)  →  Data Plane  →  CORE
(Admin UI, Partner Mgmt, Mapping Config)    (Gateway Runtime, Pipeline Engine)
```

Control plane can go down; data plane runs on cached config. Must be enforced from Phase 4 onward.

### Request Pipeline (15 atomic steps)

Every inbound request passes through a configurable middleware chain:

1. Client identification (API key lookup)
2. Auth + HMAC signature verification
3. Rate limit + quota check (Redis)
4. Idempotency check (Redis, 24h TTL)
5. Request schema validation
6. Transform request → CORE format
7. Data enrichment
8. Routing decision
9. Call CORE via adapter (timeout + circuit breaker)
10. Retry/fallback on transient errors
11. Transform response → TCGP format
12. Error code mapping
13. Audit logging (with `request_id`)
14. Return response

Each step is an atomic middleware. Pipeline steps are defined in JSON config — **no code per partner**.

### Mediation Engine (3 tiers)

- **Tier 1:** Field mapping (rename, restructure)
- **Tier 2:** Expressions (calculation, unit conversion)
- **Tier 3:** Conditional routing (branching, multi-target)

Compiled pipeline configs are cached to Redis. Admin changes invalidate cache.

### Transaction State Machine

`RECEIVED → AUTHENTICATED → TRANSFORMED → CALLING_CORE → COMPLETED | FAILED | TIMEOUT`

All state transitions must be logged with `request_id` for reconciliation.

## Key Patterns

**Config over code** — All partner-specific behavior (auth type, rate limit policy, schema, mapping, routing) is defined in JSON config, not code. Adding a new partner = new config row, not new code.

**Circuit breaker is per (partner, service) pair** — not global. One partner's CORE failures must not affect others.

**2-layer idempotency** — Gateway level (Redis, `idempotency_key` header) + downstream level (CORE adapter checks). Required for financial transactions.

**Error registry** — CORE errors map to internal codes via a central registry. Per-partner overrides allowed (different clients can receive different error codes/messages for the same underlying error).

**Retry policy** — Only for transient errors (timeouts, 5xx). Never retry validation errors, auth failures, or business logic errors.

## Database Schema (logical)

| Table | Purpose |
|-------|---------|
| `clients` | Partner metadata (api_key, secret, tier, status) |
| `api_products` | API product definitions (version, endpoints, schema) |
| `subscriptions` | Partner ↔ product bindings (quota, rate_limit_policy) |
| `mappings` | Transformation config (JSON DSL, compiled flag) |
| `pipelines` | Pipeline step definitions per product/partner |
| `transactions` | Immutable audit log (request_id, client_id, status, latency) |

## Phase Roadmap

| Phase | Focus | Critical? |
|-------|-------|-----------|
| 1 | Auth + routing + 1 CORE adapter | — |
| 2 | Mediation engine (basic DSL) + logging | — |
| 3 | Idempotency, retry, circuit breaker, error mapping | — |
| **4** | **Pipeline engine, plugin system, control/data plane split** | **Inflection point** |
| 5 | Admin dashboard, Partner Portal, Visual Mapper | — |
| 6 | Sandbox advanced, Reconciliator, Analytics | — |

Phase 4 is the architectural inflection point. Skipping or deferring it requires re-architecture later.

## Sandbox

Header-based routing: `X-Environment: sandbox`. Separate mappings for sandbox vs production. Mock engine allows admins to define failure scenarios.
