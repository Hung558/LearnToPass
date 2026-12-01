# 06 — Thư Viện Tạo PDF (`pdfmake`) & Tiến Trình Ngầm (`node-cron` — `JOB-01` Quá Hạn 30 Phút)

> **Tóm tắt nói trong 20 giây:** Hai thành phần hạ tầng phụ trợ còn lại của VCMOS_BE gồm: (1) **`pdfmake`** xuất biên lai hóa đơn PDF tiếng Việt trực tiếp từ dữ liệu **snapshot bất biến** trong `Invoice.items` dưới dạng binary stream `application/pdf` (không ghi file ra ổ đĩa); và (2) **`node-cron` (`JOB-01`)** chạy định kỳ **mỗi 5 phút** theo giờ Việt Nam (`Asia/Ho_Chi_Minh`) tự động đánh dấu `Overdue` các đơn `Booked` chưa Check-in quá **30 phút** kể từ giờ hẹn, có chống race condition với Lễ tân Check-in, retry 3 lần khi DB gián đoạn, và startup catch-up khi server khởi động lại.

---

## Phần A — Xuất Biên Lai Hóa Đơn PDF (`pdfmake` — `UC-48`, `SCR-15`)

### A.1. Bản đồ Code
- **Khởi tạo `PdfPrinter`:** `src/services/invoice.service.js:30-37` (khởi tạo 1 lần ở module scope để tái sử dụng bộ font trong RAM, không đọc lại font trên mỗi request).
- **Hàm dựng PDF:** `generateInvoicePdf` — `src/services/invoice.service.js:1061-1177`.
- **Controller & Route:** `GET /api/invoices/:id/pdf` — `src/routes/invoice.routes.js:35` (`protect`, `authorize('Receptionist', 'Admin', 'PetOwner')`), `src/controllers/invoice.controller.js:250-266`.

### A.2. Cơ chế hoạt động & Điểm kỹ thuật
1. **Hỗ trợ 100% dấu tiếng Việt:** Nạp 4 biến thể font **`Roboto`** (`normal`, `bold`, `italics`, `bolditalics`) từ `pdfmake/build/vfs_fonts` — không bị lỗi ô vuông tiếng Việt như font Helvetica mặc định của PDFKit.
2. **Bảo mật chống IDOR (`BR-23`):** `generateInvoicePdf` gọi `assertCanAccessInvoice(currentUser, invoice)` (`L1067`) — `PetOwner` chỉ tải được biên lai của thú cưng thuộc sở hữu của mình (hóa đơn người khác bị chặn **`403`**).
3. **Bất biến theo Snapshot:** Bảng khoản mục đọc trực tiếp từ `invoice.items[].itemNameSnapshot`, `unitPriceSnapshot`, `subtotal` (`L1072-1079`) — dù sau này Admin đổi giá dịch vụ/sản phẩm thì in lại biên lai cũ vẫn giữ đúng con số đã thu.
4. **Stream trực tiếp từ RAM (`L1164-1171`):** Gom các `chunk` từ `pdfPrinter.createPdfKitDocument(docDefinition)` thành `Buffer`, controller set header:
   - `Content-Type: application/pdf`
   - `Content-Disposition: inline; filename="INV-XXXXXX.pdf"` *(mở xem trực tiếp trên tab trình duyệt hoặc bấm tải xuống)*.

### A.3. Bảng Case cho `GET /api/invoices/:id/pdf`

| Case | HTTP | Response / Kết quả | Code ở đâu |
| :--- | :-: | :--- | :--- |
| Thành công (`Receptionist`, `Admin`, hoặc `PetOwner` chủ thú cưng) | **`200`** | Binary PDF (`Content-Type: application/pdf`, `filename="INV-XXXXXX.pdf"`) | `invoice.controller.js:260-263`, `invoice.service.js:1164-1176` |
| `id` sai định dạng ObjectId | **`400`** | `{ message: 'ID hóa đơn không hợp lệ', errors }` | `invoice.controller.js:253-256` |
| Chưa đăng nhập / Role là `Veterinarian` hoặc `Groomer` | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` | `invoice.routes.js:35` |
| `PetOwner` truy cập PDF hóa đơn của khách khác (IDOR) | **`403`** | `'Bạn không có quyền truy cập hóa đơn này'` | `invoice.service.js:1067` |
| Không tìm thấy hóa đơn | **`404`** | `'Không tìm thấy hóa đơn'` | `invoice.service.js:1063-1065` |

---

## Phần B — Tiến Trình Ngầm `JOB-01` Đánh Dấu Quá Hạn (`node-cron`)

### B.1. Bản đồ Code
- **Khởi chạy khi server bật:** `server.js:75-84` (chỉ chạy trong `if (require.main === module)`, không chạy khi Jest test).
- **Đăng ký & Catch-up:** `src/jobs/index.js` (`L1-31`).
- **Logic lõi & Retry:** `src/jobs/flagOverdueAppointments.job.js` (`L1-293`).
- **API chạy tay cho Admin:** `POST /api/appointment-orders/flag-overdue` — `src/routes/appointmentOrder.routes.js:23` (`authorize('Admin')`), `src/controllers/appointmentOrder.controller.js`.
- **Test:** `tests/flagOverdueJob.test.js`.

### B.2. Luồng chạy chi tiết (Quy tắc Quá hạn 30 phút & `BR-08`)
1. **Lịch chạy định kỳ (`flagOverdueAppointments.job.js:5-7, L250-276`):**
   - Biểu thức cron mặc định: **`*/5 * * * *`** (mỗi 5 phút) theo múi giờ **`Asia/Ho_Chi_Minh`**, cho phép ghi đè qua `OVERDUE_JOB_CRON` (nếu cấu hình sai cú pháp `cron.validate()` tự rơi về mặc định).
   - Thời gian ân hạn mặc định: **`30` phút** (`DEFAULT_OVERDUE_GRACE_MINUTES = 30`, cho phép ghi đè qua `OVERDUE_GRACE_MINUTES`).
2. **Startup Catch-up (`src/jobs/index.js:16-24`):**
   - Ngay sau khi `connectDB()` thành công lúc server khởi động lại, chạy bất đồng bộ 1 lượt `runFlagOverdueWithRetry({ now: new Date(), includePastDates: true, maxRetries: 2, retryDelayMs: 5000 })` để quét bù toàn bộ đơn đã quá hạn trong thời gian server tạm tắt mà vẫn giữ nguyên các đơn chưa tới hạn.
3. **Điều kiện xác định đơn quá hạn (`isOrderOverdueAt`, `L60-75`):**
   - Chỉ quét đơn thỏa `{ date <= targetDate, derivedStatus: 'Booked', checkedInAt: null }` (`L110-114`). Đơn đã `CheckedIn`, `InProgress`, `Done`, `Cancelled` không bao giờ bị đụng tới.
   - `order.date < todayStr` (ngày trước hôm nay) → **chắc chắn quá hạn**.
   - `order.date > todayStr` (ngày tương lai) → **không quá hạn**.
   - `order.date === todayStr` → quá hạn khi **`now >= (date + slotStart giờ VN) + graceMinutes`**. Nếu `order.slotStart` bị `null`, BE tải hàng loạt `scheduledStart` của dịch vụ đầu tiên bằng 1 truy vấn `$in` (`L122-142`, tránh N+1).
4. **Chống Race Condition với Lễ tân Check-in (`L162-172`):**
   - Cập nhật từng đơn bằng lệnh nguyên tử `AppointmentOrder.findOneAndUpdate({ _id, derivedStatus: 'Booked', checkedInAt: null }, { $set: { derivedStatus: 'Overdue' } })`. Nếu Lễ tân vừa bấm Check-in đúng mili-giây trước đó → điều kiện không khớp → trả `null` → tăng `skippedCount` và bỏ qua an toàn.
5. **Quy tắc `BR-08` (`L174-180`):**
   - Chỉ chuyển **dịch vụ đầu tiên (`sort: { sequenceNo: 1 }`)** còn `Booked` sang `Overdue`; các dịch vụ #2, #3 giữ nguyên `Booked` và **không hủy đơn** (`cancelReason` vẫn `null`). Đồng thời thú cưng vẫn được phép đặt lịch mới hoặc khám Walk-in lại trong ngày vì bộ lọc chống trùng đã loại trừ `'Overdue'`.
6. **Cơ chế Retry (`runFlagOverdueWithRetry`, `L212-245`):**
   - Khi DB gián đoạn, tự thử lại tối đa **3 lần**, mỗi lần cách nhau **30 giây** (`DEFAULT_RETRY_DELAY_MS = 30000`). Nếu cả 3 lần thất bại, ghi log `[JOB-01 Overdue][CRITICAL]` và catch trong cron callback (`L262-264`) để **không làm sập Express server**.

### B.3. Bảng Case cho `POST /api/appointment-orders/flag-overdue`

| Case | HTTP | Response / Kết quả | Code ở đâu |
| :--- | :-: | :--- | :--- |
| Admin chạy tay thành công (`{ date?, includePastDates?, graceMinutes? }`) | **`200`** | `{ message, data: { targetDate, includePastDates, graceMinutes, scannedCount, flaggedCount, notDueYetCount, skippedCount, flaggedOrders } }` | `appointmentOrder.controller.js`, `flagOverdueAppointments.job.js:197-206` |
| Sai format `date` (vd `2026-02-31`), sai `graceMinutes` âm hoặc `now` hỏng | **`400`** | `{ message, errors? }` | `flagOverdueAppointments.job.js:94-106`, `appointmentOrder.controller.js` |
| Thiếu token / Role khác `Admin` | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` | `appointmentOrder.routes.js:23` |
| DB mất kết nối khi cron chạy ngầm | *(background)* | Retry 3 lần × 30s → log `CRITICAL`, không crash Express | `flagOverdueAppointments.job.js:223-244, 262-264` |

---

## Phần C — Câu hỏi hội đồng hay xoáy (Defense Q&A)

1. **Tại sao chạy `npm test` không bị `node-cron` chạy ngầm làm Jest báo lỗi open handles?**
   - **Trả lời:** Vì `server.js:75` chỉ gọi `startBackgroundJobs()` bên trong `if (require.main === module)`. Khi Supertest `require('../server')`, cron không khởi chạy. Riêng test kiểm tra hàm `scheduleFlagOverdueJob` trong `tests/flagOverdueJob.test.js` tự gọi `task.stop()` ngay sau khi assert.
2. **Nếu server bị tắt lúc 09:30 và bật lại lúc 10:15, các lịch hẹn lúc 09:00 có bị bỏ sót không?**
   - **Trả lời:** Không. Ngay khi `connectDB()` thành công ở `server.js:83`, `startBackgroundJobs()` chạy lập tức 1 lượt **startup catch-up** tại `now = 10:15`, quét ngay các đơn 09:00 đã quá 30 phút (và các đơn quá khứ) mà vẫn giữ nguyên các đơn 10:00 chưa quá 30 phút.
3. **Tại sao xuất PDF bằng `pdfmake` ở phía Backend thay vì dùng `window.print()` ở Frontend?**
   - **Trả lời:** Render PDF ở BE đảm bảo 3 yếu tố: (1) Định dạng bảng biểu, font tiếng Việt và bố cục biên lai **đồng nhất 100%** trên mọi trình duyệt/thiết bị; (2) Dữ liệu lấy trực tiếp từ snapshot chính gốc trong MongoDB (khách không thể F12 sửa số tiền trên DOM rồi in giả); (3) Kiểm soát chặt quyền sở hữu `BR-23` trước khi trả file.
