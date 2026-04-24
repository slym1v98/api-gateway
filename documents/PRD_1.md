Mục tiêu là thiết kế một **API Gateway + Mediation Layer đúng nghĩa B2B platform**, không phải proxy. 

---

# 1. Bài toán thật sự bạn đang giải

Bạn không chỉ “chuyển tiếp request”, bạn đang giải:

### CORE (B) muốn:

* Không quản lý nhiều đối tác (TCGP)
* Không maintain nhiều chuẩn API
* Không lo backward compatibility

### TCGP (A) muốn:

* API ổn định, dễ tích hợp
* Không bị thay đổi liên tục từ CORE

### 👉 TCTN (bạn) phải trở thành:

**“Contract Owner + Integration Platform”**

---

# 2. Định nghĩa lại hệ thống (rất quan trọng)

```txt
TCGP (Partner APIs)
        ↓
TCTN (Gateway + Mediation Platform)
        ↓
CORE (Internal / Provider APIs)
```

👉 TCTN KHÔNG phải:

* proxy
* reverse proxy

👉 TCTN LÀ:

* API Product Platform
* Contract abstraction layer
* Policy enforcement layer

---

# 3. 4 trụ cột kiến trúc (nếu thiếu 1 là fail)

## (1) Contract Layer (API Product)

Bạn phải định nghĩa API riêng cho TCGP:

```txt
/v1/topup
/v1/check-balance
/v1/transaction-status
```

👉 Không expose API của CORE

---

## (2) Policy Layer

* Auth
* Rate limit
* Quota
* IP whitelist

---

## (3) Mediation Layer (cốt lõi)

* Transform request/response
* Orchestration
* Enrichment

---

## (4) Observability Layer

* Logging
* Audit
* Tracing
* Metrics

---

# 4. Flow chuẩn (production-grade)

```txt
1. Request từ TCGP
2. Identify client (API key)
3. Auth + signature verify
4. Rate limit check (Redis)
5. Validate request schema
6. Transform → CORE format
7. Enrich data (nếu cần)
8. Call CORE
9. Retry / fallback (nếu lỗi)
10. Transform response
11. Log + audit
12. Response về TCGP
```

---

# 5. Thiết kế chi tiết từng layer

---

## 5.1 Access & Security Layer

### Auth model (khuyến nghị)

* API Key + Secret
* HMAC Signature

```txt
X-API-KEY
X-SIGNATURE
X-TIMESTAMP
```

👉 Vì:

* Stateless
* Bảo mật cao hơn plain API key

---

### Rate limit (Redis)

* Theo client
* Theo endpoint

```txt
rate:{client_id}:{endpoint}
```

---

### Quota (business-level)

* 10k request/day
* 100 transaction/min

---

## 5.2 Contract Layer (API Product)

👉 Đây là thứ bạn “bán” cho TCGP

### Nguyên tắc:

* Stable
* Versioned
* Documented

```txt
/v1/topup
/v2/topup
```

👉 CORE thay đổi → bạn absorb, TCGP không bị ảnh hưởng

---

## 5.3 Mediation Layer (trái tim hệ thống)

### 3 chức năng chính:

---

### (A) Transformation

Ví dụ:

TCGP:

```json
{
  "phone": "098...",
  "amount": 10000
}
```

CORE:

```json
{
  "msisdn": "098...",
  "amt": 10000,
  "svc": "TOPUP"
}
```

---

### (B) Orchestration

1 request → nhiều call:

```txt
GET /dashboard
 → user service
 → balance service
 → transaction service
```

---

### (C) Enrichment

* Add metadata
* Inject config
* Lookup DB/Redis

---

## 5.4 Integration Layer (CORE adapter)

👉 CORE thường:

* SOAP / REST lộn xộn
* Auth riêng
* Timeout không ổn định

Bạn cần:

* Adapter per service
* Retry / timeout
* Circuit breaker

---

## 5.5 Observability Layer

### Logging (2 chiều)

```txt
TCGP → TCTN
TCTN → CORE
```

---

### Audit log

* Transaction
* Money flow
* Critical actions

---

### Metrics

* latency
* error rate
* throughput

---

# 6. Data Model (tư duy, không phải chỉ DB)

---

## 6.1 Client (TCGP)

```txt
client
- id
- name
- api_key
- secret
- status
```

---

## 6.2 API Product

```txt
api_product
- name
- version
- endpoints
```

---

## 6.3 Subscription

```txt
subscription
- client_id
- api_product_id
- quota
```

---

## 6.4 Mapping Config

```txt
mapping
- request_map
- response_map
- version
```

---

# 7. Redis strategy (rất quan trọng)

Dùng cho:

### (1) Rate limit

### (2) Idempotency

### (3) Cache

### (4) Token

---

### Key design

```txt
rate:{client}
idempotency:{key}
cache:{endpoint}:{hash}
```

---

# 8. Idempotency (transaction-safe)

TCGP gửi:

```txt
Idempotency-Key: abc123
```

Bạn lưu:

```txt
idempotency:abc123 → response
```

👉 Retry không tạo giao dịch mới

---

# 9. Error Handling Strategy

👉 Quan trọng hơn success case

### Mapping lỗi:

CORE:

```json
{ "error_code": 5001 }
```

TCTN:

```json
{
  "code": "INSUFFICIENT_BALANCE",
  "message": "..."
}
```

---

# 10. Performance & Scaling

---

## Bottleneck lớn nhất:

👉 Gateway chính là choke point

---

### Giải pháp:

* Cache aggressively
* Async processing (queue)
* Horizontal scaling (Docker/K8s)

---

# 11. Docker Deployment

```txt
nginx
gateway (Laravel)
worker (queue)
redis
sqlserver
```

---

# 12. Những thứ sẽ “đập vào mặt bạn” sau 1–3 tháng

---

## ⚠️ 1. Mapping explosion

* mỗi TCGP 1 format

👉 Giải pháp:

* config-driven mapping

---

## ⚠️ 2. CORE không ổn định

* timeout
* response sai

👉 cần:

* retry
* fallback
* circuit breaker

---

## ⚠️ 3. Debug rất khó

👉 cần:

* request_id
* trace_id

---

## ⚠️ 4. Version hell

👉 luôn:

* version API
* version mapping

---

# 13. Maturity model (rất thực tế)

---

## Level 1 (Basic Gateway)

* Auth
* Routing

---

## Level 2 (Mediation)

* Transform
* Logging

---

## Level 3 (Platform)

* API product
* Subscription
* Quota

---

## Level 4 (Enterprise)

* UI quản lý
* Analytics
* Monetization

---

# 14. Reality check (thẳng thắn)

👉 Bạn đang build:

* 40% API Gateway
* 40% Integration Platform
* 20% API Management (Apigee-lite)

---

👉 Nếu làm đúng:

* bạn trở thành **critical layer (không thể bỏ)**

👉 Nếu làm sai:

* bạn thành:

  * bottleneck
  * blame center
  * performance issue

---

# 15. Roadmap khuyến nghị

---

## Phase 1 (2–4 tuần)

* Gateway cơ bản
* Auth + routing
* 1 API CORE

---

## Phase 2

* Mapping layer
* Logging + retry

---

## Phase 3

* Idempotency
* Rate limit
* Error mapping

---

## Phase 4

* Config-driven system
* Plugin architecture

---

## Phase 5

* UI quản lý
* Analytics