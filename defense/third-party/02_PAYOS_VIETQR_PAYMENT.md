# 02 — Dịch Vụ Thanh Toán PayOS API v2 (VietQR Thật, Webhook & Polling Localhost)

> **Tóm tắt nói trong 20 giây:** VCMOS tích hợp trực tiếp **PayOS API v2** bằng `fetch` chuẩn của Node.js (không phụ thuộc SDK nặng) để sinh mã **VietQR chuyển khoản ngân hàng thật** (hiệu lực 15 phút), bảo vệ toàn vẹn bằng chữ ký **HMAC-SHA256 + `crypto.timingSafeEqual`**, giới hạn timeout **15 giây** (`504`), hỗ trợ đồng thời **2 cơ chế chốt đơn `Paid` có tính lũy đẳng (idempotent)**: (1) Webhook tự động `POST /api/invoices/payos-webhook`, và (2) Chủ động đối soát `GET /api/invoices/:id/payos-status` để demo mượt ngay trên `localhost`. Khi chốt `Paid`, hệ thống chạy `runWithTransaction` đồng bộ đóng đơn khám (`Done` + `endedAt`), khóa bệnh án `Finalized` và giải phóng chuồng.

---

## 1. Bản đồ Code (Code Map)

| Tầng | File & Dòng code | Chức năng |
| :--- | :--- | :--- |
| **Utility PayOS** | `src/utils/payos.js` (`L1-173`) | Ký HMAC-SHA256 tạo link (`L55-58`), kiểm chữ ký Webhook bằng `timingSafeEqual` (`L63-76`), `callPayosApi` có `AbortController` 15s (`L78-114`), `createPayosPaymentLink` (`L119-154`), `getPayosPaymentInfo` (`L159-163`) |
| **Route** | `src/routes/invoice.routes.js` (`L10, L31-32`) | `POST /payos-webhook` (**Public**), `POST /:id/payos-url` (`Receptionist`), `GET /:id/payos-status` (`Receptionist`, `Admin`, `PetOwner`) |
| **Controller** | `src/controllers/invoice.controller.js` (`L144-187`) | Validate ObjectId (`400`) và điều phối 3 handler |
| **Service** | `src/services/invoice.service.js` (`L594-619`, `L734-862`) | `createPayosPaymentUrlForInvoice`, `handlePayosWebhook`, `syncPayosInvoiceStatus`, `markInvoicePaidAndFinalize` (Transaction + Rollback) |
| **Model & Index** | `src/models/Invoice.js` (`L45-48`) | Lưu `payosOrderCode` (**Partial Unique Index** `{ payosOrderCode: { $type: 'number' } }`) và `payosPaymentLinkId` |
| **Test** | `tests/invoice.test.js` | Test tạo link, xác thực chữ ký Webhook, sai chữ ký, thiếu tiền, idempotent gọi đúp, đồng bộ `payos-status` |

---

## 2. Cơ chế Mã hóa, Timeout & Luồng Chạy Chi Tiết

### 2.1. Tạo Link & Mã VietQR (`POST /api/invoices/:id/payos-url`)
1. **Kiểm tra trước khi gọi PayOS (`invoice.service.js:735-744`):**
   - Tìm `Invoice` (`404` nếu không thấy).
   - Phải ở trạng thái `paymentStatus === 'Unpaid'` (`409` nếu đã `Paid`/`Refunded`).
   - Phải có `totalAmount >= 1` (`400` nếu hóa đơn `0đ` → yêu cầu chốt tiền mặt).
2. **Chuẩn hóa dữ liệu đầu vào cho PayOS (`L746-753` & `payos.js:119-148`):**
   - `orderCode`: số nguyên dương duy nhất tạo từ `${Math.floor(Date.now() / 1000)}${crypto.randomInt(100, 999)}` (13 chữ số, an toàn trong `Number.MAX_SAFE_INTEGER`).
   - `description`: lọc ký tự đặc biệt và **cắt tối đa 25 ký tự** (`slice(0, 25)` theo ràng buộc bắt buộc của ngân hàng NAPAS/PayOS).
   - `expiredAt`: Unix timestamp = `now + 15 phút` (`PAYOS_EXPIRE_MINUTES = 15`).
   - **Tạo chữ ký tạo link (`buildPayosCreateSignature`, `payos.js:55-58`):**
     ```text
     raw = "amount=<amount>&cancelUrl=<cancelUrl>&description=<desc>&orderCode=<orderCode>&returnUrl=<returnUrl>"
     signature = HMAC-SHA256(raw, PAYOS_CHECKSUM_KEY).hex
     ```
3. **Gọi HTTP `POST https://api-merchant.payos.vn/v2/payment-requests` (`callPayosApi`, `payos.js:78-114`):**
   - Gắn header `x-client-id`, `x-api-key` và `AbortController` hẹn giờ **`15000ms`** (`REQUEST_TIMEOUT_MS`).
   - Nếu hết 15s (`err.name === 'AbortError'`) → ném **`504`** (`L105-109`).
   - Nếu HTTP `!response.ok` hoặc `json.code !== '00'` → ném **`502`** kèm thông báo `json.desc` từ PayOS (`L96-101`).
4. **Lưu `payosOrderCode` & `payosPaymentLinkId` vào DB (`invoice.service.js:755-763`):**
   - Chỉ ghi khi hóa đơn vẫn đang `Unpaid`, sau đó trả **`200`** gồm `checkoutUrl`, `qrCode` (chuỗi VietQR để FE render QR trực tiếp), `accountName`, `accountNumber`, `bin`, `expiresAt`.

### 2.2. Xử lý Webhook tự động (`POST /api/invoices/payos-webhook` — Public)
1. **Xác thực chữ ký Webhook (`verifyPayosWebhookSignature`, `payos.js:63-76`):**
   - Thiếu `webhookBody.data` hoặc `webhookBody.signature` → `false` → ném **`400`** (`invoice.service.js:788-790`).
   - Sắp xếp mọi key của `webhookBody.data` theo alphabet (`sortObjectByKey`, `L30-36`).
   - Nối chuỗi `key=value&...` (`convertObjectToQueryStr`, `L38-50`): chuẩn hóa `null`, `undefined`, `'null'`, `'undefined'` thành chuỗi rỗng `''`; nếu là mảng object thì sort key từng phần tử rồi `JSON.stringify`.
   - Tính `expectedSig = HMAC-SHA256(queryStr, PAYOS_CHECKSUM_KEY)` và so sánh bằng **`crypto.timingSafeEqual`** (`L74-75`) để chống Timing Attack.
2. **Xử lý Ping kiểm thử từ Dashboard PayOS (`invoice.service.js:793-802`):**
   - Khi admin dán URL webhook lên trang quản trị PayOS, PayOS sẽ bắn 1 request thử nghiệm (thường có `orderCode = 123` không tồn tại trong DB). Code chủ động trả **`200` `{ error: 0, message: 'Ok', data: null }`** để PayOS xác nhận URL sống.
3. **Đối chiếu số tiền (`L804-806`):**
   - Nếu `Number(data.amount) < Math.round(invoice.totalAmount)` → chặn **`400`** `'Số tiền thanh toán PayOS không khớp với tổng tiền hóa đơn'`.
4. **Chống xử lý trùng (Idempotency, `L808-810`):**
   - Nếu hóa đơn đã `Paid` → trả ngay **`200` `{ error: 0, message: 'Ok', data: null }`** không chạy lại giao dịch.
5. **Chốt `Paid` nguyên tử trong Transaction (`markInvoicePaidAndFinalize`, `L594-619`):**
   - `Invoice.findOneAndUpdate({ _id, paymentStatus: 'Unpaid' }, { paymentMethod: 'PayOS', paymentStatus: 'Paid', paidAt })`.
   - Trong cùng `runWithTransaction`: chuyển `AppointmentOrder` sang `Done` + gán **`endedAt = paidAt`**, chốt các `MedicalRecord` `Draft → Finalized`, đóng mọi `CageAssignment` mở & nhả chuồng sang `Available`. Có manual rollback đầy đủ nếu chạy MongoDB standalone (`L568-586, L608-613`).

### 2.3. Chủ động đồng bộ trạng thái (`GET /api/invoices/:id/payos-status`)
- **Quyền:** `Receptionist`, `Admin`, `PetOwner` (kiểm tra quyền sở hữu `assertCanAccessInvoice` chống IDOR cho `PetOwner` → **`403`** nếu xem hóa đơn người khác).
- **Luồng (`invoice.service.js:824-862`):**
  1. Nếu hóa đơn đã `Paid` → trả ngay **`200`** `{ payosStatus: 'PAID', data: invoice }` (không gọi thừa sang PayOS).
  2. Nếu hóa đơn chưa từng tạo link PayOS (`!invoice.payosOrderCode`) → trả **`400`** (`L840-842`).
  3. Gọi `getPayosPaymentInfo(invoice.payosOrderCode)` (`GET /v2/payment-requests/{orderCode}`).
  4. Nếu `payosInfo.status === 'PAID'` **và** `paidAmount >= Math.round(invoice.totalAmount)` → gọi cùng hàm `markInvoicePaidAndFinalize(..., 'PayOS')` chốt đơn và trả **`200`** `{ payosStatus: 'PAID', data: refreshed }`.
  5. Nếu chưa thanh toán (`PENDING`, `CANCELLED`, `EXPIRED`) → giữ nguyên `Unpaid` và trả **`200`** `{ payosStatus, data: invoice }`.

---

## 3. Bảng Tổng Hợp Toàn Bộ Case (Tốt → Fail)

| Endpoint | Case | HTTP | Response / Message thực tế | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `POST /:id/payos-url` | Tạo link & VietQR thành công | **`200`** | `{ message, data: { invoiceId, invoiceCode, orderCode, paymentLinkId, amount, checkoutUrl, paymentUrl, qrCode, accountName, accountNumber, bin, expiresAt } }` | `invoice.controller.js:152`, `invoice.service.js:765-781` |
| `POST /:id/payos-url` | ID hóa đơn sai ObjectId / Hóa đơn `0đ` | **`400`** | `'ID hóa đơn không hợp lệ'` / `'Tổng tiền hóa đơn bằng 0đ...'` | `invoice.controller.js:148`, `invoice.service.js:743` |
| `POST /:id/payos-url` | Chưa đăng nhập / Role khác `Receptionist` | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` | `invoice.routes.js:31` |
| `POST /:id/payos-url` | Không tìm thấy hóa đơn | **`404`** | `'Không tìm thấy hóa đơn'` | `invoice.service.js:737` |
| `POST /:id/payos-url` | Hóa đơn đã `Paid` hoặc `Refunded` | **`409`** | `'Hóa đơn đang ở trạng thái "...", không thể tạo mã thanh toán'` | `invoice.service.js:740` |
| `POST /:id/payos-url` | Thiếu biến `PAYOS_*` trong `.env` | **`500`** | `'Chưa cấu hình đầy đủ PAYOS_CLIENT_ID...'` | `payos.js:18-24` |
| `POST /:id/payos-url` | PayOS trả lỗi HTTP hoặc `json.code !== '00'` | **`502`** | `json.desc \|\| 'Lỗi kết nối cổng thanh toán PayOS...'` | `payos.js:96-101` |
| `POST /:id/payos-url` | Quá thời gian chờ `15s` (`AbortError`) | **`504`** | `'Kết nối tới PayOS quá thời gian chờ, vui lòng thử lại'` | `payos.js:105-109` |
| `POST /payos-webhook` | Chữ ký hợp lệ & `PAID` / Ping test / Đã `Paid` trước đó | **`200`** | `{ error: 0, message: 'Ok', data: null }` | `invoice.controller.js:165`, `invoice.service.js:795,801,809,817` |
| `POST /payos-webhook` | Sai chữ ký HMAC-SHA256 / Thiếu `data` hoặc `signature` / Số tiền `< totalAmount` | **`400`** | `'Chữ ký Webhook PayOS không hợp lệ'` / `'Số tiền thanh toán PayOS không khớp...'` | `invoice.service.js:789, 805` |
| `GET /:id/payos-status` | Đã `Paid` / Vừa đồng bộ thành `PAID` / Đang `PENDING` | **`200`** | `{ message, data: invoice, payosStatus: 'PAID' \| 'PENDING' \| ... }` | `invoice.service.js:833,850,857` |
| `GET /:id/payos-status` | Hóa đơn chưa tạo link PayOS (`payosOrderCode: null`) | **`400`** | `'Hóa đơn này chưa khởi tạo giao dịch thanh toán PayOS'` | `invoice.service.js:841` |
| `GET /:id/payos-status` | `PetOwner` kiểm tra hóa đơn thú cưng của người khác (IDOR) | **`403`** | `'Bạn không có quyền truy cập hóa đơn này'` | `invoice.service.js:830` |
| `GET /:id/payos-status` | Không thấy hóa đơn / PayOS lỗi / PayOS timeout 15s | **`404`** / **`502`** / **`504`** | Lỗi tương ứng | `invoice.service.js:827`, `payos.js:99,107` |

---

## 4. Câu hỏi hội đồng hay xoáy về PayOS (Defense Q&A)

1. **Nếu cả Webhook (`POST /payos-webhook`) và FE gọi `GET /:id/payos-status` đều chạy vào đúng cùng 1 mili-giây thì hóa đơn có bị chốt đúp hay trừ/cập nhật 2 lần không?**
   - **Trả lời:** Không bao giờ. Cả 2 luồng đều gọi chung `markInvoicePaidAndFinalize` (`invoice.service.js:594-619`) dùng lệnh nguyên tử `Invoice.findOneAndUpdate({ _id, paymentStatus: 'Unpaid' }, { $set: { paymentStatus: 'Paid', ... } })`. Chỉ luồng tới trước nhận được bản ghi để chạy `finalizeAfterPayment`; luồng tới sau nhận `null` và thoát an toàn.
2. **Tại sao PayOS yêu cầu `description` cắt tối đa 25 ký tự và bỏ ký tự đặc biệt?**
   - **Trả lời:** Vì chuỗi `description` được PayOS đưa trực tiếp vào nội dung chuyển khoản liên ngân hàng NAPAS 24/7 (tối đa 25 ký tự không dấu). Nếu gửi chuỗi dài hơn hoặc có ký tự lạ, PayOS sẽ từ chối trả lỗi (`code !== '00'`). Vì vậy `invoice.service.js:747` và `payos.js:123` chuẩn hóa thành mã hóa đơn sạch `INVXXXXXX`.
3. **Nếu lễ tân tạo mã QR lần 1 mà khách chưa quét (hết 15 phút), lễ tân bấm tạo lại mã QR lần 2 thì sao?**
   - **Trả lời:** `createPayosPaymentUrlForInvoice` sinh 1 `orderCode` số nguyên mới (không trùng cái cũ vì gắn timestamp giây + 3 số ngẫu nhiên), gọi PayOS tạo link mới 15 phút rồi ghi đè `payosOrderCode` và `payosPaymentLinkId` trên hóa đơn đang `Unpaid` (`invoice.service.js:755-763`).
4. **Tại sao Webhook trả `200` khi không tìm thấy `orderCode` trong DB thay vì trả `404`?**
   - **Trả lời:** Khi cấu hình URL Webhook trên PayOS Dashboard, PayOS gửi request xác minh mẫu (ping test, `orderCode = 123`) và bắt buộc endpoint trả HTTP `200` mới cho lưu URL. Do đó sau khi **đã kiểm tra chữ ký HMAC-SHA256 hợp lệ** (`L788`), nếu không thấy `orderCode` trong DB thì trả `200 { error: 0, message: 'Ok' }` (`L799-802`). Request giả mạo không có chữ ký đúng đã bị chặn **`400`** ngay từ dòng `L788`.
