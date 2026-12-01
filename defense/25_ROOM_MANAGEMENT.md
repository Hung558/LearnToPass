# 25 — Quản Lý Phòng Chuyên Dụng & Định Tuyến Hàng Đợi Chung (`/api/rooms`)

> **Tóm tắt nói trong 20 giây:** Quản lý các phòng chuyên dụng phục vụ **Shared Room Queue của Sub-task** (`SubtaskRequest`). Đã bỏ field cứng `roomType`, thay bằng 2 mảng quan hệ nhiều-nhiều **`staffIds`** (phân quyền nhân sự được thấy & nhận việc của phòng) và **`serviceIds`** (tự động định tuyến Sub-task theo dịch vụ). Khi server khởi động tự đảm bảo 2 phòng mặc định (`Grooming Room`, `Paraclinical Room`). Admin được tạo/sửa/bật-tắt phòng (chặn tắt sang `Inactive` bằng **`409`** nếu phòng còn Sub-task `Pending`/`InProgress`).

---

## 1. Mở nhanh code trong VS Code (Code Map)

| Tầng | File | Chức năng |
| :--- | :--- | :--- |
| **Route** | `src/routes/room.routes.js` (`L1-26`) | `protect` toàn bộ; `GET /`, `GET /:id` cho 4 vai trò nội bộ; `POST /`, `PATCH /:id`, `PATCH /:id/status` chỉ `Admin` |
| **Validator** | `src/validators/room.validator.js` (`L1-200+`) | Validate `name`, `allowedRole` (`Groomer\|Veterinarian\|null`), mảng `staffIds`, mảng `serviceIds`, `status`, filter query |
| **Controller** | `src/controllers/room.controller.js` (`L1-114`) | 5 handler (`listRooms`, `getRoomById`, `createRoom`, `updateRoom`, `updateRoomStatus`) |
| **Service** | `src/services/room.service.js` | `ensureDefaultRooms()`, `validateRoomReferences()` (chống trộn lẫn role Vet/Groomer), `canStaffAccessRoom()`, CRUD & chặn tắt phòng đang có việc |
| **Model** | `src/models/Room.js` (`L1-43`) | Collection `rooms`, unique `code` (`RM-XXXXXX`), unique `name`, `allowedRole`, `staffIds[]`, `serviceIds[]`, `status` |
| **Bootstrap** | `server.js` (`L50, L76-82`) | Mount `/api/rooms` và gọi `ensureDefaultRooms()` ngay sau `connectDB()` |
| **Test** | `tests/roomAndQueue.test.js` | Test tạo phòng mở rộng, chặn trộn role, phân quyền `staffIds`, định tuyến `serviceIds`, chặn `409` khi còn việc |

---

## 2. Chi tiết 5 API & Quy tắc mở rộng phòng

### 2.1. `GET /api/rooms` & `GET /api/rooms/:id` — Xem danh sách & chi tiết phòng
- **Quyền:** `Admin`, `Receptionist`, `Veterinarian`, `Groomer` (`PetOwner` bị **`403`**) — `room.routes.js:10-19`.
- **Query (`GET /`):** `status?` (`Active|Inactive`), `allowedRole?` (`Groomer|Veterinarian`), `staffId?`, `serviceId?`, `search?`.
- **Response (`200`):** Trả về `{ message, data }` với `staffIds` và `serviceIds` đã được `.populate()` đầy đủ (`code`, `fullName`, `role`, `name`, `category`, `requiredRole`).

### 2.2. `POST /api/rooms` & `PATCH /api/rooms/:id` — Admin tạo & cập nhật phòng
- **Quyền:** Chỉ `Admin` — `room.routes.js:22-23`.
- **Body:** `{ name* (2–100), staffIds?: ObjectId[], serviceIds?: ObjectId[], allowedRole?: 'Groomer' | 'Veterinarian' | null, status?: 'Active' | 'Inactive' }`.
- **Kiểm tra chéo chặt chẽ (`validateRoomReferences` trong `room.service.js`):**
  1. Tự loại trùng ID trong `staffIds` / `serviceIds`.
  2. Mọi `staffId` phải tồn tại (`404`), có vai trò `Veterinarian | Groomer` và đang `Active` (`400`).
  3. Mọi `serviceId` phải tồn tại (`404`) và đang `Active` (`400`).
  4. **Chống trộn vai trò (`400`):** Không cho gán lẫn nhân sự `Veterinarian` với dịch vụ `Groomer` (hoặc ngược lại) trong cùng 1 phòng; nếu không truyền `allowedRole`, hệ thống tự suy luận từ `staffIds` / `serviceIds`.
  5. Sinh mã `RM-XXXXXX` (`BR-24`, retry 5 lần). Bắt Mongo `11000` trùng tên phòng → **`409`**.

### 2.3. `PATCH /api/rooms/:id/status` — Bật / Tắt phòng (`Active` ↔ `Inactive`)
- **Quyền:** Chỉ `Admin` — `room.routes.js:24`.
- **Body:** `{ status*: 'Active' | 'Inactive' }`.
- **Chốt chặn an toàn (`409`):** Khi chuyển sang `Inactive`, hệ thống kiểm tra `SubtaskRequest.exists({ roomId, status: { $in: ['Pending', 'InProgress'] } })`; nếu còn ít nhất 1 Sub-task đang chờ hoặc đang làm → chặn **`409`** để không làm kẹt hàng đợi phòng.

### 2.4. Quy tắc 2 phòng mặc định & phân quyền mở rộng
- **2 phòng mặc định (`ensureDefaultRooms`):** `Grooming Room` (`allowedRole: 'Groomer'`) và `Paraclinical Room` (`allowedRole: 'Veterinarian'`). Nếu phòng khám muốn mở rộng sang các phòng chuyên biệt (vd: *Phòng Siêu âm*, *Phòng X-Quang*, *Phòng Cắt tỉa VIP*) và không dùng 2 phòng mặc định nữa thì chỉ cần chuyển 2 phòng mặc định sang `Inactive` (không xóa cứng).
- **Quy tắc phân quyền `canStaffAccessRoom(room, staff)`:**
  - Nếu `room.staffIds.length > 0`: **chỉ** nhân sự nằm trong `room.staffIds` mới được xem `GET /api/subtask-requests/room-queue` và nhận việc (`POST /:id/claim`) của phòng đó (nhân sự khác cùng role vẫn bị **`403`**).
  - Nếu `room.staffIds` rỗng `[]`: mở cho toàn bộ nhân sự khớp `room.allowedRole` (hoặc cả `Veterinarian`/`Groomer` nếu `allowedRole === null`).
- **Quy tắc tự định tuyến dịch vụ:** Khi Bác sĩ tạo Sub-task có `serviceId` (không cần truyền `roomId`), hệ thống ưu tiên tìm phòng `Active` chứa `serviceId` trong `Room.serviceIds` → nếu không có mới dùng `Service.defaultRoomId` → phòng mặc định theo `requiredRole`.

---

## 3. Bảng tổng hợp Case (Tốt → Fail)

| Endpoint | Case | HTTP | Message / Kết quả | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `GET /`, `GET /:id` | Nhân sự nội bộ xem thành công | **`200`** | `{ message, data }` (đã populate `staffIds`, `serviceIds`) | `room.controller.js:27, 43` |
| `POST /` | Admin tạo phòng thành công | **`201`** | `{ message, data: room }` (`code: 'RM-XXXXXX'`) | `room.controller.js:59` |
| `PATCH /:id`, `PATCH /:id/status` | Admin cập nhật / bật-tắt thành công | **`200`** | `{ message, data: room }` | `room.controller.js:79, 99` |
| Mọi API | Thiếu token / `PetOwner` gọi / Non-Admin gọi ghi | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` | `room.routes.js:7-24` |
| Mọi API | ID sai, tên rỗng, sai enum, trộn lẫn `Veterinarian` & `Groomer` trong `staffIds`/`serviceIds`, nhân sự/dịch vụ `Inactive` | **`400`** | `{ message, errors }` | `room.validator.js`, `room.service.js` |
| `GET/PATCH /:id`, `POST /` | Không thấy phòng hoặc có `staffId`/`serviceId` không tồn tại | **`404`** | Lỗi tương ứng | `room.service.js` |
| `POST /`, `PATCH /:id` | Trùng tên phòng (`11000`) | **`409`** | `'Tên phòng đã tồn tại'` | `room.service.js` |
| `PATCH /:id/status` | Tắt sang `Inactive` khi phòng còn Sub-task `Pending`/`InProgress` | **`409`** | `'Không thể vô hiệu hóa phòng khi vẫn còn yêu cầu đang chờ hoặc đang thực hiện'` | `room.service.js` |

---

## 4. Câu hỏi hội đồng hay xoáy (Defense Q&A)

1. **Tại sao lưu mảng `staffIds` và `serviceIds` trên bảng `Room` thay vì thêm `roomId` trên `User` và `Service`?**
   - **Trả lời:** Trong phòng khám thú y, 1 bác sĩ hoặc 1 dịch vụ có thể linh hoạt phụ trách nhiều phòng (quan hệ N-N), và khi Admin cấu hình 1 phòng mới chỉ cần 1 request `POST/PATCH /api/rooms` duy nhất thay vì phải sửa hàng loạt bản ghi `User` và `Service`. Đồng thời MongoDB hỗ trợ Multikey Index `{ staffIds: 1, status: 1 }` và `{ serviceIds: 1, status: 1 }` (`Room.js:38-39`) nên tra cứu rất nhanh.
2. **Tại sao phải kiểm tra chéo không cho trộn `Veterinarian` và `Groomer` trong cùng 1 phòng?**
   - **Trả lời:** Để đảm bảo tính nhất quán nghiệp vụ: phòng Cận lâm sàng chỉ có Bác sĩ & dịch vụ y tế, phòng Spa chỉ có Groomer & dịch vụ làm đẹp, tránh trường hợp Sub-task xét nghiệm rơi vào phòng mà chỉ có Groomer phụ trách khiến không ai nhận được việc.
3. **Nếu phòng khám có 2 phòng X-Quang & Siêu âm riêng, làm sao Bác sĩ phòng A không nhận nhầm việc của phòng B?**
   - **Trả lời:** Admin gán danh sách `staffIds` riêng cho từng phòng. Hàm `canStaffAccessRoom` trong `room.service.js` kiểm tra chặt `staffIds`: nhân sự không thuộc `staffIds` của phòng gọi `room-queue` hay `claim` sẽ bị chặn **`403`**.
