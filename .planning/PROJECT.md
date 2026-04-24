# TCTN — API Gateway

## What This Is

TCTN là B2B integration platform chuyên dụng giữa đối tác bên ngoài (TCGP) và hệ thống nội bộ (CORE). Không phải proxy đơn giản — đóng vai trò contract owner, policy enforcer, và mediation layer. Mỗi request phải được audit đầy đủ vì đây là hệ thống tài chính.

## Core Value

Mọi transaction phải được xử lý đúng — không mất request, không duplicate, có idempotency đầy đủ ngay từ đầu.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Phase 1 — Basic Gateway**
- [ ] Partner (TCGP) authenticate bằng API Key + HMAC SHA-256 signature
- [ ] Gateway route request topup đến đúng CORE adapter
- [ ] Mỗi request có `request_id` duy nhất, được log đầy đủ
- [ ] Response transform từ CORE format → TCGP format
- [ ] Error mapping từ CORE error codes → TCGP error codes

**Phase 2 — Mediation Engine**
- [ ] Mediation tier 1: field mapping (rename, restructure) qua JSON DSL
- [ ] Mediation tier 2: expressions (calculation, unit conversion)
- [ ] Request/response schema validation
- [ ] Structured audit log với state machine tracking per transaction

**Phase 3 — Reliability**
- [ ] 2-layer idempotency (gateway Redis + downstream CORE adapter)
- [ ] Circuit breaker per (partner, service) pair
- [ ] Smart retry — chỉ transient errors, không retry business/auth errors
- [ ] Centralized error registry với per-partner override

**Phase 4 — Pipeline Engine**
- [ ] Pipeline runtime: JSON config định nghĩa từng bước middleware
- [ ] Control/Data plane separation — data plane chạy độc lập với cached config
- [ ] Plugin system cho custom middleware steps
- [ ] Config push từ control plane → data plane + cache invalidation

**Phase 5 — Control Plane**
- [ ] Admin dashboard quản lý partners, API products, subscriptions
- [ ] Partner Portal — self-service onboarding, credential management
- [ ] Visual Mapper cho mediation rules
- [ ] Rate limit + quota management per partner

**Phase 6 — Platform Maturity**
- [ ] Sandbox environment (header-based routing, mock engine)
- [ ] Reconciliator worker (TCTN audit log vs CORE transaction log)
- [ ] Analytics + usage dashboard
- [ ] Traffic mirroring (production → sandbox)

### Out of Scope

- Multi-partner support (Phase 1-3) — chỉ TCGP, không over-engineer isolation layer sớm
- OAuth / JWT auth — TCGP dùng HMAC, không cần
- GraphQL gateway — CORE là REST/mixed, không có nhu cầu
- Real-time WebSocket — batch/request-response model đủ

## Context

- TCGP là đối tác duy nhất hiện tại — gateway là dedicated, không phải multi-tenant public platform
- CORE API là mixed protocol (REST, SOAP, binary tùy service) — cần adapter pattern, không hardcode protocol
- Financial transactions: mất request = mất tiền → correctness cao hơn throughput
- Team có PRD đầy đủ, architecture đã quyết định, bắt đầu implementation từ Phase 1

## Constraints

- **Correctness**: Không ship phase nếu thiếu audit log và idempotency — financial grade requirement
- **Tech Stack**: PHP/Laravel cho gateway runtime (đã quyết định), Redis, SQL Server
- **Architecture**: Control/Data plane separation phải có trước Phase 5, enforced từ Phase 4
- **Protocol**: CORE adapter phải hỗ trợ mixed protocol — design adapter pattern từ Phase 1

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| PHP/Laravel cho gateway runtime | Team familiar, ecosystem tốt cho middleware | — Pending |
| Redis cho idempotency + rate limit | Low latency, TTL native, distributed lock support | — Pending |
| SQL Server cho config + audit | Existing infra, ACID đảm bảo audit integrity | — Pending |
| Config-over-code cho partner behavior | Onboard partner mới không cần deploy code | — Pending |
| Circuit breaker per (partner, service) | Isolate failure — 1 partner không ảnh hưởng partner khác | — Pending |
| Phase 1: 1 API (topup) chỉ | Prove pipeline end-to-end trước khi scale | — Pending |

---
*Last updated: 2026-04-24 after initialization*

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state
