# 03 — Dịch Vụ Thanh Toán VNPay v2.1.0 (QR Sandbox, IPN & Return URL — `BR-17`)

> **Tóm tắt nói trong 20 giây:** VCMOS tích hợp cổng **VNPay v2.1.0** với đầy đủ chuẩn ký **HMAC-SHA512** (đổi `%20 → +`, sắp xếp alphabet, nhân số tiền `× 100`, giờ Việt Nam UTC+7 cố định, hiệu lực 15 phút) và xác thực bằng **`crypto.timingSafeEqual`**. Tuân thủ nghiêm ngặt quy tắc **`BR-17`**: tách biệt hoàn toàn **`vnpay-ipn`** (Server-to-Server, nguồn duy nhất được phép chuyển hóa đơn sang `Paid`, luôn trả HTTP `200` kèm `RspCode`) và **`vnpay-return`** (chỉ hiển thị kết quả trên trình duyệt, không bao giờ tự đổi DB).

---

## 1. Bản đồ Code (Code Map)

| Tầng | File & Dòng code | Chức năng |
| :--- | :--- | :--- |
| **Utility VNPay** | `src/utils/vnpay.js` (`L1-132`) | `formatVnpayDateVN` (`L9-20`), `normalizeClientIp` (`L23-29`), `sortAndEncodeVnpayParams` (`L32-44`), `signVnpayData` HMAC-SHA512 (`L46-52`), `buildVnpayPaymentUrl` (`L72-102`), `verifyVnpaySignature` (`L107-121`) |
| **Route** | `src/routes/invoice.routes.js` (`L8-9, L30`) | `GET /vnpay-ipn` (**Public**), `GET /vnpay-return` (**Public**), `POST /:id/vnpay-url` (`Receptionist`) |
| **Controller** | `src/controllers/invoice.controller.js` (`L98-138`) | Lấy `clientIp` từ `x-forwarded-for`/`req.ip`, bọc `vnpayIpn` luôn trả `200` (kể cả exception → `RspCode: '99'`) |
| **Service** | `src/services/invoice.service.js` (`L660-729`, `L868-897`) | `createVnpayPaymentUrlForInvoice`, `handleVnpayIpn`, `handleVnpayReturn`, `markInvoicePaidAndFinalize` |
| **Model & Index** | `src/models/Invoice.js` (`L41-44`) | `vnpayTxnRef` có **Partial Unique Index** `{ vnpayTxnRef: { $type: 'string' } }` |
| **Test** | `tests/invoice.test.js` | Test tạo URL, IPN đầy đủ `RspCode` `00/01/02/04/97`, chứng minh Return URL không tự chốt `Paid` (`BR-17`) |

---

## 2. Cơ chế Kỹ Thuật Chi Tiết Trong `src/utils/vnpay.js`

1. **Định dạng thời gian không phụ thuộc múi giờ server (`formatVnpayDateVN`, `L9-20`):**
   - Cộng cứng `+7 * 60 * 60 * 1000` ms rồi đọc bằng `getUTCFullYear/Month/Date/Hours/Minutes/Seconds` ra định dạng `YYYYMMDDHHmmss`. Dù server deploy trên AWS/Render (UTC+0) thì `vnp_CreateDate` và `vnp_ExpireDate` (`+15 phút`) vẫn chính xác giờ Việt Nam — tránh lỗi VNPay báo "Hết hạn giao dịch".
2. **Chuẩn hóa địa chỉ IP (`normalizeClientIp`, `L23-29`):**
   - Lấy IP đầu tiên trong chuỗi `x-forwarded-for`; chuyển `::1` → `127.0.0.1` và bóc tiền tố `::ffff:` về IPv4 thuần vì cổng VNPay từ chối IPv6.
3. **Sắp xếp, Encode & Ký HMAC-SHA512 (`L32-52`):**
   - Loại `undefined`/`null`, encode key & value bằng `encodeURIComponent`, **thay `%20` bằng `+`** (đúng đặc tả VNPay v2.1.0), nối chuỗi bằng `qs.stringify(sorted, { encode: false })` rồi ký `crypto.createHmac('sha512', VNP_HASH_SECRET)`.
   - Số tiền luôn nhân **`Math.round(amount) * 100`** (`vnpay.js:88`) vì VNPay tính đến phần trăm đồng.
4. **Xác thực chữ ký chống Timing Attack (`verifyVnpaySignature`, `L107-121`):**
   - Tách bản sao `query`, xóa `vnp_SecureHash` và `vnp_SecureHashType`, sắp xếp & ký lại bằng `VNP_HASH_SECRET`, rồi so khớp độ dài + **`crypto.timingSafeEqual`**.

---

## 3. Luồng 3 Endpoint & Bảng Toàn Bộ Case (Tốt → Fail)

### 3.1. `POST /api/invoices/:id/vnpay-url` — Lễ tân khởi tạo URL thanh toán (`UC-47`, `API-02`)
- Kiểm tra hóa đơn tồn tại (`404`), đang `Unpaid` (`409`), `totalAmount > 0` (`400`).
- Sinh `vnpayTxnRef = "${invoiceCodeNoDash}${Date.now().slice(-8)}"`, tạo URL + `expiresAt` (`+15p`), lưu `vnpayTxnRef` vào hóa đơn rồi trả **`200`**.

### 3.2. `GET /api/invoices/vnpay-ipn` — Server-to-Server IPN Webhook (`API-03`, `BR-17`)
- Theo tài liệu kỹ thuật VNPay, endpoint IPN **luôn trả HTTP `200`** kèm `{ RspCode, Message }` để VNPay biết kết quả xử lý:

| Thứ tự kiểm tra | Tình huống | HTTP | `RspCode` & `Message` trả về | Có đổi DB không? | Code ở đâu |
| :-: | :--- | :-: | :--- | :-: | :--- |
| 1 | Sai / thiếu chữ ký `vnp_SecureHash` | **`200`** | `{ RspCode: '97', Message: 'Invalid signature' }` | Không | `invoice.service.js:700-702` |
| 2 | Không tìm thấy hóa đơn theo `vnp_TxnRef` | **`200`** | `{ RspCode: '01', Message: 'Order not found' }` | Không | `invoice.service.js:704-708` |
| 3 | `vnp_Amount !== Math.round(totalAmount) * 100` | **`200`** | `{ RspCode: '04', Message: 'Invalid amount' }` | Không | `invoice.service.js:710-713` |
| 4 | Hóa đơn đã ở trạng thái `Paid` trước đó (gọi đúp) | **`200`** | `{ RspCode: '02', Message: 'Order already confirmed' }` | Không | `invoice.service.js:715-717` |
| 5 | Giao dịch thất bại / khách hủy (`vnp_ResponseCode !== '00'`) | **`200`** | `{ RspCode: '00', Message: 'Confirm Success' }` | Không (giữ `Unpaid`) | `invoice.service.js:719-725` |
| 6 | Giao dịch thành công (`ResponseCode === '00'` & `TransactionStatus === '00'`) | **`200`** | `{ RspCode: '00', Message: 'Confirm Success' }` | **Có:** `markInvoicePaidAndFinalize(..., 'VNPay')` (Transaction) | `invoice.service.js:727-728` |
| 7 | Lỗi hệ thống bất ngờ / thiếu `.env` `VNP_*` | **`200`** | `{ RspCode: '99', Message: 'Unknown error' }` | Không | `invoice.controller.js:121-124` |

### 3.3. `GET /api/invoices/vnpay-return` — Browser Redirect Callback (`API-04`, `BR-17`)
- **Chỉ đọc & xác thực chữ ký**, tuyệt đối không gọi `markInvoicePaidAndFinalize`:

| Endpoint | Case | HTTP | Response / Message thực tế | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `POST /:id/vnpay-url` | Thành công | **`200`** | `{ message, data: { invoiceId, invoiceCode, vnpayTxnRef, amount, paymentUrl, expiresAt } }` | `invoice.controller.js:107`, `service.js:682-692` |
| `POST /:id/vnpay-url` | ID sai / Hóa đơn `0đ` | **`400`** | `'ID hóa đơn không hợp lệ'` / `'Tổng tiền hóa đơn bằng 0đ...'` | `controller.js:102`, `service.js:669` |
| `POST /:id/vnpay-url` | Thiếu token / Không phải `Receptionist` | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` | `invoice.routes.js:30` |
| `POST /:id/vnpay-url` | Không thấy hóa đơn / Hóa đơn đã `Paid` | **`404`** / **`409`** | `'Không tìm thấy hóa đơn'` / `'Hóa đơn đang ở trạng thái...'` | `service.js:663, 666` |
| `POST /:id/vnpay-url` | Thiếu `VNP_TMN_CODE` hoặc `VNP_HASH_SECRET` | **`500`** | `'Chưa cấu hình đầy đủ VNP_TMN_CODE...'` | `vnpay.js:60-64` |
| `GET /vnpay-return` | Chữ ký hợp lệ (`ResponseCode === '00'` hoặc khác `'00'`) | **`200`** | `{ valid: true, success: true/false, responseCode, vnpayTxnRef, amount, invoice, message }` | `service.js:886-896` |
| `GET /vnpay-return` | Chữ ký không hợp lệ / Bị sửa query trên trình duyệt | **`400`** | `'Chữ ký VNPay trả về không hợp lệ'` | `service.js:870-872` |

---

## 4. Câu hỏi hội đồng hay xoáy về VNPay (Defense Q&A)

1. **Tại sao dự án có cả VNPay lẫn PayOS?**
   - **Trả lời:** Theo SRS ban đầu nhóm thiết kế VNPay QR Sandbox (`UC-47`, `BR-17`) và đã cài đặt chuẩn v2.1.0 đầy đủ IPN/Return. Tuy nhiên VNPay Sandbox chỉ dùng thẻ test giả và không quét được bằng app ngân hàng thật khi demo trước hội đồng, nên nhóm tích hợp thêm **PayOS API v2** để quét **VietQR thật 100%** (1.000đ–5.000đ) và tự động chốt `Paid` ngay trên sân khấu bảo vệ.
2. **Tại sao `vnpay-ipn` lại luôn trả HTTP `200` ngay cả khi sai chữ ký (`RspCode: '97'`) hay lỗi server (`RspCode: '99'`)?**
   - **Trả lời:** Theo đặc tả giao thức IPN của VNPay v2.1.0, cổng VNPay phân biệt kết quả dựa trên trường JSON `RspCode` trong body của response HTTP `200` (nếu trả `400`/`500` không có `RspCode`, VNPay coi là lỗi mạng và retry liên tục). Các mã `97` (sai chữ ký), `01` (không thấy đơn), `04` (sai tiền), `02` (đã xác nhận), `00` (thành công), `99` (lỗi khác) đều tuân thủ đúng bảng mã của VNPay.
3. **Nếu khách bấm "Thanh toán thành công" rồi sửa URL `vnpay-return?vnp_ResponseCode=00` thì có làm hóa đơn chuyển sang `Paid` không?**
   - **Trả lời:** Không thể gian lận vì 2 lớp bảo vệ: (1) Sửa bất kỳ tham số nào làm hỏng chữ ký HMAC-SHA512 → `vnpay-return` ném ngay **`400`**; (2) Dù chữ ký đúng, `handleVnpayReturn` (`invoice.service.js:868-897`) hoàn toàn **chỉ đọc** (read-only), tuyệt đối không ghi DB theo `BR-17`.
