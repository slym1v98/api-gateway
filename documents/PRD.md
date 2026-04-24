# PRD — TCTN B2B Integration Platform

**Phiên bản:** 1.0 (Official)
**Trạng thái:** Draft for Approval
**Ngày:** 24/04/2026
**Đối tượng đọc:** Stakeholder, Leadership, Product Approver
**Tác giả:** Product Team

---

## Tóm tắt điều hành (Executive Summary)

TCTN không phải là một API proxy. TCTN là **B2B Integration Platform (API-first)** — đứng giữa các đối tác bên ngoài (TCGP) và hệ thống lõi nội bộ (CORE), đóng vai trò **Contract Owner + Mediation Layer + Policy Enforcement**.

Khi hoàn thiện, TCTN sẽ trở thành một **Apigee-lite platform** có khả năng:

- Cách ly hoàn toàn TCGP khỏi mọi thay đổi của CORE.
- Quản lý hàng trăm đối tác mà không cần viết code riêng cho từng đối tác.
- Đảm bảo an toàn giao dịch tài chính với idempotency 2 lớp, circuit breaker, và đối soát tự động.
- Tự phục vụ (self-service) cho đối tác qua Partner Portal.

**Đề xuất phê duyệt:** Triển khai theo lộ trình 6 phase trong 9–12 tháng, đầu tư vào Control Plane + Data Plane tách biệt ngay từ Phase 4 để tránh re-architecture sau này.

---

## 1. Bối cảnh & Vấn đề kinh doanh

### 1.1 Ba bên liên quan và nhu cầu thực tế

**CORE (hệ thống lõi nội bộ)** muốn:
- Không phải quản lý nhiều đối tác.
- Không phải maintain nhiều chuẩn API khác nhau.
- Không lo về backward compatibility khi cần nâng cấp.

**TCGP (đối tác bên ngoài)** muốn:
- API ổn định, dễ tích hợp, có tài liệu rõ ràng.
- Không bị buộc thay đổi liên tục theo CORE.
- Có sandbox để thử nghiệm, có dashboard để tra cứu lỗi.

**TCTN (chúng ta)** phải trở thành lớp trung gian giải quyết cả hai phía — và đây là lý do tồn tại của dự án này.

### 1.2 Hệ quả nếu không có TCTN (hoặc làm sai)

Nếu mỗi TCGP tích hợp trực tiếp với CORE:
- CORE bị "ô nhiễm" bởi nhiều format, nhiều logic riêng.
- Mỗi lần CORE update, hàng chục đối tác phải sửa code.
- Không có lớp policy chung (rate limit, audit, security).
- Không có khả năng monetize hay quản lý quota.

Nếu TCTN chỉ là proxy đơn thuần:
- Trở thành bottleneck.
- Trở thành "blame center" khi có sự cố.
- Không tạo ra giá trị, chỉ thêm một hop network.

### 1.3 Định vị sản phẩm

```
TCGP (Partner APIs)
        ↓
TCTN (Integration Platform)  ← chúng ta xây cái này
        ↓
CORE (Internal APIs)
```

TCTN = 40% API Gateway + 40% Integration Platform + 20% API Management.

---

## 2. Mục tiêu (Goals) & Phi-mục tiêu (Non-goals)

### 2.1 Mục tiêu

| # | Mục tiêu | Đo lường |
|---|----------|----------|
| G1 | Cách ly TCGP khỏi mọi thay đổi nội bộ của CORE | 0 breaking change cho TCGP khi CORE thay đổi |
| G2 | Onboard đối tác mới mà không cần viết code | < 1 ngày để cấu hình một TCGP mới (Phase 5) |
| G3 | Đảm bảo an toàn giao dịch tài chính | 0 giao dịch trùng lặp, 100% giao dịch có audit trail |
| G4 | Sẵn sàng scale ngang | Hỗ trợ ≥ 1.000 RPS với latency p99 < 300ms |
| G5 | Self-service cho đối tác | TCGP tự tra log, tự xem quota, tự lấy API key |

### 2.2 Phi-mục tiêu (sẽ KHÔNG làm trong scope này)

- Không xây dựng lại CORE.
- Không thay thế các hệ thống message queue/ESB hiện có ở tầng nội bộ.
- Không làm BI/Analytics nâng cao (chỉ ở mức operational metrics).
- Không monetize trong Phase 1–4 (chỉ chuẩn bị nền tảng từ Phase 6).

---

## 3. Tư duy kiến trúc cốt lõi

### 3.1 TCTN là gì — và không phải là gì

| TCTN KHÔNG phải | TCTN LÀ |
|-----------------|---------|
| Proxy | API Product Platform |
| Reverse proxy | Contract abstraction layer |
| Code per partner | Config-driven mediation |
| Một hệ thống đơn khối | Control Plane + Data Plane tách biệt |

### 3.2 Nguyên tắc thiết kế (Design Principles)

1. **Contract first, code last:** Định nghĩa API public của TCTN trước, sau đó mới mapping về CORE.
2. **Config over code:** Mọi behavior khác biệt giữa các TCGP phải được biểu diễn bằng config, không phải code.
3. **Isolate by default:** Lỗi của một TCGP không bao giờ ảnh hưởng TCGP khác.
4. **Observable everything:** Mọi request đều có request_id và có thể truy vết end-to-end.
5. **Fail safe, not fail silent:** Khi có lỗi, phải fail nhanh + rõ ràng, không để treo.

---

## 4. Kiến trúc tổng thể

### 4.1 Sơ đồ Control Plane / Data Plane

```
                ┌─────────────────────────────┐
                │      CONTROL PLANE          │
                │ ─────────────────────────── │
                │  • API Product Management   │
                │  • Mapping Config Manager   │
                │  • Partner Management       │
                │  • Dashboard & Analytics    │
                │  • Visual Mapper            │
                └──────────────┬──────────────┘
                               │  (config push)
                               ↓
                ┌─────────────────────────────┐
                │       DATA PLANE            │
                │ ─────────────────────────── │
                │  • Gateway Runtime          │
                │  • Pipeline Execution Engine│
                │  • Plugin System            │
                │  • Mediation Engine         │
                │  • CORE Adapters            │
                └──────────────┬──────────────┘
                               ↓
                            CORE
```

**Tại sao tách Control Plane và Data Plane?**
Đây là điểm khác biệt giữa "một gateway tốt" và "một platform thực sự". Control Plane có thể down để bảo trì mà Data Plane vẫn phục vụ traffic — vì Data Plane đã cache compiled config. Đây là pattern chuẩn của Apigee, Kong, Istio.

### 4.2 Bốn trụ cột bắt buộc (thiếu 1 là fail)

| Trụ cột | Vai trò | Thuộc plane |
|---------|---------|-------------|
| Contract Layer | Định nghĩa API public, versioning | Control |
| Policy Layer | Auth, rate limit, quota, IP whitelist | Cả hai |
| Mediation Layer | Transform, orchestration, enrichment | Data |
| Observability Layer | Logging, audit, tracing, metrics | Cả hai |

---

## 5. Flow xử lý request chuẩn (Production-grade)

```
1.  Request đến từ TCGP
2.  Identify client (theo API key)
3.  Auth + verify HMAC signature + check timestamp/nonce
4.  Rate limit + quota check (Redis)
5.  Idempotency check (Redis)
6.  Validate request schema
7.  Transform request → format CORE
8.  Enrich data (lookup Redis/DB nếu cần)
9.  Routing decision (chọn CORE service phù hợp)
10. Call CORE qua adapter (có timeout + circuit breaker)
11. Retry / fallback nếu lỗi mạng
12. Transform response → format TCGP
13. Map error code (nếu có lỗi)
14. Ghi log + audit (với request_id)
15. Trả response về TCGP
```

Mỗi bước trên là một **atomic middleware** trong Pipeline Engine — có thể bật/tắt/reorder qua config.

---

## 6. Chi tiết các Layer

### 6.1 Access & Security Layer

**Authentication Model:** API Key + HMAC Signature.

Headers bắt buộc:
- `X-API-KEY` — định danh client
- `X-SIGNATURE` — HMAC SHA-256 của body + secret
- `X-TIMESTAMP` — chống replay (lệch tối đa 5 phút)
- `X-NONCE` — chống replay (one-time use, lưu Redis 5 phút)

Lý do chọn HMAC thay vì OAuth/JWT: stateless, nhẹ, phù hợp B2B server-to-server, không cần token refresh.

**Rate Limit (Redis):**
- Theo client: `rate:{client_id}` — ví dụ 1000 req/min
- Theo endpoint: `rate:{client_id}:{endpoint}` — ví dụ topup max 100 req/min
- Sliding window, không phải fixed window.

**Quota (business-level):** Theo ngày/tháng, gắn với subscription.

**IP Whitelisting động:** TCGP tự cấu hình qua Partner Portal.

### 6.2 Contract Layer (API Product)

Đây là thứ TCTN "bán" cho TCGP. Nguyên tắc: stable, versioned, well-documented.

```
/v1/topup
/v1/check-balance
/v1/transaction-status
/v2/topup     ← chạy song song khi cần migration
```

**API Product Lifecycle (gap quan trọng):**
```
draft → published → deprecated → retired
```
Mỗi version phải đi qua đủ 4 trạng thái — không xóa thẳng.

### 6.3 Mediation Layer (trái tim hệ thống)

Mediation là điểm khác biệt lớn nhất giữa "gateway" và "platform". Có 3 tầng năng lực:

**Tầng 1 — Field Mapping (cơ bản):** Đổi tên trường, đổi cấu trúc.

```json
// TCGP gửi
{ "phone": "098...", "amount": 10000 }

// TCTN transform → CORE nhận
{ "msisdn": "098...", "amt": 10000, "svc": "TOPUP" }
```

**Tầng 2 — Expression & Transformation:** Tính toán, đổi đơn vị, format.

```json
{
  "amt": "input.amount * 100",
  "currency_amt": "input.amount * (input.currency == 'VND' ? 1 : 23000)"
}
```

**Tầng 3 — Conditional Logic & Routing:** Điều kiện, định tuyến đa đích.

```json
{
  "if": "input.user_type == 'VIP'",
  "then": { "route": "core_a", "priority": "HIGH" },
  "else": { "route": "core_b" }
}
```

**Reusable Mapping Templates:** Một template `common_topup_mapping` có thể được dùng lại bởi nhiều TCGP, override chỉ những phần khác biệt.

**Compiled Mapping (performance):** Khi admin lưu config qua Control Plane, hệ thống "biên dịch" JSON mapping thành cấu trúc tối ưu (PHP array cached vào opcache hoặc Redis), giúp runtime gần với code thuần.

### 6.4 Pipeline Execution Engine

Đây là **gap lớn nhất của thiết kế cũ** — phải có một engine thực thi runtime, không phải middleware Laravel tĩnh.

**Pipeline Definition (ví dụ):**
```json
{
  "pipeline_id": "topup_partner_a",
  "steps": [
    {"type": "auth",       "provider": "hmac"},
    {"type": "ratelimit",  "policy": "tier_gold"},
    {"type": "validate",   "schema": "topup_v1"},
    {"type": "transform",  "template": "tpl_partner_a_to_core"},
    {"type": "routing",    "target": "core_topup_v2"},
    {"type": "error_map",  "registry": "financial_errors"}
  ]
}
```

Mỗi `type` là một **atomic middleware** đã được implement sẵn trong code, được orchestrate hoàn toàn bằng config.

### 6.5 Integration Layer (CORE Adapter)

Thực tế CORE thường: SOAP/REST hỗn hợp, auth riêng, timeout không ổn định. Adapter chịu trách nhiệm bao bọc tất cả những điều đó.

Một adapter cần có:
- Timeout config (per service)
- Retry với exponential backoff
- Circuit breaker (xem mục 7)
- Connection pooling
- Health check

### 6.6 Observability Layer

**Correlation ID xuyên suốt:**
- Mỗi request được gán `request_id` (UUID) ngay khi nhận.
- `request_id` được gắn vào header khi gọi CORE và vào mọi dòng log.
- TCGP có thể tra cứu lại request bằng ID này qua Partner Portal.

**Distributed Tracing:** `trace_id` + `span_id` cho mỗi bước trong pipeline.

**Log structure (JSON):**
```json
{
  "request_id": "uuid",
  "client_id": "tcgp_a",
  "endpoint": "/v1/topup",
  "latency_total_ms": 120,
  "latency_core_ms": 90,
  "status": "success",
  "trace_id": "..."
}
```

**Replay capability:** Có thể replay một request đã ghi log để debug — tính năng cực mạnh khi xử lý sự cố production.

---

## 7. Resilience & Reliability (cấp độ tài chính)

### 7.1 Idempotency 2 lớp

**Lớp 1 — Gateway Level:** TCGP gửi `Idempotency-Key`. TCTN lưu Redis 24h. Trùng key → trả response cũ ngay, không gọi CORE.

**Lớp 2 — Downstream Level:** Nếu CORE hỗ trợ idempotency, TCTN truyền key tiếp xuống.

**Bonus — Request Fingerprint:** `hash(request_body)` để phát hiện duplicate ngay cả khi TCGP quên gửi key.

**Expiry Strategy:**
- Giao dịch tài chính: 24h
- Query đơn thuần: 1–5 phút

### 7.2 Circuit Breaker

3 trạng thái: `CLOSED → OPEN → HALF-OPEN`

Cấu hình per service:
```yaml
core_topup:
  failure_threshold: 50%
  window: 60s
  open_duration: 30s
```

**Circuit Breaker theo cặp (Partner-Service):** Không phải global. Nếu CORE lỗi với TCGP A (do format sai), không nên block TCGP B.

### 7.3 Smart Retry

Chỉ retry với:
- Network error
- HTTP 502/503/504
- Timeout

KHÔNG retry với:
- HTTP 4xx (validation, auth)
- Business error (ví dụ: insufficient balance)

### 7.4 Reconciliator (đối soát tự động)

Worker chạy ngầm so sánh `Audit Log của TCTN` vs `Transaction Log của CORE`.

Phát hiện trường hợp: TCTN gọi CORE thành công nhưng TCGP nhận timeout → tự động trigger webhook báo cho TCGP.

Đây là **tính năng sống còn** với hệ thống tài chính — không có nó, một sự cố mạng có thể gây lệch số dư.

### 7.5 Stateful Transaction Tracking

Mỗi giao dịch được track qua state machine:
```
RECEIVED → AUTHENTICATED → TRANSFORMED → CALLING_CORE → COMPLETED
                                                     → FAILED
                                                     → TIMEOUT
```

---

## 8. Error Handling Strategy

Quan trọng hơn success case — phần lớn complexity nằm ở đây.

### 8.1 Error Registry (tập trung)

Một bảng tra cứu duy nhất:

| CORE error | Internal code | HTTP Status | Default message |
|------------|---------------|-------------|-----------------|
| 5001 | INSUFFICIENT_BALANCE | 402 | "Số dư không đủ" |
| 5002 | INVALID_MSISDN | 400 | "Số thuê bao không hợp lệ" |
| 9999 | CORE_TIMEOUT | 504 | "Hệ thống lõi không phản hồi" |

### 8.2 Error Pipeline

```
CORE error
  → normalize (chuẩn hóa format)
  → map to internal code (qua Error Registry)
  → map to client-specific code (override per partner)
  → format response (theo schema của partner)
```

### 8.3 Per-client override

- TCGP A muốn message tiếng Việt → `messages.vi`
- TCGP B muốn tiếng Anh → `messages.en`
- TCGP C dùng error code riêng của họ → custom mapping table

---

## 9. Multi-tenancy & Partner Isolation

| Cấp cô lập | Giải pháp |
|------------|-----------|
| Tài nguyên | Resource quota: max workers/RPS per `client_id` |
| Cấu hình | Snapshot config per client, update A không ảnh hưởng B |
| Lỗi | Circuit breaker theo cặp (Partner ↔ Service) |
| Dữ liệu | Audit log có thể filter và export theo `client_id` |
| Rate limit | Rate limit độc lập per client |

---

## 10. Sandbox Strategy

Sandbox **không phải** một cụm server riêng cồng kềnh. Sandbox là một **mode** của platform.

**Cơ chế:** Header-based routing. TCGP gửi `X-Environment: sandbox` → Data Plane định tuyến request sang Mock Adapter thay vì CORE thật.

**Mock Engine:** Cho phép admin định nghĩa kịch bản giả lập qua UI:
- Số tiền `999` → trả lỗi "INSUFFICIENT_BALANCE"
- Số tiền `9999` → trả timeout
- Số tiền < 100 → trả thành công

**Mapping song song:** Sandbox mapping ≠ Production mapping. Có thể test mapping mới ở sandbox trước khi promote lên production.

**Traffic Mirroring (advanced):** Ở Phase 6, cho phép mirror 1% traffic production vào sandbox để verify mapping mới mà không ảnh hưởng người dùng.

---

## 11. Data Model (logical)

### 11.1 Client (TCGP)
```
client
  - id
  - name
  - api_key
  - secret
  - status (active | suspended | retired)
  - tier (gold | silver | bronze)
```

### 11.2 API Product
```
api_product
  - name
  - version
  - status (draft | published | deprecated | retired)
  - endpoints[]
  - schema
```

### 11.3 Subscription
```
subscription
  - client_id
  - api_product_id
  - quota_daily
  - rate_limit_policy
  - active_from / active_to
```

### 11.4 Mapping Config
```
mapping
  - id
  - client_id (nullable — null = template chung)
  - api_product_id
  - version
  - request_map (JSON DSL)
  - response_map (JSON DSL)
  - error_map_overrides
  - compiled_at
```

### 11.5 Pipeline Definition
```
pipeline
  - id
  - client_id
  - api_product_id
  - steps[] (JSON)
  - is_active
```

### 11.6 Transaction Log
```
transaction
  - request_id (UUID)
  - client_id
  - endpoint
  - status
  - latency_ms
  - core_latency_ms
  - request_body (encrypted)
  - response_body (encrypted)
  - created_at
```

---

## 12. Redis Strategy

| Mục đích | Key pattern | TTL |
|----------|-------------|-----|
| Rate limit | `rate:{client}:{endpoint}` | window |
| Idempotency | `idempotency:{client}:{key}` | 24h (financial) |
| Token cache | `token:{client}` | per token |
| Compiled config | `config:{pipeline_id}` | until invalidate |
| Nonce check | `nonce:{client}:{nonce}` | 5min |
| Cache response | `cache:{endpoint}:{hash}` | per endpoint |

---

## 13. Control Plane & Developer Experience

### 13.1 Admin Dashboard

- Quản lý API Product (CRUD, version, lifecycle)
- Quản lý Partner (onboarding, suspend, set quota)
- **Visual Mapper:** Giao diện kéo-thả map field (giống Zapier/Postman)
- Quản lý Pipeline (drag-drop atomic middlewares)
- Mock scenario manager cho Sandbox
- Real-time metrics: RPS, latency, error rate per partner
- Replay tool: nhập request_id → replay request

### 13.2 Partner Portal (self-service)

- Lấy/regenerate API key & secret
- Tài liệu API (Swagger/OpenAPI auto-generated từ mapping config)
- IP whitelisting tự cấu hình
- Tra cứu log theo request_id
- Xem quota và usage hiện tại
- Test endpoints qua Sandbox mode

---

## 14. Performance & Scaling

### 14.1 Bottleneck nhận diện trước

Gateway chính là choke point. Phải xử lý từ ngày đầu:
- Cache aggressively (compiled config, response cache cho idempotent GET)
- Async processing qua queue (audit log, webhook, đối soát)
- Horizontal scaling (Docker + Kubernetes)
- Read replica cho DB tra cứu config

### 14.2 SLA mục tiêu (Phase 4)

- Latency p50: < 50ms (overhead của TCTN, không tính CORE)
- Latency p99: < 300ms
- Throughput: ≥ 1.000 RPS per node
- Availability: 99.9%

### 14.3 Deployment Stack

```
nginx (load balancer)
  ↓
gateway (Laravel/PHP — Data Plane)
  ↓
worker (queue — async tasks)
  ↓
redis cluster
sqlserver (config + audit)
```

---

## 15. Roadmap triển khai (6 phase)

| Phase | Tên | Thời lượng | Deliverable chính |
|-------|-----|------------|-------------------|
| 1 | Basic Gateway | 2–4 tuần | Auth + routing + 1 API CORE |
| 2 | Mediation cơ bản | 4 tuần | Mapping engine (basic DSL), logging |
| 3 | Reliability | 4 tuần | Idempotency, retry, error mapping, circuit breaker |
| 4 | **Pipeline Engine** | 6–8 tuần | Pipeline runtime, plugin system, config-driven everything |
| 5 | Control Plane | 6–8 tuần | Admin Dashboard, Partner Portal, Visual Mapper |
| 6 | Platform hoá | 8 tuần | Sandbox advanced, Reconciliator, Analytics |

**Tổng:** 9–12 tháng cho full Apigee-lite.

**Bước ngoặt là Phase 4** — nếu skip Pipeline Engine và đi thẳng từ Phase 3 sang Control Plane, sẽ phải re-architecture sau này.

---

## 16. Maturity Model

| Level | Mô tả | Tương đương phase |
|-------|-------|-------------------|
| L1 | Basic Gateway (auth, routing) | Phase 1 |
| L2 | Mediation (transform, log) | Phase 2–3 |
| L3 | Platform (API product, subscription, quota) | Phase 4 |
| L4 | Enterprise (UI, analytics, monetization) | Phase 5–6 |

---

## 17. Rủi ro & Mitigation

| Rủi ro | Tác động | Mitigation |
|--------|----------|------------|
| Mapping explosion (mỗi TCGP một format) | Code không maintain nổi | Config-driven mapping + reusable templates ngay từ Phase 2 |
| CORE không ổn định (timeout, response sai) | TCTN chết theo CORE | Circuit breaker + retry + fallback (Phase 3) |
| Debug rất khó khi có sự cố | Tăng MTTR, mất uy tín | request_id + trace_id + replay tool (Phase 4) |
| Version hell khi upgrade | Breaking change cho TCGP | Version cả API và mapping config, chạy song song |
| Latency tăng khi thêm pipeline dynamic | TCGP phàn nàn | Compiled config + Redis cache (mục 6.3) |
| Lỗi cấu hình của 1 partner ảnh hưởng cả hệ thống | Sự cố lan rộng | Partner Isolation (mục 9) |
| Lệch số dư do giao dịch treo | Mất tiền thật | Reconciliator + Stateful tracking (mục 7.4–7.5) |

---

## 18. Tiêu chí thành công (Success Criteria)

PRD này được coi là thành công nếu sau khi triển khai:

1. **Cho CORE:** CORE có thể thay đổi internal API mà không cần thông báo cho bất kỳ TCGP nào.
2. **Cho TCGP:** Một TCGP mới có thể được onboard trong < 1 ngày, không cần dev của TCTN viết code.
3. **Cho operations:** Mọi sự cố production có thể được điều tra trong < 15 phút nhờ request_id và replay tool.
4. **Cho business:** Đủ nền tảng để monetize qua tier + quota khi muốn.
5. **Cho team:** Không còn câu hỏi "code mapping của TCGP A nằm ở đâu?" — tất cả nằm trong Control Plane.

---

## 19. Reality Check (thẳng thắn)

**Nếu dừng ở Phase 1–3:** Có một gateway tốt, đủ dùng nhưng không khác biệt.

**Nếu đi đến Phase 4:** Có một platform thực sự, không còn là "code per partner".

**Nếu hoàn thành Phase 5–6:** Có một sản phẩm có thể bán được — hoặc ít nhất là tài sản chiến lược không thể thay thế.

**Nếu làm sai:** TCTN trở thành bottleneck, blame center, và nguồn gốc của mọi performance issue.

---

## 20. Đề xuất phê duyệt

Đề nghị stakeholder phê duyệt:

1. **Scope:** Full Apigee-lite (Phase 1–6).
2. **Kiến trúc:** Tách Control Plane / Data Plane từ Phase 4.
3. **Đầu tư trọng tâm:** Pipeline Engine (Phase 4) là điểm không-thoả-hiệp.
4. **Lộ trình:** 9–12 tháng, review checkpoint sau mỗi phase.
5. **Tiêu chí dừng/tiếp:** Sau Phase 3 — nếu metrics đạt mục tiêu G1, G3 → tiếp tục Phase 4. Ngược lại, ổn định trước khi mở rộng.

---

*Tài liệu này tổng hợp từ chuỗi PRD nội bộ (PRD_1 → PRD_4) và là bản chính thức trình duyệt scope.*
