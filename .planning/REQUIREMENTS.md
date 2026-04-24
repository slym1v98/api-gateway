# Requirements: TCTN API Gateway

**Defined:** 2026-04-24
**Core Value:** Mọi transaction phải được xử lý đúng — không mất request, không duplicate, có idempotency đầy đủ ngay từ đầu.

## v1 Requirements

### Authentication & Security (AUTH)

- [ ] **AUTH-01**: Partner gửi request với API Key trong header, gateway xác thực được đúng partner
- [ ] **AUTH-02**: Gateway verify HMAC SHA-256 signature trên mỗi request, reject nếu invalid
- [ ] **AUTH-03**: Gateway reject replay attack bằng nonce check (TTL-based, Redis)
- [ ] **AUTH-04**: Gateway rate limit request theo quota đã cấu hình cho từng partner

### Routing & Adapters (ROUTE)

- [ ] **ROUTE-01**: Gateway nhận request topup từ TCGP và route đến đúng CORE adapter
- [ ] **ROUTE-02**: CORE adapter gọi CORE API với đúng protocol (mixed protocol support)
- [ ] **ROUTE-03**: Gateway transform response từ CORE format → TCGP format
- [ ] **ROUTE-04**: Gateway enforce timeout trên mọi call đến CORE

### Observability & Audit (OBS)

- [ ] **OBS-01**: Mỗi request được gán `request_id` duy nhất ngay khi nhận
- [ ] **OBS-02**: Transaction state machine log đủ: RECEIVED → AUTHENTICATED → TRANSFORMED → CALLING_CORE → COMPLETED | FAILED | TIMEOUT
- [ ] **OBS-03**: Audit log immutable, filterable theo client_id và request_id
- [ ] **OBS-04**: Error response luôn include `request_id` để client trace được

### Error Handling (ERR)

- [ ] **ERR-01**: Error registry map CORE error codes → internal codes
- [ ] **ERR-02**: Gateway trả về TCGP-formatted error response với code phù hợp
- [ ] **ERR-03**: Per-partner error code override — TCGP nhận đúng error format họ expect

### Mediation Engine (MED)

- [ ] **MED-01**: Mediation tier 1 — field mapping qua JSON DSL (rename, restructure, add/remove fields)
- [ ] **MED-02**: Mediation tier 2 — expressions (phép tính, unit conversion)
- [ ] **MED-03**: Request schema validation trước khi transform
- [ ] **MED-04**: Response schema validation sau khi transform
- [ ] **MED-05**: Compiled pipeline config cache vào Redis, admin change → invalidate cache

### Reliability (REL)

- [ ] **REL-01**: Gateway check idempotency_key (Redis, 24h TTL) — duplicate request trả lại kết quả cũ
- [ ] **REL-02**: CORE adapter check downstream idempotency trước khi call CORE
- [ ] **REL-03**: Circuit breaker per (partner, service) pair — trip sau ngưỡng failure rate
- [ ] **REL-04**: Retry chỉ cho transient errors (timeout, 5xx) — không retry validation/auth/business errors
- [ ] **REL-05**: Fallback response khi CORE unavailable (circuit breaker open)

### Pipeline Engine (PIPE)

- [ ] **PIPE-01**: Pipeline runtime đọc JSON config và thực thi đúng sequence middleware steps
- [ ] **PIPE-02**: Thêm partner mới chỉ cần config row — không cần deploy code
- [ ] **PIPE-03**: Plugin interface cho custom middleware step
- [ ] **PIPE-04**: Control plane push config mới → data plane hot-reload không restart

### Control/Data Plane (CTRL)

- [ ] **CTRL-01**: Data plane chạy độc lập từ cached config khi control plane down
- [ ] **CTRL-02**: Admin có thể quản lý partners, API products, subscriptions qua dashboard
- [ ] **CTRL-03**: Partner Portal cho credential management, usage viewing
- [ ] **CTRL-04**: Visual Mapper cho mediation rules (no-code configuration)

### Platform (PLAT)

- [ ] **PLAT-01**: Sandbox environment với header-based routing (`X-Environment: sandbox`)
- [ ] **PLAT-02**: Mock engine cho admin định nghĩa failure scenarios trong sandbox
- [ ] **PLAT-03**: Reconciliator worker — so sánh TCTN audit log vs CORE transaction log
- [ ] **PLAT-04**: Analytics dashboard: usage per partner, error rate, latency percentiles

## v2 Requirements

### Multi-Partner

- **MULTI-01**: Hỗ trợ multiple partners với full isolation per partner
- **MULTI-02**: Tenant-aware config, separate Redis key namespace per partner
- **MULTI-03**: Per-partner resource quota (worker threads, RPS)

### Notifications & Alerting

- **NOTF-01**: Alert khi circuit breaker trip
- **NOTF-02**: Alert khi quota gần hết
- **NOTF-03**: Daily usage report email cho partner

### Advanced Sandbox

- **SAND-01**: Traffic mirroring — shadow 1% production traffic sang sandbox
- **SAND-02**: Record & replay production traffic trong sandbox

## Out of Scope

| Feature | Reason |
|---------|--------|
| OAuth / JWT auth | TCGP dùng HMAC, không có yêu cầu OAuth |
| GraphQL gateway | CORE là REST/mixed, không có nhu cầu |
| Real-time WebSocket | Request-response model đủ cho financial transactions |
| Multi-partner (Phase 1-3) | Chỉ TCGP, không over-engineer isolation sớm |
| gRPC external API | TCGP không có yêu cầu gRPC |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 1 | Pending |
| AUTH-02 | Phase 1 | Pending |
| AUTH-03 | Phase 1 | Pending |
| AUTH-04 | Phase 1 | Pending |
| ROUTE-01 | Phase 1 | Pending |
| ROUTE-02 | Phase 1 | Pending |
| ROUTE-03 | Phase 1 | Pending |
| ROUTE-04 | Phase 1 | Pending |
| OBS-01 | Phase 1 | Pending |
| OBS-02 | Phase 2 | Pending |
| OBS-03 | Phase 2 | Pending |
| OBS-04 | Phase 1 | Pending |
| ERR-01 | Phase 3 | Pending |
| ERR-02 | Phase 1 | Pending |
| ERR-03 | Phase 3 | Pending |
| MED-01 | Phase 2 | Pending |
| MED-02 | Phase 2 | Pending |
| MED-03 | Phase 2 | Pending |
| MED-04 | Phase 2 | Pending |
| MED-05 | Phase 2 | Pending |
| REL-01 | Phase 3 | Pending |
| REL-02 | Phase 3 | Pending |
| REL-03 | Phase 3 | Pending |
| REL-04 | Phase 3 | Pending |
| REL-05 | Phase 3 | Pending |
| PIPE-01 | Phase 4 | Pending |
| PIPE-02 | Phase 4 | Pending |
| PIPE-03 | Phase 4 | Pending |
| PIPE-04 | Phase 4 | Pending |
| CTRL-01 | Phase 4 | Pending |
| CTRL-02 | Phase 5 | Pending |
| CTRL-03 | Phase 5 | Pending |
| CTRL-04 | Phase 5 | Pending |
| PLAT-01 | Phase 6 | Pending |
| PLAT-02 | Phase 6 | Pending |
| PLAT-03 | Phase 6 | Pending |
| PLAT-04 | Phase 6 | Pending |

**Coverage:**
- v1 requirements: 37 total
- Mapped to phases: 37
- Unmapped: 0 ✓

---
*Requirements defined: 2026-04-24*
*Last updated: 2026-04-24 after initial definition*
