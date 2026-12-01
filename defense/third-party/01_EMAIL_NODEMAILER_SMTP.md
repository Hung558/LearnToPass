# 01 — Dịch Vụ Email: Nodemailer & Gmail SMTP (Chi Tiết 3 Luồng)

> **Tóm tắt nói trong 20 giây:** VCMOS dùng thư viện **`nodemailer`** kết nối **Gmail SMTP** (qua `service: 'gmail'` + App Password trong `.env`) cho **3 luồng nghiệp vụ**: (1) Gửi mã OTP 6 số cho xác thực email, đổi mật khẩu và quên mật khẩu; (2) Gửi email **BCC** báo cho toàn bộ Lễ tân mỗi khi có lịch hẹn Online mới; (3) Gửi email báo **Nhập viện / Xuất viện** cho chủ nuôi có email đã xác thực. Cả 3 luồng đều có cơ chế fallback an toàn cho môi trường dev/test và không bao giờ làm hỏng giao dịch chính nếu SMTP gặp sự cố ở luồng thông báo.

---

## 1. Bản đồ Code (Code Map)

| Luồng Email | File & Dòng code chính | Hàm gửi mail | Người nhận | Khi SMTP lỗi thì sao? |
| :--- | :--- | :--- | :--- | :--- |
| **1. OTP (Xác thực email, Đổi pass, Quên pass)** | `src/services/user.service.js` (`L26-89`, `L160-284`) | `sendOtpEmail` (`L26-75`), `createAndSendOtp` (`L78-89`) | Chính `user.email` | Ném lỗi lên controller → **`500`** (vì người dùng bắt buộc phải nhận được OTP mới đi tiếp được) |
| **2. Lịch hẹn Online mới** | `src/services/appointmentOrder.service.js` (`L57-150`, `L400+`) | `escapeHtml` (`L57-63`), `sendNewAppointmentEmail` (`L65-133`), `notifyReceptionistsNewAppointment` | **BCC** toàn bộ `Receptionist` đang `Active` & `isEmailVerified: true` | **Fire-and-forget:** catch lỗi chỉ `console.error`, đơn hẹn vẫn tạo thành công **`201`** |
| **3. Nhập viện / Xuất viện** | `src/services/inpatientRecord.service.js` (`L17-89`, hàm admit & discharge) | `escapeHtml` (`L17-18`), `sendInpatientEmail` (`L26-83`), `findNotifiableOwner` (`L86-89`) | Chủ thú cưng có `email` **và** `isEmailVerified === true` | **Fire-and-forget:** catch lỗi chỉ `console.error`, nhập/xuất viện vẫn thành công **`201`/`200`** |

---

## 2. Cơ chế Cấu hình, Môi trường & Bảo mật

### 2.1. Biến môi trường & Chế độ Dev / Test / Production
- **Biến `.env`:** `EMAIL_USER` (địa chỉ Gmail gửi đi) và `EMAIL_PASS` (**Google App Password 16 ký tự** sau khi bật 2FA, không dùng mật khẩu Gmail cá nhân).
- **Chốt chặn thông minh ở cả 3 luồng:**
  ```js
  if (!emailUser || !emailPass || process.env.NODE_ENV === 'test') {
    if (process.env.NODE_ENV !== 'test') {
      console.log(`[DEV EMAIL ...] ...`);
    }
    return false;
  }
  ```
  - **`NODE_ENV === 'test'` (chạy Jest):** Tuyệt đối không kết nối Gmail thật và không spam console log, luôn trả `sentViaEmail: false`. Riêng luồng OTP trả `devToken: otp` để bộ test tự động đọc mã OTP kiểm thử end-to-end.
  - **Dev chưa điền `EMAIL_USER`/`EMAIL_PASS`:** Không crash app, in nội dung/mã OTP ra terminal; luồng OTP trả thêm `devToken` trong JSON để dev/thầy test nhanh không cần mở hộp thư.
  - **Production (có đủ `EMAIL_USER` + `EMAIL_PASS` và `NODE_ENV !== 'test'`):** Tạo `nodemailer.createTransport({ service: 'gmail', auth: { user, pass } })`, gửi cả `text` (plain text dự phòng) và `html` (template thương hiệu VCMOS màu `#0d9488`). **Tuyệt đối không trả `devToken` ra response** (`devToken: undefined`).

### 2.2. Bảo mật chống lộ thông tin & XSS
1. **Bảo mật OTP (`user.service.js:78-100`):**
   - Sinh 6 chữ số bằng CSPRNG `crypto.randomInt(100000, 1000000)` (không dùng `Math.random()`).
   - **Không bao giờ lưu OTP dạng rõ trong DB:** băm `bcrypt.hash(otp, 10)` lưu vào `emailOtpHash` (`select: false` trong `User.js:10-11`), đặt hạn cứng **5 phút** (`OTP_TTL_MS = 5 * 60 * 1000`).
   - Sau khi xác thực/đổi pass/reset pass thành công → lập tức **`$unset: { emailOtpHash: 1, emailOtpExpiresAt: 1 }`** chống dùng lại (replay attack).
2. **Bảo mật BCC (`appointmentOrder.service.js:90-93`):**
   - Đặt `to: emailUser` và `bcc: recipients` để gửi 1 lần cho nhiều Lễ tân nhưng **không làm lộ địa chỉ email cá nhân giữa các Lễ tân với nhau**.
3. **Chỉ gửi thông tin y tế cho Email đã xác thực (`inpatientRecord.service.js:86-89`):**
   - `findNotifiableOwner` kiểm tra `owner && owner.email && owner.isEmailVerified` — tránh gửi thông tin nhập/xuất viện nhầm tới địa chỉ email gõ sai chưa xác thực.
4. **Chống HTML Injection / XSS trong nội dung Email:**
   - Cả `appointmentOrder.service.js:57-63` và `inpatientRecord.service.js:17-18` đều chạy `escapeHtml()` (`&`, `<`, `>`, `"`, `'`) cho mọi chuỗi do người dùng nhập (`fullName`, `petName`, `note`, `reason`, `observations`...) trước khi ghép vào template HTML.

---

## 3. Chi tiết từng Endpoint & Toàn bộ Case (Tốt → Fail)

### 3.1. Luồng 1 — OTP Email (`src/routes/user.routes.js`, `user.controller.js`, `user.service.js`)

| Endpoint | Quyền | Case | HTTP | Response / Message thực tế | Code ở đâu |
| :--- | :--- | :--- | :-: | :--- | :--- |
| `POST /api/users/me/email/send-otp` | `protect` (mọi role) | Gửi OTP xác thực email thành công | **`200`** | `{ message: 'Mã xác thực đã được gửi đến email của bạn', ...(devToken && { devToken }) }` | `user.controller.js:42-45` |
| `POST /api/users/me/email/send-otp` | `protect` | User chưa có email / Email đã `isEmailVerified: true` | **`400`** | `'Tài khoản chưa cập nhật địa chỉ email'` / `'Email này đã được xác thực'` | `user.service.js:165-170` |
| `POST /api/users/me/email/send-otp` | `protect` | Không tìm thấy user trong DB | **`404`** | `'Không tìm thấy người dùng'` | `user.service.js:163` |
| `POST /api/users/me/email/verify` | `protect` | Xác thực OTP đúng → bật `isEmailVerified: true`, xóa OTP | **`200`** | `{ message: 'Xác thực email thành công', user }` | `user.controller.js:60`, `user.service.js:193-204` |
| `POST /api/users/me/email/verify` | `protect` | OTP không đủ 6 số / chưa có OTP / hết hạn 5 phút / sai OTP | **`400`** | `'Dữ liệu không hợp lệ'` / `'Mã xác thực không hợp lệ hoặc đã hết hạn'` | `user.validator.js:45-52`, `user.service.js:92-100` |
| `POST /api/users/me/password/send-otp` | `protect` | Gửi OTP đổi mật khẩu thành công | **`200`** | `{ message: 'Mã xác thực đổi mật khẩu đã được gửi...', devToken? }` | `user.controller.js:103-107` |
| `POST /api/users/me/password/send-otp` | `protect` | Chưa có email hoặc chưa xác thực email | **`400`** | `'Bạn cần xác thực địa chỉ email trước khi đổi mật khẩu'` | `user.service.js:254-258` |
| `PUT /api/users/me/password` | `protect` | Đổi mật khẩu thành công (đúng pass cũ + đúng OTP) | **`200`** | `{ message: 'Đổi mật khẩu thành công' }` | `user.controller.js:122` |
| `PUT /api/users/me/password` | `protect` | Pass mới trùng pass cũ / Sai pass cũ / OTP sai hoặc hết hạn | **`400`** | `'Mật khẩu hiện tại không chính xác'` / `'Mã xác thực không hợp lệ hoặc đã hết hạn'` | `user.validator.js:93-95`, `user.service.js:273-278` |
| `POST /api/users/forgot-password` | **Public** | Gửi OTP khôi phục mật khẩu thành công | **`200`** | `{ message: 'Mã OTP khôi phục mật khẩu đã được gửi...', devToken? }` | `user.controller.js:75-79` |
| `POST /api/users/forgot-password` | **Public** | Email sai format / Email chưa xác thực | **`400`** | `'Email này chưa được xác thực'` | `user.service.js:215-217` |
| `POST /api/users/forgot-password` | **Public** | Tài khoản đang bị `Locked` | **`403`** | `'Tài khoản đã bị khoá, vui lòng liên hệ quản trị viên'` | `user.service.js:218-220` |
| `POST /api/users/forgot-password` | **Public** | Không có tài khoản với email này | **`404`** | `'Không tìm thấy tài khoản với email này'` | `user.service.js:212-214` |
| `POST /api/users/reset-password` | **Public** | Đặt lại mật khẩu mới thành công & xóa OTP | **`200`** | `{ message: 'Đặt lại mật khẩu thành công' }` | `user.controller.js:94` |
| Mọi luồng gửi OTP thật | — | Lỗi mạng / Gmail SMTP từ chối (`EAUTH`, `ETIMEDOUT`) | **`500`** | Message lỗi từ transport (controller bắt ở `catch`) | `user.service.js:40-72`, `user.controller.js:48,81,109` |

### 3.2. Luồng 2 & 3 — Email thông báo tự động (Lịch hẹn mới & Nhập/Xuất viện)

| Endpoint kích hoạt | Điều kiện gửi email | Khi gửi thành công / thiếu email / lỗi SMTP | Code ở đâu |
| :--- | :--- | :--- | :--- |
| `POST /api/appointment-orders/online` & `POST /api/appointment-services/online-booking` | Tìm tất cả `User` có `{ role: 'Receptionist', status: 'Active', isEmailVerified: true, email: { $type: 'string' } }`. Nếu có ≥ 1 người → gửi 1 email BCC. | Đơn hẹn **luôn trả `201`** ngay cả khi không có lễ tân nào verify email hoặc Gmail SMTP lỗi (catch log nội bộ). | `appointmentOrder.service.js:65-150` |
| `POST /api/inpatient-records` (Nhập viện) | `findNotifiableOwner`: chủ thú cưng có `email` **và** `isEmailVerified === true`. Gửi thông tin thú cưng, mã chuồng, bác sĩ phụ trách, thời điểm nhập viện (giờ VN). | Hồ sơ nội trú **luôn trả `201`**, lỗi SMTP chỉ log không rollback DB. | `inpatientRecord.service.js:26-89` |
| `PATCH /api/inpatient-records/:id/discharge` (Xuất viện) | `findNotifiableOwner`: chủ thú cưng có `email` & `isEmailVerified === true`. Gửi thông báo bé sẵn sàng đón + lời dặn xuất viện (`dischargeNotes`). | Xuất viện **luôn trả `200`**, lỗi SMTP chỉ log. | `inpatientRecord.service.js:26-89` |

---

## 4. Câu hỏi hội đồng hay xoáy về Email (Defense Q&A)

1. **Nếu Gmail SMTP bị lỗi hoặc hết hạn mức gửi (500 mail/ngày của Gmail miễn phí) đúng lúc khách đặt lịch online thì khách có bị mất đơn đặt lịch không?**
   - **Trả lời:** Không. Ở luồng đặt lịch (`appointmentOrder.service.js`) và nhập/xuất viện (`inpatientRecord.service.js`), việc gửi email được bọc trong cơ chế fire-and-forget kèm `.catch(err => console.error(...))`, hoàn toàn tách khỏi luồng ghi MongoDB nên đơn hẹn vẫn trả **`201`** bình thường. Chỉ duy nhất luồng OTP (`user.service.js`) mới `await` lỗi SMTP để báo người dùng gửi lại vì OTP bắt buộc phải đến tay user.
2. **Tại sao luồng gửi OTP trả `devToken` trong môi trường dev/test? Lên Production có bị lộ OTP trong API response không?**
   - **Trả lời:** Tuyệt đối không lộ lên Production. `sendOtpEmail` trả `true` khi chạy ở môi trường có đủ `EMAIL_USER` + `EMAIL_PASS` (và `NODE_ENV !== 'test'`), lúc đó `createAndSendOtp` gán `devToken: undefined` (`user.service.js:88`) và được kiểm chứng trực tiếp bằng unit test trong `tests/services/user.service.test.js:366-383`.
3. **Tại sao phải dùng `crypto.randomInt` và `bcrypt.hash` cho mã OTP 6 số?**
   - **Trả lời:** `crypto.randomInt(100000, 1000000)` đảm bảo tính ngẫu nhiên mật mã học (CSPRNG), tránh dự đoán chuỗi từ `Math.random()`. Băm bằng `bcrypt` (salt 10) + đặt `select: false` + hết hạn 5 phút + xóa ngay sau khi dùng giúp ngay cả khi lộ snapshot DB cũng không ai đọc được mã OTP đang còn hiệu lực.
4. **Hạn chế hiện tại và hướng nâng cấp thực tế nếu lên production quy mô lớn?**
   - **Trả lời:** Gmail SMTP có giới hạn ~500 email/ngày và gửi đồng bộ trong request OTP. Khi mở rộng quy mô, chỉ cần đổi phần `nodemailer.createTransport(...)` sang SMTP/API của dịch vụ chuyên dụng (SendGrid / AWS SES / Resend) và đưa job gửi email thông báo vào hàng đợi (BullMQ/Redis) mà không phải sửa nghiệp vụ tầng service.
