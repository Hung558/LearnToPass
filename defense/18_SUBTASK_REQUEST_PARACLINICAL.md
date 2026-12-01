# 18 — Chỉ Định Cận Lâm Sàng & Hàng Đợi Chung Của Phòng (`/api/subtask-requests` — `UC-33`, `UC-34`, `MSG26`)

> **Tóm tắt nói trong 20 giây:** Khi đang khám chính (`InProgress`), Bác sĩ chỉ định xét nghiệm/siêu âm/cắt móng (`SubtaskRequest`, tự sinh mã **`SUB-XXXXXX`**) đẩy vào **Hàng đợi chung của Phòng chuyên dụng (`roomId`, `assignedStaffId: null`, `status: 'Pending'`)** thay vì phải chọn đích danh 1 người. Nhân sự thuộc phòng (kiểm tra qua `canStaffAccessRoom`) xem hàng đợi chung (`GET /room-queue`), bấm **Nhận việc nguyên tử (`POST /:id/claim`: `Pending → InProgress`)** chống tranh chấp 2 người cùng nhận, rồi trả kết quả chữ/ảnh Cloudinary (`PATCH /:id/complete`, có dọn ảnh mồ côi). Chốt chặn **`MSG26`** ngăn Bác sĩ chính hoàn tất bệnh án khi còn Sub-task chưa `Completed`.

---

## 1. Mở nhanh code trong VS Code (Code Map)

| Tầng | File | Chức năng |
| :--- | :--- | :--- |
| **Route** | `src/routes/subtaskRequest.routes.js` (`L1-74`) | `protect` toàn bộ; 9 API (`/`, `/room-queue`, `/my-queue`, `/service/:id`, `/:id`, `/:id/claim`, `/:id/start`, `/:id/complete` + `uploadSubtaskResultPhoto`, `DELETE /:id`) |
| **Validator** | `src/validators/subtaskRequest.validator.js` | Chặn trường lạ (Mass Assignment), cấm gửi `assignedStaffId` khi tạo (dùng `roomId`/`serviceId`), yêu cầu ít nhất `resultText` hoặc `resultImage` khi complete |
| **Controller** | `src/controllers/subtaskRequest.controller.js` | 9 handler chuẩn hóa response |
| **Service** | `src/services/subtaskRequest.service.js` (`L1-558`) | Tự định tuyến phòng theo `Room.serviceIds` / `Service.defaultRoomId`, `canStaffAccessRoom`, atomic `claim` chống race condition, upload & dọn ảnh Cloudinary |
| **Models (7)** | `SubtaskRequest`, `Room`, `AppointmentService`, `AppointmentOrder`, `MedicalRecord`, `Service`, `User` | Index `{ roomId, status }`, `{ assignedStaffId, status }`, `{ appointmentServiceId }`, unique `code` (`SUB-XXXXXX`) |
| **Test** | `tests/subtaskRequest.test.js`, `tests/roomAndQueue.test.js` | Phủ đủ Shared Room Queue, phân quyền `staffIds`, Atomic Claim Race, `MSG26`, `BR-23`, upload Cloudinary |

---

## 2. Chi tiết 9 API — Luồng code & Toàn bộ Case

### 2.1. `POST /api/subtask-requests` — Bác sĩ chính đẩy yêu cầu vào Hàng đợi Phòng (`UC-33`, `Veterinarian`)
- **Body:** `{ appointmentServiceId*, serviceId?, roomId?, taskType* (≤200), instructions? (≤2000) }` *(không truyền `assignedStaffId` — hệ thống luôn tạo `assignedStaffId: null`, `status: 'Pending'`)*.
- **Luồng (`subtaskRequest.service.js:102+`):**
  1. Ca khám chính phải tồn tại (`404`), đúng bác sĩ phụ trách (`403`), đang **`InProgress`** (`409`), bệnh án chưa `Finalized` (`409`).
  2. **Tự động định tuyến phòng (`roomId`):**
     - Nếu truyền `roomId`: kiểm tra phòng tồn tại (`404`), đang `Active` (`400`), khớp vai trò với `serviceId` (nếu có).
     - Nếu không truyền `roomId` nhưng có `serviceId`: ưu tiên tìm phòng `Active` chứa `serviceId` trong `Room.serviceIds` → nếu không thấy dùng `Service.defaultRoomId` → phòng mặc định theo `requiredRole` (`Paraclinical Room` / `Grooming Room`).
  3. Sinh mã **`SUB-XXXXXX`** (`BR-24`, retry 5 lần) → lưu `SubtaskRequest` với `roomId`, `assignedStaffId: null`, `status: 'Pending'` → trả **`201`**.

### 2.2. `GET /room-queue` & `GET /my-queue` — Xem hàng đợi chung của Phòng & Việc của tôi (`Veterinarian`, `Groomer`)
- **`GET /room-queue?roomId=&search=&scope=room|myAssigned|all&status=`:**
  - Nếu truyền `roomId`: kiểm tra `canStaffAccessRoom(room, currentUser)` — nhân sự không nằm trong `room.staffIds` (khi phòng có chỉ định nhân sự riêng) hoặc sai `allowedRole` bị chặn **`403`**!
  - Nếu không truyền `roomId`: tự lọc chỉ các phòng `Active` mà nhân sự hiện tại có quyền truy cập.
- **`GET /my-queue?status=&roomId=&search=&scope=myAssigned|room|all`:**
  - Mặc định (`scope=myAssigned`) trả các Sub-task mà nhân sự đã `claim` (`assignedStaffId = req.user.id`); hỗ trợ `scope=room` / `scope=all` để FE gộp tab dễ dàng.
  - Sắp xếp FIFO (`createdAt: 1`) cho `Pending`/`InProgress` và mới nhất trước (`completedAt: -1`) cho `Completed`.

### 2.3. `GET /service/:appointmentServiceId` & `GET /:id` — Tra cứu kết quả (5 roles)
- Chống IDOR `BR-23`: `PetOwner` chỉ xem được Sub-task thuộc thú cưng của chính mình (`403` nếu khác chủ).

### 2.4. `POST /:id/claim` & `PATCH /:id/start` — Nhận việc nguyên tử chống Race Condition (`Veterinarian`, `Groomer`)
- **Kiểm tra quyền phòng:** Nhân sự phải có quyền truy cập phòng chứa Sub-task (`canStaffAccessRoom` → sai vai trò hoặc ngoài `room.staffIds` trả **`403`**).
- **Nhận việc nguyên tử (Atomic Claim):**
  ```js
  SubtaskRequest.findOneAndUpdate(
    { _id: id, status: 'Pending', assignedStaffId: null },
    { $set: { status: 'InProgress', assignedStaffId: staffId, claimedAt: new Date() } },
    { returnDocument: 'after' }
  )
  ```
  - Nếu 2 kỹ thuật viên/bác sĩ bấm **Nhận việc** cùng 1 mili-giây: MongoDB chỉ khớp đúng 1 người (`200`), người thứ 2 nhận `null` và bị đẩy ra **`409 Conflict`** (*"Yêu cầu này đã được nhân sự khác nhận hoặc không còn ở trạng thái chờ"*).
- `PATCH /:id/start`: giữ tương thích ngược với client cũ, tự động gọi logic `claim` nếu Sub-task đang `Pending` chưa gán.

### 2.5. `PATCH /:id/complete` — Chỉ người đã Claim mới được trả kết quả (`UC-34`, `Vet`/`Groomer`)
- Middleware `uploadSubtaskResultPhoto` nhận `resultImage` (≤ 5MB) hoặc JSON chỉ có `resultText`; validator chặn tự truyền `resultImageUrl` (`400`) và bắt buộc có ít nhất `resultText` hoặc `resultImage`.
- **Kiểm tra quyền:** Chưa được claim (`assignedStaffId: null`) → **`409`**; không phải người đã claim → **`403`**; đã `Completed` → **`409`**.
- Upload ảnh lên Cloudinary `subtask-results/<id>` (lỗi → **`502`**).
- Cập nhật nguyên tử sang `Completed` + `completedAt`. Nếu ghi DB lỗi → **gọi `deleteCloudinaryImage` dọn sạch ảnh mồ côi** → trả **`200`**.

### 2.6. `DELETE /api/subtask-requests/:id` — Bác sĩ đã tạo hủy Sub-task còn `Pending` (`Veterinarian`)
- Chỉ đúng bác sĩ tạo (`requestedById === req.user.id`, `403`) và còn `Pending` (`409` nếu đã được claim `InProgress`/`Completed`) → xóa nguyên tử (`findOneAndDelete`) giúp tránh kẹt `MSG26` → **`200`**.

---

## 3. Bảng tổng hợp Case (Tốt → Fail)

| Endpoint | Case | HTTP | Message / Kết quả | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `POST /` | Tạo thành công vào hàng đợi phòng (`SUB-XXXXXX`) | **`201`** | `{ message, data }` (`status: 'Pending', assignedStaffId: null`) | `subtaskRequest.controller.js` |
| 8 API còn lại | Thành công | **`200`** | `{ message, data? }` | `subtaskRequest.controller.js` |
| `POST /`, `PATCH complete` | Trường lạ (`status`, `resultImageUrl`...) / thiếu `taskType` / cả `resultText` & `resultImage` trống / phòng `Inactive` / dịch vụ `Inactive` | **`400`** | `{ message, errors }` | `subtaskRequest.validator.js`, `subtaskRequest.service.js` |
| `POST`, `GET`, `claim`, `complete`, `DELETE` | Không phải BS phụ trách / ngoài `room.staffIds` hoặc sai `allowedRole` / không phải người đã claim / `PetOwner` xem pet khác (`BR-23`) | **`403`** | Chi tiết quyền bị chặn | `subtaskRequest.service.js` |
| Các API `/:id`, `/service/:id` | Không thấy ca khám / phòng / dịch vụ / subtask | **`404`** | Lỗi tương ứng | `subtaskRequest.service.js` |
| `POST`, `claim`, `complete`, `DELETE` | Ca khám không `InProgress` / bệnh án `Finalized` / **tranh chấp claim đúp** / chưa claim mà complete / đã `Completed` | **`409`** | Chi tiết xung đột | `subtaskRequest.service.js` |
| `PATCH /:id/complete` | Lỗi upload Cloudinary | **`502`** | `'Không thể tải ảnh kết quả lên, vui lòng thử lại sau'` | `subtaskRequest.service.js` |

---

## 4. Câu hỏi hội đồng hay xoáy (Defense Q&A)

1. **Tại sao chuyển Sub-task từ "chọn đích danh 1 bác sĩ" sang "Hàng đợi chung của Phòng (Shared Room Queue)"?**
   - **Trả lời:** Thực tế phòng khám có nhiều nhân sự luân phiên tại phòng Xét nghiệm/Siêu âm/Spa. Bác sĩ khám chính không cần biết chính xác ai đang rảnh ở phòng X-Quang; chỉ cần đẩy Sub-task vào phòng, ai rảnh trong phòng đó bấm **Claim** nhận làm ngay, giảm thời gian chờ. *(Dịch vụ Spa chính đặt lịch vẫn giữ luồng gán nhân sự trực tiếp cũ).*
2. **Nếu 2 bác sĩ cận lâm sàng cùng bấm "Nhận việc" (`POST /:id/claim`) cùng 1 lúc thì xử lý tranh chấp thế nào?**
   - **Trả lời:** Dùng 1 câu lệnh nguyên tử `SubtaskRequest.findOneAndUpdate({ _id, status: 'Pending', assignedStaffId: null }, { $set: { status: 'InProgress', assignedStaffId, claimedAt } })`. MongoDB khóa cấp document nên chỉ người nhanh hơn nhận được bản ghi (`200`), người còn lại nhận `null` và hệ thống trả **`409 Conflict`**.
3. **Tại sao `subtaskRequest.validator.js` từ chối nếu client gửi `resultImageUrl` trong JSON body?**
   - **Trả lời:** Bắt buộc ảnh kết quả cận lâm sàng đi qua `multer` upload lên Cloudinary do BE kiểm soát, chống chèn link độc hại hoặc giả mạo URL bên ngoài.
