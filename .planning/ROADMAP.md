# Roadmap: TCTN API Gateway

## Overview

TCTN là B2B integration platform giữa TCGP và CORE. Roadmap này xây dựng gateway theo từng lớp chức năng, từ pipeline cơ bản (Phase 1) đến nền tảng hoàn chỉnh với control plane và sandbox (Phase 6). Mỗi phase deliver một capability hoàn chỉnh, có thể verify độc lập. Financial-grade constraint được enforce từ Phase 1: không phase nào ship nếu thiếu audit log và idempotency.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [ ] **Phase 1: Basic Gateway** - End-to-end pipeline cho 1 API (topup): auth, routing, response transform, error mapping, request_id audit
- [ ] **Phase 2: Mediation Engine** - Config-driven field mapping và expression engine; structured state-machine audit log; schema validation
- [ ] **Phase 3: Reliability** - 2-layer idempotency, circuit breaker, smart retry, centralized error registry
- [ ] **Phase 4: Pipeline Engine** - JSON-config runtime, config-driven partner onboarding, plugin interface, hot-reload data plane
- [ ] **Phase 5: Control Plane** - Admin dashboard, partner portal, visual mapper cho mediation rules
- [ ] **Phase 6: Platform Maturity** - Sandbox environment, reconciliator worker, analytics dashboard

## Phase Details

### Phase 1: Basic Gateway
**Goal**: TCGP có thể gửi request topup, gateway xác thực, route đến CORE, transform response và trả về — toàn bộ pipeline end-to-end hoạt động với audit đầy đủ
**Depends on**: Nothing (first phase)
**Requirements**: AUTH-01, AUTH-02, AUTH-03, AUTH-04, ROUTE-01, ROUTE-02, ROUTE-03, ROUTE-04, OBS-01, OBS-04, ERR-02
**Success Criteria** (what must be TRUE):
  1. TCGP gửi request với API Key + HMAC signature hợp lệ → gateway xác thực thành công và xử lý request
  2. TCGP gửi request với signature sai hoặc nonce đã dùng → gateway reject với HTTP 401, không forward request đến CORE
  3. Gateway forward topup request đến đúng CORE adapter, nhận response, transform sang TCGP format và trả về HTTP 200 với đúng payload
  4. Mỗi request (cả success và error) được gán `request_id` duy nhất; error response luôn chứa `request_id` để client trace
  5. Gateway enforce timeout trên call đến CORE; request vượt quota bị reject với HTTP 429
**Plans**: TBD

### Phase 2: Mediation Engine
**Goal**: Mediation rules được định nghĩa bằng JSON config, thực thi field mapping và expressions, validate schema cả hai chiều, và mọi transaction có structured state-machine audit trail
**Depends on**: Phase 1
**Requirements**: MED-01, MED-02, MED-03, MED-04, MED-05, OBS-02, OBS-03
**Success Criteria** (what must be TRUE):
  1. Admin định nghĩa field mapping rule bằng JSON DSL (rename, restructure, add/remove field) → gateway áp dụng đúng khi xử lý request
  2. Admin định nghĩa expression rule (phép tính, unit conversion) → gateway tính toán đúng trong mediation pipeline
  3. Request không pass schema validation bị reject trước khi transform; response không pass schema validation bị reject trước khi trả về TCGP
  4. Mỗi transaction có audit log đầy đủ state transitions: RECEIVED → AUTHENTICATED → TRANSFORMED → CALLING_CORE → COMPLETED | FAILED | TIMEOUT
  5. Audit log filterable theo `client_id` và `request_id`; admin change mediation config → pipeline cache trên Redis bị invalidate
**Plans**: TBD

### Phase 3: Reliability
**Goal**: Gateway không tạo duplicate transaction, isolate failure per service, chỉ retry đúng loại lỗi, và partner nhận đúng error format họ expect
**Depends on**: Phase 2
**Requirements**: REL-01, REL-02, REL-03, REL-04, REL-05, ERR-01, ERR-03
**Success Criteria** (what must be TRUE):
  1. TCGP gửi request trùng `idempotency_key` (trong 24h) → gateway trả lại kết quả cũ, không forward request mới đến CORE
  2. CORE adapter kiểm tra downstream idempotency trước khi gọi CORE — không tạo duplicate transaction tại CORE
  3. CORE liên tục fail → circuit breaker trip sau ngưỡng failure rate; gateway trả fallback response, không tiếp tục gọi CORE
  4. Timeout và 5xx từ CORE được retry tự động; validation error, auth error, business error không được retry
  5. CORE error code được map qua internal registry → TCGP nhận đúng error format theo per-partner override đã cấu hình
**Plans**: TBD

### Phase 4: Pipeline Engine
**Goal**: Gateway runtime đọc JSON config để thực thi middleware pipeline; thêm partner mới chỉ cần config, không deploy code; data plane hoạt động độc lập khi control plane down
**Depends on**: Phase 3
**Requirements**: PIPE-01, PIPE-02, PIPE-03, PIPE-04, CTRL-01
**Success Criteria** (what must be TRUE):
  1. Gateway đọc JSON pipeline config và thực thi đúng sequence middleware steps cho mỗi request — có thể verify bằng audit log
  2. Thêm partner mới bằng cách insert config row (không deploy code) → gateway nhận và xử lý request của partner đó đúng pipeline
  3. Custom middleware plugin được register qua plugin interface và thực thi trong pipeline như built-in step
  4. Control plane push config mới → data plane hot-reload, xử lý request theo config mới mà không cần restart process
  5. Control plane down → data plane tiếp tục chạy từ cached config, xử lý request bình thường
**Plans**: TBD

### Phase 5: Control Plane
**Goal**: Admin có thể quản lý toàn bộ partner/product/subscription qua dashboard; partner tự onboard và xem usage; mediation rule được cấu hình bằng visual tool
**Depends on**: Phase 4
**Requirements**: CTRL-02, CTRL-03, CTRL-04
**Success Criteria** (what must be TRUE):
  1. Admin đăng nhập dashboard, quản lý partners (create/update/suspend), API products, và subscriptions — thay đổi được áp dụng ngay vào data plane
  2. Partner đăng nhập Partner Portal, xem và rotate API credential, xem usage của chính mình
  3. Admin tạo và chỉnh sửa mediation mapping rule bằng visual mapper (no-code) — rule được lưu và áp dụng vào pipeline
**Plans**: TBD
**UI hint**: yes

### Phase 6: Platform Maturity
**Goal**: Team có thể test integration an toàn trong sandbox; reconciliator phát hiện discrepancy giữa TCTN và CORE; analytics dashboard cho visibility vào usage và health
**Depends on**: Phase 5
**Requirements**: PLAT-01, PLAT-02, PLAT-03, PLAT-04
**Success Criteria** (what must be TRUE):
  1. TCGP gửi request với header `X-Environment: sandbox` → gateway route đến sandbox environment, không chạm CORE production
  2. Admin định nghĩa failure scenario trong mock engine → sandbox trả đúng mock response cho scenario đó
  3. Reconciliator worker chạy, so sánh TCTN audit log vs CORE transaction log, và report discrepancy tìm thấy
  4. Analytics dashboard hiển thị usage per partner, error rate, và latency percentiles (p50/p95/p99) có thể filter theo thời gian
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5 → 6

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Basic Gateway | 0/TBD | Not started | - |
| 2. Mediation Engine | 0/TBD | Not started | - |
| 3. Reliability | 0/TBD | Not started | - |
| 4. Pipeline Engine | 0/TBD | Not started | - |
| 5. Control Plane | 0/TBD | Not started | - |
| 6. Platform Maturity | 0/TBD | Not started | - |
