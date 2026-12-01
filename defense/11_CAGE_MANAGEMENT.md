# 11 — Quản Lý Chuồng Nuôi, Sơ Đồ Lưới 2 Khu, Xóa Mềm & Quy Tắc `BR-11` (`/api/cages`)

> **Tóm tắt nói trong 20 giây:** Quản lý danh mục chuồng (`S | M | L | XL`, 2 khu `Holding | InpatientWard`, cờ cách ly `isIsolated`, tọa độ lưới `gridRow`/`gridCol`, xóa mềm `status: 'Deleted'`). Tất cả nhân sự nội bộ được xem danh sách & **Sơ đồ lưới trực quan (`GET /api/cages/layout`)**; chỉ `Admin` được tạo/sửa/xóa mềm. Khóa sửa thủ công `status` (`Available/Occupied` chỉ do hệ thống tự đổi khi gán/trả chuồng), chặn sửa cấu trúc khi đang `Occupied` (`409`), và dùng chung `canCageAccommodatePet` (`BR-11`) cho Check-in, Walk-in, Phân chuồng.

---

## 1. Mở nhanh code trong VS Code (Code Map)

| Tầng | File | Chức năng |
| :--- | :--- | :--- |
| **Route** | `src/routes/cage.routes.js` (`L1-31`) | `protect` toàn bộ; `GET /`, `GET /layout`, `GET /:id` cho 4 vai trò nội bộ; `POST /`, `PATCH /:id`, `DELETE /:id` chỉ `Admin` |
| **Validator** | `src/validators/cage.validator.js` | Validate `label`, `size`, `zone`, `gridRow`, `gridCol`, `maxWeightKg`, `isIsolated`; **chặn sửa thủ công `status` (`400`)** |
| **Controller** | `src/controllers/cage.controller.js` | 6 handler (`getCages`, `getCageLayout`, `getCageById`, `createCage`, `updateCage`, `deleteCage`) |
| **Service** | `src/services/cage.service.js` | CRUD, `getCageLayout` (gom 2 khu `holding`/`inpatient` × `normal`/`isolated` + `activeAssignment`), soft delete, quy tắc `BR-11` |
| **Model** | `src/models/Cage.js` | Partial Unique Index cho `label` và `(zone, isIsolated, gridRow, gridCol)` chỉ áp dụng khi `status ∈ ['Available', 'Occupied']`; `deletedAt` |
| **Test** | `tests/cage.test.js`, `tests/services/cage.service.test.js` | Phủ đủ sơ đồ lưới, khóa `status`, xóa mềm & tái sử dụng nhãn/tọa độ, `BR-11` |

---

## 2. Chi tiết 6 API & Quy tắc Nghiệp vụ

### 2.1. `GET /api/cages` & `GET /api/cages/:id` — Danh sách & Chi tiết
- **Quyền:** `Admin`, `Receptionist`, `Veterinarian`, `Groomer` (`PetOwner` bị **`403`**) — `cage.routes.js:11-25`.
- **Mặc định ẩn chuồng đã xóa mềm (`status: 'Deleted'`)** khỏi danh sách, chi tiết và báo cáo.
- **Query (`GET /`):** `status?` (`Available|Occupied`), `size?` (`S|M|L|XL`), `zone?` (`Holding|InpatientWard`), `isIsolated?`, `page?`, `limit?` (`1–100`), `sort?`.

### 2.2. `GET /api/cages/layout` — Sơ đồ lưới chuồng 2 khu trực quan (`SCR-19`)
- **Quyền:** `Admin`, `Receptionist`, `Veterinarian`, `Groomer` — `cage.routes.js:16-20`.
- **Response (`200`):** `{ success: true, data: { totalCages, zones: { holding, inpatient }, cages } }`:
  - Mỗi khu (`holding`, `inpatient`) trả `{ maxRow, maxCol, cages, normal: { maxRow, maxCol, cages }, isolated: { maxRow, maxCol, cages } }`.
  - Mọi chuồng đang `Occupied` được gắn sẵn **`activeAssignment: { assignmentId, orderId, orderCode, assignedAt, pet }`** bằng truy vấn batch `$in` (không N+1) để hiển thị ngay thú cưng đang ở từng ô lưới.

### 2.3. `POST /api/cages` & `PATCH /api/cages/:id` — Admin tạo & sửa cấu trúc/tọa độ chuồng
- **Quyền:** Chỉ `Admin` — `cage.routes.js:27-28`.
- **Body (`POST`):** `{ label*, size*, zone?, gridRow?, gridCol?, maxWeightKg?, isIsolated? }`.
  - **Khóa trạng thái thủ công:** `createCage` luôn tự set `status: 'Available'`; nếu client cố gửi `status` khác `'Available'` ở `POST` hoặc gửi bất kỳ `status` nào ở `PATCH` → chặn ngay **`400`** (trạng thái `Available ↔ Occupied` chỉ thay đổi bởi luồng `CageAssignment` / `InpatientRecord`).
- **Chặn sửa khi đang có thú cưng (`PATCH /:id`):** Nếu chuồng đang `Occupied` mà sửa cấu trúc (`size`, `zone`, `isIsolated`, `maxWeightKg`) hoặc tọa độ (`gridRow`, `gridCol`) → chặn **`409`**.
- **Chống trùng nhãn & tọa độ (`409`):** Partial Unique Index trên `label` và `(zone, isIsolated, gridRow, gridCol)` chỉ tính chuồng đang hoạt động (`Available`/`Occupied`), bắt Mongo `11000` → **`409`**.

### 2.4. `DELETE /api/cages/:id` — Xóa mềm chuồng (`BR-22`)
- **Quyền:** Chỉ `Admin` — `cage.routes.js:29`.
- **Chốt chặn (`409`):** Không cho xóa nếu chuồng đang `Occupied`, còn `CageAssignment` mở (`releasedAt: null`), hoặc còn `InpatientRecord` đang `Admitted`.
- **Luồng an toàn:**
  1. Cập nhật `status = 'Deleted'`, `deletedAt = now` (bảo toàn 100% lịch sử `CageAssignment` và `InpatientRecord` theo `BR-22`).
  2. Tự động gỡ `reservedCageId: null` khỏi các `AppointmentOrder` còn ở trạng thái `Booked` từng giữ chỗ chuồng này.
  3. Vì Unique Index là Partial (`status ∈ ['Available', 'Occupied']`), **nhãn chuồng (`label`) và tọa độ `(gridRow, gridCol)` được nhả ra để Admin tái sử dụng tạo chuồng mới** mà không dính lỗi `11000`.

### 2.5. Logic nghiệp vụ `BR-11` dùng chung (`cage.service.js`)
- **Bảng tải trọng mặc định:** `S ≤ 5kg`, `M ≤ 15kg`, `L ≤ 30kg`, `XL = Infinity` (ưu tiên `maxWeightKg` nếu chuồng có cấu hình riêng).
- **`getPreferredCageSizeOrder(petWeight)`:** Chọn cỡ nhỏ nhất đủ vừa để không lãng phí chuồng lớn.
- **`canCageAccommodatePet(...)`:** Kiểm tra cách ly **2 chiều** (`requiresIsolation === true` bắt buộc vào `isIsolated === true`; thú thường không vào chuồng cách ly) và kiểm tra `petWeight <= limit`.

---

## 3. Bảng tổng hợp Case (Tốt → Fail)

| Endpoint | Case | HTTP | Message / Kết quả | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `GET /`, `GET /layout`, `GET /:id` | Nhân sự nội bộ xem thành công | **`200`** | `{ success: true, data }` | `cage.controller.js` |
| `POST /`, `PATCH /:id`, `DELETE /:id` | Admin tạo / sửa / xóa mềm thành công | **`201`** / **`200`** | `{ success: true, message, data }` | `cage.controller.js` |
| Mọi API | Thiếu token / `PetOwner` gọi / Non-Admin gọi ghi | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` | `cage.routes.js:8-29` |
| `POST /`, `PATCH /:id` | Sai format / cố gửi `status` thủ công / sai `zone`, `gridRow`, `gridCol`, `maxWeightKg` | **`400`** | `{ success: false, message, errors }` | `cage.validator.js` |
| `GET/PATCH/DELETE /:id` | Không thấy chuồng hoặc chuồng đã `Deleted` | **`404`** | `'Không tìm thấy chuồng'` | `cage.service.js` |
| `POST /`, `PATCH /:id` | Trùng `label` hoặc trùng tọa độ `(zone, isIsolated, gridRow, gridCol)` (`11000`) | **`409`** | `'Nhãn chuồng...'` / `'Vị trí tọa độ...'` | `cage.service.js` |
| `PATCH /:id`, `DELETE /:id` | Sửa cấu trúc/tọa độ hoặc xóa khi chuồng đang `Occupied` / còn lưu giữ mở | **`409`** | Chi tiết xung đột | `cage.service.js` |

---

## 4. Câu hỏi hội đồng hay xoáy (Defense Q&A)

1. **Tại sao Admin xóa chuồng lại dùng xóa mềm (`status: 'Deleted'`) nhưng vẫn tạo lại được chuồng trùng nhãn `H-01` và cùng tọa độ `(1, 1)`?**
   - **Trả lời:** Vì chuồng cũ vẫn được tham chiếu trong lịch sử `CageAssignment` và `InpatientRecord` (`BR-22` không cho xóa mất dữ liệu kiểm toán). Nhờ dùng **Partial Unique Index** với điều kiện `status: { $in: ['Available', 'Occupied'] }` trên `Cage.js`, chuồng đã `Deleted` nằm ngoài phạm vi index nên nhãn và tọa độ lưới lập tức được tái sử dụng mà không bị lỗi `E11000`.
2. **Tại sao lại khóa không cho Admin tự đổi `status` chuồng từ `Available` sang `Occupied` trong `PATCH /api/cages/:id`?**
   - **Trả lời:** Nếu cho đổi tay `status: 'Occupied'` mà không có bản ghi `CageAssignment` đi kèm sẽ gây lệch dữ liệu giữa sơ đồ chuồng và danh sách thú cưng đang lưu giữ (tạo "chuồng ma"). Trạng thái `Available ↔ Occupied` chỉ được đồng bộ tự động bởi hệ thống khi gán/trả chuồng hoặc nhập/xuất viện.
3. **Làm sao hệ thống tránh xếp nhầm chó nặng 20kg vào chuồng cỡ S hoặc xếp thú thường vào chuồng cách ly?**
   - **Trả lời:** Toàn bộ luồng đặt chỗ, check-in, walk-in và phân chuồng đều gọi chung `canCageAccommodatePet` (`cage.service.js`) kiểm tra cả tải trọng theo `BR-11` lẫn sự khớp 2 chiều của cờ `isIsolated`.
