# 00 — Tổng Quan Toàn Bộ Dịch Vụ Bên Thứ 3 & Hạ Tầng Ngoài (VCMOS_BE)

> **Mục tiêu bộ tài liệu `docs/defense/third-party/`:** Giúp trả lời **sâu từng dòng code, từng chữ ký mã hóa, từng mã HTTP (`200/201/400/401/403/404/409/415/500/502/503/504`) và mọi kịch bản sự cố mạng/timeout/bảo mật** khi hội đồng hỏi xoáy về các dịch vụ bên thứ 3 mà VCMOS tích hợp.

---

## 1. Mục lục bộ tài liệu `third-party/` (7 file)

| # | File tài liệu | Dịch vụ / Công nghệ | File code gốc chính (`VCMOS_BE/`) |
| :-: | :--- | :--- | :--- |
| `00` | `00_TONG_QUAN_THIRD_PARTY_SERVICES.md` *(file này)* | Bản đồ tổng thể, `.env` matrix, chiến lược chịu lỗi, bảng HTTP | `.env.example`, `server.js`, `package.json` |
| `01` | `01_EMAIL_NODEMAILER_SMTP.md` | **Email — Nodemailer + Gmail SMTP** (3 luồng nghiệp vụ) | `src/services/user.service.js`, `appointmentOrder.service.js`, `inpatientRecord.service.js` |
| `02` | `02_PAYOS_VIETQR_PAYMENT.md` | **PayOS API v2** (VietQR thật + Webhook + Polling `localhost`) | `src/utils/payos.js`, `src/services/invoice.service.js`, `src/controllers/invoice.controller.js` |
| `03` | `03_VNPAY_PAYMENT_GATEWAY.md` | **VNPay v2.1.0** (Sandbox QR + IPN Server-to-Server + Return URL) | `src/utils/vnpay.js`, `src/services/invoice.service.js`, `src/controllers/invoice.controller.js` |
| `04` | `04_CLOUDINARY_IMAGE_STORAGE.md` | **Cloudinary CDN** + Multer RAM Stream (5 luồng upload + dọn ảnh rác) | `src/config/cloudinary.js`, `src/middlewares/upload.middleware.js`, `src/routes/pet.routes.js`, 5 services |
| `05` | `05_AI_GEMINI_AND_GROQ_FAILOVER.md` | **Google Gemini & Groq AI** (Đa key, Đa cổng Failover, Multimodal Vision ≤ 30s) | `src/utils/gemini.js`, `src/services/aiAssessment.service.js`, `src/validators/aiAssessment.validator.js` |
| `06` | `06_PDFMAKE_AND_NODE_CRON_JOBS.md` | **PDFMake** (Biên lai PDF tiếng Việt) & **node-cron `JOB-01`** (Quá hạn 30 phút) | `src/services/invoice.service.js`, `src/jobs/index.js`, `src/jobs/flagOverdueAppointments.job.js` |

---

## 2. Bản đồ Chiến lược Chịu Lỗi (Resilience & Failure Strategy)

Hội đồng rất hay hỏi: *"Nếu bên thứ 3 chết / chậm / thiếu key thì hệ thống của nhóm có sập theo không?"*. VCMOS áp dụng **4 chiến lược khác nhau** tùy mức độ trọng yếu:

| Chiến lược | Dịch vụ áp dụng | Hành vi thực tế trong code | Lý do thiết kế |
| :--- | :--- | :--- | :--- |
| **1. Fail-Fast lúc khởi động** | **Cloudinary** (`src/config/cloudinary.js:6-8`), **MongoDB** (`src/config/db.js:9`) | Thiếu biến `CLOUDINARY_*` → ném `Error` dừng app ngay dòng 3 của `server.js`. | Phát hiện cấu hình sai ngay lúc deploy thay vì để server chạy rồi lỗi khi khách upload ảnh. |
| **2. Fail-Graceful (Fire-and-forget / Dev Fallback)** | **Nodemailer Gmail SMTP** (3 luồng) | Thiếu `EMAIL_USER/PASS` → in log console (`[DEV EMAIL ...]`), trả `false`, không crash. Với email thông báo đặt lịch & nhập/xuất viện, lỗi SMTP chỉ `console.error`, **không bao giờ làm hỏng đơn hẹn / hồ sơ nội trú**. | Gửi email thông báo là phụ trợ; nghiệp vụ chính tại phòng khám không được gián đoạn vì Gmail chặn/chậm. |
| **3. Hard Timeout + Chuẩn hóa mã Upstream (`502/504`)** | **PayOS** (`15s` `AbortController`), **Cloudinary upload** (`502`), **VNPay** (`500` nếu thiếu key) | Không bao giờ treo socket vô hạn; hết 15s trả **`504`**, cổng trả mã lỗi trả **`502`**, sai chữ ký Webhook bị chặn ngay bằng `crypto.timingSafeEqual`. | Bảo vệ event-loop Node.js khỏi bị treo và giúp FE hiện thông báo lỗi rõ ràng cho Lễ tân thử lại. |
| **4. Multi-Key Rotation + Multi-Provider Failover** | **Google Gemini ↔ Groq AI** (`src/utils/gemini.js:533-666`) | Xếp hàng tất cả key `GEMINI_API_KEY_1..N` + `GROQ_API_KEY_1..N` trong **ngân sách tổng cứng `30s`**, chia động `perAttemptTimeoutMs`; key/hãng này lỗi 429/503/timeout lập tức trượt sang key/hãng tiếp theo; hết mới trả **`503`/`504`** (`MSG34`). | Đảm bảo demo bảo vệ & vận hành thực tế cực kỳ ổn định trước giới hạn rate-limit của API miễn phí/trả phí. |

---

## 3. Ma trận Biến Môi Trường (`.env.example`)

| Nhóm dịch vụ | Biến bắt buộc | Biến tùy chọn / mặc định | Nếu thiếu biến bắt buộc sẽ xảy ra gì? |
| :--- | :--- | :--- | :--- |
| **Cloudinary** | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` | *(không)* | **Crash ngay lúc startup** (`server.js:3` → `cloudinary.js:6-8`). |
| **Nodemailer (Gmail)** | `EMAIL_USER`, `EMAIL_PASS` *(App Password 16 ký tự)* | *(không)* | **Không crash** — tự chuyển sang chế độ Dev: in console log; riêng luồng OTP trả thêm `devToken` trong response để test. |
| **PayOS v2** | `PAYOS_CLIENT_ID`, `PAYOS_API_KEY`, `PAYOS_CHECKSUM_KEY` | `PAYOS_RETURN_URL`, `PAYOS_CANCEL_URL` *(mặc định `${FRONTEND_URL}/clinic/invoices`)* | Gọi `POST /:id/payos-url`, `POST /payos-webhook`, `GET /:id/payos-status` ném **`500`** (`payos.js:18-24`). |
| **VNPay v2.1.0** | `VNP_TMN_CODE`, `VNP_HASH_SECRET` | `VNP_URL` *(sandbox)*, `VNP_RETURN_URL` *(localhost:9999)* | Gọi `POST /:id/vnpay-url`, `GET /vnpay-return` ném **`500`**; `GET /vnpay-ipn` catch và trả **`200` `{ RspCode: '99' }`** (`vnpay.js:60-64`). |
| **Gemini & Groq AI** | Ít nhất 1 key trong `GEMINI_API_KEY(_1..N)` hoặc `GROQ_API_KEY(_1..N)` | `GEMINI_MODEL`, `GROQ_MODEL`, `GROQ_VISION_MODEL`, `AI_PRIMARY_PROVIDER` (`gemini\|groq`) | Gọi `POST /api/ai-assessments` trả ngay **`503`** `MSG34` (`gemini.js:580-582`), không gọi mạng & không ghi DB. |
| **Cron `JOB-01`** | *(không bắt buộc)* | `OVERDUE_JOB_CRON` (`*/5 * * * *`), `OVERDUE_GRACE_MINUTES` (`30`) | Dùng giá trị mặc định: chạy mỗi 5 phút giờ VN (`Asia/Ho_Chi_Minh`), ân hạn 30 phút. |

---

## 4. Bảng Tổng Hợp Mã HTTP Toàn Hệ Thống Bên Thứ 3

| HTTP | Nguồn phát sinh | Tình huống điển hình |
| :-: | :--- | :--- |
| **`200`** | Email OTP, PayOS/VNPay tạo link & đồng bộ, VNPay IPN *(mọi case)*, PayOS Webhook *(kể cả ping test)*, PDF stream, Admin chạy tay `JOB-01` | Thành công hoặc giao thức webhook yêu cầu trả `200` (VNPay IPN, PayOS ping `orderCode=123`). |
| **`201`** | Tạo Pet kèm ảnh, Tạo Grooming Note kèm ảnh, Tạo bài Community / TimelineShare kèm ảnh, Tạo AI Assessment | Tạo mới bản ghi + hoàn tất gọi dịch vụ bên thứ 3 (AI / Cloudinary). |
| **`400`** | Multer quá `5MB` / quá số ảnh / sai tên field / sai MIME / sai Magic Bytes (`MSG35`); PayOS Webhook sai chữ ký hoặc thiếu tiền; VNPay Return sai chữ ký; OTP sai/hết 5 phút; hóa đơn `0đ` đòi tạo PayOS/VNPay | Lỗi dữ liệu đầu vào hoặc chữ ký/số tiền bất hợp lệ. |
| **`401` / `403`** | Thiếu/sai JWT (`protect`), sai `role` (`authorize`), IDOR xem PDF/AI/PayOS status của người khác, tài khoản `Locked` gọi quên mật khẩu | Chặn truy cập trái phép (lưu ý: `vnpay-ipn`, `vnpay-return`, `payos-webhook`, `forgot-password`, `reset-password` là **public**, bảo vệ bằng chữ ký HMAC hoặc OTP băm). |
| **`404`** | Hóa đơn / Pet / Subtask / User / Email không tồn tại | Tài nguyên nguồn không tìm thấy trước khi gọi bên thứ 3. |
| **`409`** | Hóa đơn đã `Paid` nhưng gọi tạo PayOS/VNPay; Grooming Note đã tồn tại (đã tự xóa ảnh vừa upload); Subtask đã `Completed` | Xung đột trạng thái nghiệp vụ. |
| **`415`** | Tạo/cập nhật bài cộng đồng (`POST/PUT /api/community-posts`) nhưng gửi JSON thay vì `multipart/form-data` | `upload.middleware.js:116-118`. |
| **`500`** | Thiếu biến `.env` của PayOS/VNPay; lỗi bất ngờ chưa gắn `statusCode` | Lỗi cấu hình/hệ thống nội bộ. |
| **`502`** | **Cloudinary** upload thất bại (Grooming, Subtask, Community, AI); **PayOS** trả HTTP lỗi hoặc `json.code !== '00'` | Bad Gateway — máy chủ bên thứ 3 trả lỗi. |
| **`503`** | **Gemini & Groq AI**: không có key nào hoặc tất cả key/provider đều lỗi/hết quota (`MSG34`) | Service Unavailable — dịch vụ AI tạm bận. |
| **`504`** | **PayOS** vượt `15s` (`AbortError`); **Gemini & Groq AI** vượt tổng ngân sách `30s` (`MSG34`) | Gateway Timeout — quá thời gian chờ bên thứ 3. |

---

## 5. Checklist Bảo Mật Chung Cho Tích Hợp Bên Thứ 3 (Nói ghi điểm với hội đồng)

1. **Chống lộ Secret:** Toàn bộ `API_KEY`, `CHECKSUM_KEY`, `HASH_SECRET`, `EMAIL_PASS`, `CLOUDINARY_API_SECRET` nằm tuyệt đối trong `.env` (đã `.gitignore`), `.env.example` chỉ chứa giá trị giả; không bao giờ trả secret hay `passwordHash`/`emailOtpHash` ra response.
2. **Chống Timing Attack trên Webhook thanh toán:** Cả VNPay (`vnpay.js:120`) và PayOS (`payos.js:75`) đều so sánh chữ ký HMAC bằng **`crypto.timingSafeEqual`**, không dùng `===`.
3. **Chống giả mạo URL / Magic Bytes:** Upload ảnh `Pet` và `AI Assessment` kiểm tra **chữ ký nhị phân (Magic Bytes)** chứ không chỉ tin header `Content-Type`; `Subtask` và `CommunityPost` chặn tự truyền URL ảnh ngoài tùy ý.
4. **Chống HTML Injection (XSS trong Email):** Luồng email thông báo đơn hẹn (`appointmentOrder.service.js:57-63`) và nội trú (`inpatientRecord.service.js:17-18`) đều đi qua hàm `escapeHtml()` trước khi nhúng tên khách/thú cưng/ghi chú vào HTML.
5. **Tách biệt môi trường Test (`NODE_ENV === 'test'`):** Email không gửi thật & không in rác console; Cron `JOB-01` không tự chạy trong Jest (`require.main === module`); Cloudinary/AI/PayOS được mock sạch sẽ trong bộ test `35/35` suites (`2,243` tests PASS).
