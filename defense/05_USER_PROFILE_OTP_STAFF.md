# 05 — Hồ Sơ Cá Nhân, Xác Thực OTP, Đổi/Quên Mật Khẩu & Danh Sách Nhân Sự (`/api/users`)

> **Tóm tắt nói trong 20 giây:** Cho phép mọi tài khoản tự xem/sửa profile, xác thực email bằng OTP 6 số (hiệu lực 5 phút, lưu dạng băm bcrypt), đổi mật khẩu / quên mật khẩu qua email đã xác thực, và tra cứu danh sách Bác sĩ/Groomer khả dụng (tự lọc theo dịch vụ & loại trừ người báo bận trên `StaffSchedule`).

---

## 1. Mở nhanh code trong VS Code (Code Map)

| Tầng | File | Chức năng |
| :--- | :--- | :--- |
| **Route** | `src/routes/user.routes.js` (`L1-36`) | 10 endpoint (`/me*`, `/forgot-password`, `/reset-password`, `/staff`, `/staff/:staffId/queue`) |
| **Middleware** | `src/middlewares/auth.middleware.js` | `protect` (8 route); `authorize(5 roles)` trên `GET /staff`; `authorize('Receptionist', 'Admin')` trên `GET /staff/:staffId/queue` |
| **Validator** | `src/validators/user.validator.js` | Validate profile, OTP 6 số, password, query lọc nhân sự (`includeWorkload`), `staffId` |
| **Controller** | `src/controllers/user.controller.js` (`L1-194`) | Nhận `req.user.id` từ token (chống IDOR), tự bật `includeWorkload` cho Lễ tân, trả `devToken` khi chưa có SMTP |
| **Service** | `src/services/user.service.js` (`L1-562`) | OTP + Nodemailer, cập nhật profile, đổi/reset pass, lọc nhân sự + **tính độ đông hàng đợi 2 lớp cho cả `Veterinarian` & `Groomer`** |
| **Models liên quan** | `User.js`, `Service.js`, `StaffSchedule.js`, `AppointmentService.js` | Đọc/ghi `User`; `listStaff` & `getStaffQueueDetail` đọc thêm `Service`, `StaffSchedule`, `AppointmentService` |
| **Test** | `tests/user.test.js`, `tests/services/user.service.test.js`, `tests/validators/user.validator.test.js`, `tests/roomAndQueue.test.js` | Test đầy đủ OTP, quên/đổi pass, lọc nhân sự & độ đông 2 lớp cho Bác sĩ + Groomer |

---

## 2. Chi tiết từng API — Luồng code & Toàn bộ Case

### 2.1. `GET /api/users/me` & `PUT /api/users/me` — Xem & Cập nhật hồ sơ cá nhân
- **Quyền:** Mọi role (`protect`) — `user.routes.js:8-9`. Luôn lấy `req.user.id` từ JWT (`user.controller.js:14, 32`).
- **Luồng `GET /me` (`user.service.js:102-111`):** `User.findById(userId).select(PROFILE_FIELDS).lean()` → không thấy ném `404` → trả `200 { user }`.
- **Luồng `PUT /me` (`user.service.js:116-157`):**
  1. Validate `fullName*`, `phone*`, `email?` (`user.validator.js:29-43`).
  2. Nếu đổi sang email mới khác email cũ → reset `isEmailVerified = false` và `$unset` OTP cũ (`L133-136`).
  3. Nếu gửi `email: ""` hoặc `null` → `$unset: { email: 1, emailOtpHash: 1, emailOtpExpiresAt: 1 }` và `isEmailVerified = false` (`L137-140`) để không đụng Partial Unique Index `email`.
  4. `findByIdAndUpdate(..., { returnDocument: 'after' })`; bắt Mongo `11000` → ném `409` (`L150-154`).

| API | Case | HTTP | Message / Kết quả | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `GET /me` | Tốt / User không còn trong DB | **`200`** / **`404`** | `{ user }` / `'Không tìm thấy người dùng'` | `user.service.js:106-110` |
| `PUT /me` | Tốt | **`200`** | `{ user }` (đổi email → `isEmailVerified: false`) | `user.service.js:133-147` |
| `PUT /me` | Sai format `fullName`/`phone`/`email` | **`400`** | `{ message: 'Dữ liệu không hợp lệ', errors }` | `user.controller.js:29`, `user.validator.js:32-40` |
| `PUT /me` | Không tìm thấy user | **`404`** | `'Không tìm thấy người dùng'` | `user.service.js:118-120` |
| `PUT /me` | Trùng SĐT hoặc Email với người khác (`11000`) | **`409`** | `'Số điện thoại/Email đã được sử dụng'` | `user.service.js:150-154` |

---

### 2.2. `POST /api/users/me/email/send-otp` & `POST /api/users/me/email/verify` — Xác thực Email 2 bước
- **Quyền:** Mọi role (`protect`) — `user.routes.js:10-11`.
- **Luồng bước 1 `send-otp` (`user.service.js:160-173`):** Kiểm tra user tồn tại (`404`), đã có `email` (`400`), chưa `isEmailVerified` (`400`) → gọi `createAndSendOtp` (`L78-89`): sinh OTP 6 số bằng `crypto.randomInt(100000, 1000000)`, băm `bcrypt.hash(otp, 10)`, lưu `emailOtpHash` + `emailOtpExpiresAt = now + 5 phút`, gửi Gmail (hoặc trả `devToken` nếu chưa cấu hình SMTP).
- **Luồng bước 2 `verify` (`user.service.js:176-205`):** Validate `otp` đúng 6 chữ số (`user.validator.js:45-52`) → `.select('+emailOtpHash +emailOtpExpiresAt')` → gọi `assertValidOtp` (`L92-100`: check còn hạn & `bcrypt.compare`) → bật `isEmailVerified = true` và `$unset` OTP (`L193-204`).

| Case | HTTP | Message / Kết quả | Code ở đâu |
| :--- | :-: | :--- | :--- |
| Gửi OTP thành công | **`200`** | `{ message: 'Mã xác thực đã được gửi...', devToken? }` | `user.controller.js:42-45` |
| Xác thực OTP thành công | **`200`** | `{ message: 'Xác thực email thành công', user }` | `user.controller.js:60` |
| Chưa có email / Email đã xác thực / OTP sai format / OTP sai hoặc hết 5 phút | **`400`** | `'Tài khoản chưa cập nhật...'` / `'Email này đã được xác thực'` / `'Mã xác thực không hợp lệ hoặc đã hết hạn'` | `user.service.js:94,98,166,169,185,188` |
| User không tồn tại | **`404`** | `'Không tìm thấy người dùng'` | `user.service.js:163, 182` |

---

### 2.3. `POST /api/users/forgot-password` & `POST /api/users/reset-password` — Quên mật khẩu (Public)
- **Quyền:** Công khai (không cần token) — `user.routes.js:18-19`.
- **Luồng `forgot-password` (`user.service.js:208-223`):** Validate `email` → tìm user theo email (`404` nếu không thấy) → bắt buộc `isEmailVerified === true` (`400`) → chặn nếu `status === 'Locked'` (`403`) → gửi OTP 6 số (`5 phút`).
- **Luồng `reset-password` (`user.service.js:226-246`):** Chấp nhận cả field `otp` hoặc `token` (khớp FE, `user.validator.js:66`) + `password` (`8–72` ký tự) → kiểm tra user (`404`), `isEmailVerified` (`400`), `assertValidOtp` (`400`) → lưu `passwordHash` mới và `$unset` OTP (`L241-245`).

| Case | HTTP | Message | Code ở đâu |
| :--- | :-: | :--- | :--- |
| Gửi OTP / Đặt lại mật khẩu thành công | **`200`** | `'Mã OTP khôi phục...'` / `'Đặt lại mật khẩu thành công'` | `user.controller.js:75, 94` |
| Sai format email/otp/password, email chưa verify, OTP sai/hết hạn | **`400`** | Chi tiết theo trường hoặc `'Mã xác thực không hợp lệ hoặc đã hết hạn'` | `user.validator.js:54-78`, `user.service.js:94,98,216,236` |
| Tài khoản bị `Locked` gọi quên mật khẩu | **`403`** | `'Tài khoản đã bị khoá, vui lòng liên hệ quản trị viên'` | `user.service.js:218-220` |
| Không có tài khoản ứng với email | **`404`** | `'Không tìm thấy tài khoản với email này'` | `user.service.js:213, 233` |

---

### 2.4. `POST /api/users/me/password/send-otp` & `PUT /api/users/me/password` — Đổi mật khẩu khi đang đăng nhập
- **Quyền:** Mọi role (`protect`) — `user.routes.js:14-15`.
- **Luồng (`user.service.js:249-284`):**
  - Bắt buộc tài khoản đã có email **và đã `isEmailVerified`** (`400`).
  - Ở bước `PUT /me/password`: validate `otp` (6 số), `currentPassword`, `newPassword` (`8–72`, **phải khác `currentPassword`** ở `user.validator.js:93-95`) → kiểm tra đúng mật khẩu hiện tại bằng `bcrypt.compare` (`L273-275`, sai → `400`) → `assertValidOtp` (`400`) → lưu `passwordHash` mới & xóa OTP (`L279-283`).

---

### 2.5. `GET /api/users/staff` — Tra cứu danh sách Bác sĩ / Groomer khả dụng & Độ đông hàng đợi (Lớp 1)
- **Quyền:** Tất cả 5 role đã đăng nhập — `user.routes.js:21-26`.
- **Query:** `role?` (`Veterinarian|Groomer`), `status?` (mặc định `Active`), `search?`, `date?`/`workDate?` (`YYYY-MM-DD`), `shift?` (`MORNING|AFTERNOON|EVENING`), `time?` (`HH:mm`), `serviceId?`, `includeWorkload?` (`true|false`), `page?`, `limit?` (`1–100`).
- **Tự bật `includeWorkload` cho Lễ tân (`user.controller.js:136-144`):** Nếu client không truyền rõ `includeWorkload`, khi `req.user.role === 'Receptionist'` gọi kèm `role=Veterinarian`, `role=Groomer` hoặc `serviceId` thì BE tự bật `includeWorkload = true`.
- **Luồng thông minh (`user.service.js:325-460`):**
  1. Nếu truyền `serviceId` (`L340-357`): đọc `Service` (`404` nếu không thấy) → suy ra `requiredRole` (`Grooming → Groomer`, khác → `Veterinarian`). Nếu client lọc `role` mâu thuẫn → trả mảng rỗng ngay.
  2. Nếu truyền `date`/`workDate` hoặc `shift` (`L364-386`): tự tính `effectiveShift` → gọi `findBusyStaffIds` từ `staffSchedule.service.js` → loại trừ bằng `filter._id = { $nin: busyIds }` (**mô hình Blacklist**).
  3. **Khi `includeWorkload === true` (`L409-459`):** Truy vấn 1 lần (`$in`) tất cả `AppointmentService` đang `InProgress` hoặc `Waiting` của toàn bộ **`Veterinarian` và `Groomer`** khớp bộ lọc → gọi `buildWorkloadSummary` tính `{ inProgressCount, waitingCount, totalActiveCount, estimatedWaitMinutes, workloadStatus: 'Free' | 'InExam' | 'Busy' }` (`0 ca → Free`, `1-2 ca → InExam`, `>= 3 ca → Busy`) → **sắp xếp nhân sự ít thời gian chờ & ít ca nhất lên đầu** rồi mới cắt trang.
  4. Tìm kiếm regex đã escape chống ReDoS, chỉ `.select('code fullName role status')` (không lộ SĐT/email/password).

| Case | HTTP | Kết quả / Message | Code ở đâu |
| :--- | :-: | :--- | :--- |
| Thành công (có hoặc không có `workload`) | **`200`** | `{ items: [{ _id, code, fullName, role, status, workload? }], pagination }` | `user.service.js:402-405, 456-459` |
| Sai query (`role`, `date`, `shift`, `time`, `serviceId`, `includeWorkload`, `page`, `limit`) | **`400`** | `{ message: 'Dữ liệu không hợp lệ', errors }` | `user.controller.js:132`, `user.validator.js` |
| `serviceId` không tồn tại | **`404`** | `'Không tìm thấy dịch vụ'` | `user.service.js:344-348` |

---

### 2.6. `GET /api/users/staff/:staffId/queue` — Chi tiết hàng đợi của 1 Bác sĩ / Groomer (Lớp 2)
- **Quyền:** Chỉ `Receptionist` và `Admin` — `user.routes.js:29-34`. (`PetOwner`, `Veterinarian`, `Groomer` bị **`403`**).
- **Luồng (`user.service.js:463-548`):**
  1. Kiểm tra `staffId` hợp lệ (`400`), tìm user (`404`).
  2. Chỉ hỗ trợ 2 vai trò lâm sàng **`STAFF_ROLES = ['Veterinarian', 'Groomer']`** — truyền ID của `Receptionist`/`Admin`/`PetOwner` trả **`400`** (`L468-473`).
  3. Lấy danh sách `AppointmentService` của nhân sự đang `InProgress | Waiting`, populate `serviceId` (`code, name, defaultDuration`) và `orderId → petId`.
  4. Sắp xếp: **`InProgress` trước `Waiting` → `isEmergency: true` trước → `enqueueAt` tăng dần** (`L490-502`), tính `waitingMinutes` từ `enqueueAt` → trả **`200`** `{ message, data: { staff, workload, items } }`.

| Case | HTTP | Kết quả / Message | Code ở đâu |
| :--- | :-: | :--- | :--- |
| Lễ tân / Admin xem hàng đợi Bác sĩ hoặc Groomer thành công | **`200`** | `{ message: 'Lấy chi tiết hàng đợi của nhân sự thành công', data: { staff, workload, items } }` | `user.controller.js:174-177`, `user.service.js:543-547` |
| `staffId` sai ObjectId / Không phải `Veterinarian` hay `Groomer` | **`400`** | `'Dữ liệu không hợp lệ'` / `'Chỉ hỗ trợ xem chi tiết hàng đợi cho Bác sĩ thú y (Veterinarian) hoặc Nhân viên Spa (Groomer)'` | `user.controller.js:170`, `user.service.js:468-473` |
| Role không phải `Receptionist`/`Admin` | **`403`** | `'Bạn không có quyền...'` | `user.routes.js:32` |
| Không tìm thấy nhân sự | **`404`** | `'Không tìm thấy nhân sự'` | `user.service.js:465-467` |

---

## 3. Câu hỏi hội đồng hay xoáy (Defense Q&A)

1. **Mã OTP lưu trong MongoDB dạng rõ hay dạng băm? Nếu lộ DB thì kẻ gian có đọc được OTP không?**
   - **Trả lời:** Lưu dạng băm `bcrypt.hash(otp, 10)` vào `emailOtpHash` (`user.service.js:80`), đồng thời `select: false` trên Model `User.js:10-11`, có hạn 5 phút (`OTP_TTL_MS`) và bị `$unset` xóa sạch ngay sau khi xác thực thành công (`L197, L244, L282`).
2. **Nếu người dùng đổi sang email mới trong `PUT /api/users/me` thì trạng thái xác thực cũ thế nào?**
   - **Trả lời:** `user.service.js:133-136` so sánh `trimmedEmail !== currentUser.email`; nếu khác lập tức reset `isEmailVerified = false` và xóa OTP cũ để bắt xác thực lại email mới.
3. **Ở `GET /api/users/staff`, làm sao biết bác sĩ nào rảnh mà không cần Admin phải tạo lịch làm việc mỗi ngày?**
   - **Trả lời:** Dùng mô hình **Blacklist**: mặc định bác sĩ `Active` đều rảnh, chỉ khi họ báo bận mới có bản ghi trong `StaffSchedule`. `user.service.js:346-349` gọi `findBusyStaffIds` rồi loại trừ bằng `$nin: busyIds`.
4. **Một điểm nhỏ hội đồng có thể góp ý ở `resetPassword`?**
   - **Trả lời:** `user.service.js:228-237` chưa kiểm tra `user.status === 'Locked'` ở bước `resetPassword` (mới chặn ở bước `forgotPassword:218-220`). Nếu tài khoản bị khóa giữa bước 1 và bước 2, vẫn nên chặn thêm ở `resetPassword` (nhưng dù có đặt lại được pass thì `login` và `protect` vẫn chặn `403`).
