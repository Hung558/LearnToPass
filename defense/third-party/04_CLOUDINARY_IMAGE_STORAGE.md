# 04 — Dịch Vụ Lưu Trữ Ảnh Đám Mây: Cloudinary CDN & Multer RAM Stream (5 Luồng Upload)

> **Tóm tắt nói trong 20 giây:** Toàn bộ ảnh trong VCMOS đều được lưu trữ trên **Cloudinary CDN** (luôn bật `secure: true` trả HTTPS URL). Mọi luồng upload đều đặt **SAU `protect` / `authorize`** để chặn người lạ đẩy file, dùng **`multer.memoryStorage()`** giữ file dạng `Buffer` trong RAM rồi stream trực tiếp bằng `cloudinary.uploader.upload_stream` (không ghi file tạm ra ổ đĩa server). Hệ thống có 5 luồng upload với giới hạn kích thước `<= 5MB/ảnh`, kiểm tra MIME hoặc **Magic Bytes**, chặn tự chèn URL ngoài tùy ý và có cơ chế dọn ảnh mồ côi khi ghi DB thất bại.

---

## 1. Cấu hình Khởi động Fail-Fast (`src/config/cloudinary.js`)

- **Nạp ngay đầu `server.js:3`:** `require('./src/config/cloudinary')`.
- **Fail-fast (`cloudinary.js:6-8`):** Kiểm tra 3 biến `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`. Thiếu 1 trong 3 → ném `Error` dừng server ngay lúc khởi động (tránh server chạy rồi mới chết khi khách upload ảnh).
- **HTTPS bắt buộc (`cloudinary.js:14`):** `secure: true` đảm bảo mọi `result.secure_url` trả về đều dùng `https://`.

---

## 2. Bản đồ chi tiết 5 Luồng Upload Ảnh trong Toàn Hệ Thống

| # | Luồng nghiệp vụ | Route & Middleware (`file:line`) | Field & Giới hạn | Kiểm tra loại file | Thư mục trên Cloudinary | Chiến lược Dọn ảnh mồ côi (Cleanup) |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Ảnh đại diện Thú cưng** (`Pet`) | `POST /api/pets`, `PATCH /api/pets/:petId` · `pet.routes.js:13-37` (`uploadPhoto` — Multer riêng) | `photo` (1 ảnh, ≤ 5MB); chấp nhận cả JSON 0 ảnh | **Kiểm tra Magic Bytes** trong `pet.validator.js` (không tin header `mimetype` client) | `pets` (`pet.service.js:38`) | **Có đầy đủ (`removePhoto`, `L55-70`):** tách `publicId` bằng regex → `cloudinary.uploader.destroy` nếu `Pet.create` lỗi hoặc khi cập nhật ảnh mới (xóa ảnh cũ). |
| **2** | **Ảnh Trước / Sau Grooming** | `POST /api/appointment-services/:id/grooming-note` · `upload.middleware.js:30-33, 85-89` (`uploadGroomingNotePhotos`) | `beforePhoto` (≤1), `afterPhoto` (≤1), mỗi ảnh ≤ 5MB; chấp nhận cả JSON 0 ảnh | MIME `image/jpeg`, `image/png`, `image/webp` | `grooming-notes/<appointmentServiceId>` (`appointmentService.service.js:650, 696`) | **Có đầy đủ (`deleteCloudinaryImages`, `L663-666`):** upload song song bằng `Promise.allSettled`; nếu 1 ảnh lỗi hoặc atomic DB (`groomingNote: null`) fail → xóa sạch các ảnh đã đẩy. |
| **3** | **Ảnh Kết quả Cận lâm sàng** (`Subtask`) | `PATCH /api/subtask-requests/:id/complete` · `upload.middleware.js:35, 95-99` (`uploadSubtaskResultPhoto`) | `resultImage` (≤1 ảnh, ≤ 5MB); chấp nhận cả JSON chỉ có `resultText` | MIME `image/jpeg`, `image/png`, `image/webp` + **validator cấm tự truyền `resultImageUrl` trong body** | `subtask-results/<subtaskId>` (`subtaskRequest.service.js:14, 61-68`) | **Có đầy đủ (`deleteCloudinaryImage`, `L70-77`):** nếu DB lỗi hoặc subtask đã bị hoàn tất trước đó → gọi `cloudinary.uploader.destroy` dọn ảnh vừa đẩy. |
| **4** | **Bài viết Cộng đồng & Chia sẻ Hành trình** (`CommunityPost`) | `POST/PUT /api/community-posts` (`uploadCommunityPostPhotos`: **ép multipart, JSON bị `415`**) & `POST /timeline-share` (`uploadTimelineSharePhotos`: nhận cả JSON lẫn multipart) · `upload.middleware.js:38-43, 101-135` | `image` (≤1) + `timelineImages` (≤10 ảnh), mỗi ảnh ≤ 5MB | MIME `image/jpeg`, `image/png`, `image/webp` + **cấm truyền URL ảnh ngoài tự gõ** (`communityPost.service.js:77-96`, chỉ cho giữ URL cũ của chính bài đó khi update) | `vcmos/community-posts` (`communityPost.service.js:11, 25-37`) | Chỉ upload những ảnh thực sự được tham chiếu trong `image` / `timelineItems[].imageIndex`. *(Lưu ý trung thực: chưa có `destroy` ngược nếu `CommunityPost.create` lỗi ngay sau bước upload).* |
| **5** | **Ảnh Đánh giá Sức khỏe AI** (`AiAssessment`) | `POST /api/ai-assessments` · `upload.middleware.js:46-55, 137-162` (`uploadAiAssessmentPhotos`) | `photos` hoặc `photo` (tổng ≤ 3 ảnh, ≤ 5MB/ảnh); nhận cả JSON 0 ảnh | MIME `image/jpeg`, `image/png` **KÈM Magic Bytes JPG/PNG** trong `aiAssessment.validator.js:18-26, 137` (`MSG35`) | `vcmos/ai-assessments` (`aiAssessment.service.js:14, 51-65`) | **Gọi AI thành công TRƯỚC trên RAM Buffer, SAU đó mới upload Cloudinary (`L212-223`)** → nếu AI lỗi `503`/`504` sẽ không đẩy ảnh rác lên Cloudinary. *(Lưu ý: nếu `AiAssessment.create` lỗi ngay sau `L222` thì chưa có `destroy` ngược).* |

---

## 3. Chi tiết Xử lý Lỗi Upload & Bảng Toàn Bộ Case (Tốt → Fail)

Mọi middleware trong `src/middlewares/upload.middleware.js:60-77` và `src/routes/pet.routes.js:23-37` đều bọc callback của Multer để dịch mã lỗi Multer sang JSON chuẩn `{ message }` thay vì để Express ném `500`:

| Nhóm lỗi | Kịch bản cụ thể | HTTP | Response / Message thực tế | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| **Thành công** | Upload ảnh + tạo/cập nhật bản ghi thành công | **`201`** / **`200`** | Trả kèm `photoUrl` / `imageUrl` / `imageUrls` / `resultImageUrl` dạng `https://res.cloudinary.com/...` | 5 services tương ứng |
| **Thiếu quyền** | Chưa đăng nhập hoặc sai `role` cố upload file | **`401`** / **`403`** | Bị chặn ngay trước Multer vì `protect` + `authorize` luôn đứng trước middleware upload | Tất cả route files |
| **Sai Content-Type** | Gọi `POST/PUT /api/community-posts` bằng `application/json` | **`415`** | `'Chỉ chấp nhận multipart/form-data'` | `upload.middleware.js:116-118` |
| **Quá dung lượng** | Bất kỳ ảnh nào `> 5MB` (`LIMIT_FILE_SIZE`) | **`400`** | `'Mỗi ảnh tối đa 5MB'` / `'Ảnh không được vượt quá 5MB.'` | `upload.middleware.js:66`, `pet.routes.js:29` |
| **Quá số lượng** | Quá số ảnh cho phép (`LIMIT_FILE_COUNT`) hoặc AI tổng `photos + photo > 3` | **`400`** | `'Chỉ được tải lên tối đa ... ảnh'` / `'Chỉ được tải lên tối đa 3 ảnh (MSG35)'` | `upload.middleware.js:68, 155-158` |
| **Sai tên trường** | Gửi sai tên field file (`LIMIT_UNEXPECTED_FILE`) | **`400`** | `'Chỉ nhận ảnh qua trường ...'` / `'Tệp ảnh phải được gửi với tên trường "photo".'` | `upload.middleware.js:67,87,97,103,139`, `pet.routes.js:30` |
| **Sai định dạng / Giả mạo đuôi file** | File không phải JPG/PNG/WebP hoặc đổi tên file `.exe`/`.txt` thành `.jpg` (sai Magic Bytes) | **`400`** | `'Ảnh phải có định dạng JPEG, PNG hoặc WebP'` / `'Chỉ chấp nhận ảnh định dạng JPG hoặc PNG (MSG35)'` | `upload.middleware.js:8-11,50`, `pet.validator.js`, `aiAssessment.validator.js:137` |
| **Giả mạo URL ngoài** | Truyền `resultImageUrl` ở Subtask hoặc truyền URL lạ ở CommunityPost | **`400`** | `'Không được truyền trực tiếp...'` / `'Chỉ có thể giữ lại ảnh đang có của bài viết, ảnh mới phải được tải lên'` | `subtaskRequest.validator.js`, `communityPost.service.js:85-96` |
| **Xung đột sau upload** | Tạo Grooming Note đúp / Subtask đã `Completed` | **`409`** | Đã tự gọi `cloudinary.uploader.destroy` dọn ảnh vừa đẩy rồi trả `409` | `appointmentService.service.js:732-735`, `subtaskRequest.service.js` |
| **Lỗi Cloudinary** | Cloudinary mất kết nối / sai key / quá hạn mức API | **`502`** | `'Không thể tải ảnh lên, vui lòng thử lại sau'` / `'Không thể tải ảnh đánh giá AI lên hệ thống...'` | `appointmentService.service.js:707`, `communityPost.service.js:31`, `aiAssessment.service.js:58`, `subtaskRequest.service.js` |
| **Thiếu `.env` lúc bật server** | Thiếu `CLOUDINARY_CLOUD_NAME / API_KEY / API_SECRET` | *(crash)* | `Error('Missing Cloudinary credentials...')` | `src/config/cloudinary.js:6-8` |

---

## 4. Câu hỏi hội đồng hay xoáy về Cloudinary & Upload (Defense Q&A)

1. **Tại sao nhóm dùng `multer.memoryStorage()` stream thẳng `Buffer` lên Cloudinary thay vì dùng `diskStorage()` lưu ra thư mục `uploads/` trên server?**
   - **Trả lời:** Ba lý do thực tế: (1) Các nền tảng cloud miễn phí/container (Render, Railway, Docker) có ổ đĩa tạm (ephemeral filesystem) sẽ xóa sạch file sau mỗi lần redeploy; (2) Không phải quản lý dọn file rác trên ổ đĩa server; (3) Ảnh `<= 5MB` nằm sẵn trong RAM nên ở luồng AI Assessment có thể chuyển `base64` gửi thẳng cho Gemini/Groq mà không phải đọc lại từ đĩa.
2. **Nếu kẻ xấu đổi tên một file `.exe` hoặc `.html` thành `meo.jpg` rồi gửi kèm `Content-Type: image/jpeg` thì hệ thống có chặn được không?**
   - **Trả lời:** Với 2 luồng quan trọng dành cho `PetOwner` (`Pet` và `AI Assessment`), ngoài việc kiểm tra MIME type của Multer, validator còn đọc trực tiếp **Magic Bytes** (header nhị phân đầu buffer: `FF D8 FF` cho JPEG, `89 50 4E 47 0D 0A 1A 0A` cho PNG) ở `pet.validator.js` và `aiAssessment.validator.js:18-26`, nên đổi đuôi file hay giả header vẫn bị chặn **`400`** ngay trước khi chạm tới AI hay Cloudinary.
3. **Tại sao middleware `upload*` luôn được gắn SAU `protect` và `authorize` trong file routes?**
   - **Trả lời:** Nếu đặt Multer trước `protect`, kẻ tấn công chưa đăng nhập có thể spam gửi file 5MB liên tục làm tràn RAM server (DoS) trước khi bị từ chối `401`. Đặt `protect` + `authorize` trước đảm bảo chỉ tài khoản hợp lệ đúng vai trò mới được nạp file vào RAM.
4. **Nếu 1 request Grooming gửi 2 ảnh (`beforePhoto`, `afterPhoto`), ảnh 1 lên Cloudinary thành công nhưng ảnh 2 bị lỗi mạng thì ảnh 1 có trở thành rác vĩnh viễn không?**
   - **Trả lời:** Không. `appointmentService.service.js:697-708` dùng `Promise.allSettled`, gom `public_id` của ảnh đã lên thành công, và khi phát hiện bất kỳ ảnh nào bị `rejected` (hoặc bước ghi MongoDB sau đó lỗi/trả `null`), lập tức gọi `deleteCloudinaryImages(uploadedPublicIds)` để xóa ngược sạch sẽ rồi trả **`502`** (hoặc **`409`**).
