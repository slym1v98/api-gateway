## 1. Cơ chế "Config-driven Mapping" (Cốt lõi của Phase 4)
Để tránh tình trạng "Mapping explosion" (mỗi đối tác viết một đống code `if/else`), bạn cần một động cơ mapping linh hoạt.
* **DSL cho Mapping:** Thay vì code PHP, hãy định nghĩa mapping bằng JSON hoặc YAML. 
    * Sử dụng các thư viện như `JSONPath` hoặc `dot-notation` để trích xuất dữ liệu.
    * Ví dụ: `data.phone_number` -> `msisdn`.
* **Virtual Transformer:** Cho phép viết các đoạn script nhỏ (Lua hoặc một sandbox PHP an toàn) để xử lý các logic phức tạp ngay trên Gateway mà không cần deploy lại code.

## 2. Chiến lược Idempotency (Chống trùng lặp giao dịch)
Trong hệ thống tài chính/B2B, đây là tính năng sống còn.
* **Hai lớp bảo vệ:**
    1.  **Gateway Level:** Lưu `Idempotency-Key` từ TCGP vào Redis trong 24h. Nếu trùng, trả về ngay response cũ mà không gọi xuống CORE.
    2.  **Downstream Level:** Nếu CORE cũng hỗ trợ Idempotency, Gateway phải có nhiệm vụ truyền các header tương ứng xuống để đảm bảo an toàn tuyệt đối.

## 3. Hệ thống Error Code "Translation" (Mapping lỗi)
PRD đã đề cập nhưng cần chi tiết hơn về **Standardized Error Schema**.
* **Error Registry:** Một bảng tra cứu tập trung. 
    * Lỗi từ CORE (ví dụ: `5001`) -> Map sang Standard Code của TCTN (ví dụ: `INSUFFICIENT_BALANCE`) -> Map sang HTTP Status tương ứng (ví dụ: `402 Payment Required`).
* **Dynamic Message:** Cho phép override tin nhắn lỗi tùy theo từng TCGP (đối tác A muốn hiển thị tiếng Việt, đối tác B muốn tiếng Anh).

## 4. Quản lý State & Circuit Breaker (Chống sập dây chuyền)
Nếu CORE bị chậm hoặc "treo", Gateway không được chết theo.
* **Circuit Breaker Pattern:** Nếu tỷ lệ lỗi từ CORE vượt ngưỡng (ví dụ 50% trong 1 phút), TCTN sẽ "ngắt mạch", trả về lỗi ngay lập tức cho TCGP trong một khoảng thời gian để CORE hồi phục.
* **Timeout Budgeting:** Thiết lập timeout chặt chẽ cho từng adapter. Nếu TCGP yêu cầu phản hồi trong 30s, nhưng CORE mất 29s mới trả lời, Gateway cần xử lý fallback cực nhanh.

## 5. Security Deep-Dive: HMAC & Replay Attack
PRD có nhắc đến HMAC, nhưng để "production-grade", cần bổ sung:
* **Nonce + Timestamp:** Để chống Replay Attack (kẻ xấu copy request cũ gửi lại). TCTN sẽ từ chối nếu `X-TIMESTAMP` quá lệch so với giờ hệ thống hoặc `X-NONCE` đã từng xuất hiện.
* **IP Whitelisting động:** Cho phép TCGP tự cấu hình danh sách IP được phép gọi API thông qua một Dashboard quản lý (Phase 4-5).

## 6. Observability: Correlation ID (Truy vết xuyên suốt)
Để giải quyết bài toán "Debug rất khó":
* **Request-ID:** TCTN sinh ra một mã duy nhất ngay khi nhận request.
* **Header Injection:** Mã này phải được đính kèm vào header khi gọi xuống CORE và ghi vào mọi dòng log (Gateway log, Worker log, Audit log).
* **Self-service Logs:** (Phase 5) Cho phép TCGP tự tra cứu trạng thái request của chính họ thông qua mã Request-ID này để giảm tải cho team support của bạn.

## 7. Versioning Strategy (Chiến lược phiên bản)
Không chỉ version API (`/v1`, `/v2`), mà còn phải version cả **Mapping Config**.
* Khi CORE cập nhật, bạn tạo một bản Mapping V2.
* TCTN có khả năng chạy song song: TCGP cũ vẫn dùng Mapping V1, TCGP mới dùng Mapping V2 trên cùng một Endpoint.
