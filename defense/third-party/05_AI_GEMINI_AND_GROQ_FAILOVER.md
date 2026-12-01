# 05 — Dịch Vụ Trí Tuệ Nhân Tạo: Google Gemini & Groq Dual-Provider Failover (`UC-14`, `BR-20`)

> **Tóm tắt nói trong 20 giây:** Trợ lý AI sàng lọc sức khỏe thú cưng (`POST /api/ai-assessments`, chỉ dành riêng cho `PetOwner`, lưu bảng riêng `ai_assessments` tách biệt hoàn toàn với `MedicalRecord` theo `BR-20`) gọi **trực tiếp REST API bằng native `fetch`** với kiến trúc **Đa khóa + Đa nhà cung cấp (Google Gemini ↔ Groq)**. Hệ thống tự gom ngữ cảnh lâm sàng từ **8 collection** của phòng khám, chạy prompt chuẩn **AAHA/AVMA Teletriage**, tự chuyển sang **Vision model** khi có `1–3` ảnh, kiểm soát **ngân sách timeout tổng cứng `<= 30 giây`**, đối chiếu dịch vụ gợi ý với DB thật (chống bịa), gắn mức độ tiếng Việt vào `bookingNoteDraft`, rồi mới đẩy ảnh lên Cloudinary và lưu DB.

---

## 1. Bản đồ Code (Code Map)

| Tầng | File & Dòng code | Chức năng |
| :--- | :--- | :--- |
| **Route** | `src/routes/aiAssessment.routes.js` (`L1-15`) | `protect` + `authorize('PetOwner')` cho cả 3 API; gắn `uploadAiAssessmentPhotos` trên `POST /` |
| **Upload Middleware** | `src/middlewares/upload.middleware.js` (`L46-55, L137-162`) | Nhận `0–3` ảnh JPG/PNG ≤ 5MB (`photos`/`photo`) hoặc JSON `0` ảnh |
| **Validator** | `src/validators/aiAssessment.validator.js` (`L1-227`) | Check Magic Bytes JPG/PNG (`L18-26, L137` — `MSG35`), `description` `10–1000` ký tự, `symptoms` tối đa 20 |
| **Controller** | `src/controllers/aiAssessment.controller.js` (`L1-97`) | `createAiAssessment`, `listAiAssessments`, `getAiAssessmentById` |
| **Service** | `src/services/aiAssessment.service.js` (`L1-331`) | `gatherPetAndClinicContext` (gom 8 bảng song song `L71-180`), gọi AI trước → upload Cloudinary → tạo `AiAssessment` (`L188-250`) |
| **AI Engine** | `src/utils/gemini.js` (`L1-683`) | Đa key (`L50-79`), Prompt AAHA/AVMA (`L119-218`), `extractJsonObject` (`L223-254`), `parseAndNormalizeAiJson` (`L260-376`), `callGeminiGenerateContent` (`L383-451`), `callGroqChatCompletion` (`L456-528`), `buildProviderAttempts` & `analyzePetHealthWithAi` (`L533-666`) |
| **Model** | `src/models/AiAssessment.js` (`L1-87`) | Collection `ai_assessments`; lưu `aiProvider`, `aiModel`, `responseTimeMs`, `disclaimer` (`MSG33`), `bookingNoteDraft` |
| **Test** | `tests/aiAssessment.test.js` | Phủ đủ RBAC 5 role, Magic Bytes, Failover Gemini→Groq, Timeout 504, `BR-20`, mức độ tiếng Việt trong `bookingNoteDraft` |

---

## 2. Kiến Trúc Đa Khóa, Đa Cổng & Ngân Sách Timeout `<= 30s` (`src/utils/gemini.js`)

### 2.1. Thu thập & xoay vòng nhiều API Key (`collectProviderApiKeys`, `L50-79`)
- Hỗ trợ đồng thời **2 kiểu cấu hình trong `.env`**:
  1. Dạng gộp ngăn cách dấu phẩy / xuống dòng: `GEMINI_API_KEY=key1,key2`
  2. Dạng đánh số tuần tự: `GEMINI_API_KEY_1`, `GEMINI_API_KEY_2`, ..., `GROQ_API_KEY_1`, `GROQ_API_KEY_2`...
- Lọc trùng bằng `Set`, bỏ giá trị rỗng, sắp xếp theo chỉ số tăng dần `_1 → _2 → ...`.

### 2.2. Chọn Model & Thứ tự Provider (`buildProviderAttempts`, `L533-563`)
| Nhà cung cấp | Biến override `.env` | Model mặc định | Hỗ trợ ảnh (`hasImages = true`) | Endpoint gọi trực tiếp |
| :--- | :--- | :--- | :--- | :--- |
| **Google Gemini** | `GEMINI_MODEL` | `gemini-3.5-flash-lite` | Có (`inline_data`: `{ mime_type, data: base64 }`) | `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key=...` |
| **Groq (Text)** | `GROQ_MODEL` | `openai/gpt-oss-120b` | Tự chuyển sang Vision model bên dưới khi `files.length > 0` | `POST https://api.groq.com/openai/v1/chat/completions` |
| **Groq (Vision)** | `GROQ_VISION_MODEL` | `qwen/qwen3.8-27b` | Có (`image_url: { url: "data:<mime>;base64,<b64>" }`) | `POST https://api.groq.com/openai/v1/chat/completions` |

- Biến `AI_PRIMARY_PROVIDER` (mặc định `'gemini'`, có thể đặt `'groq'`): quyết định mảng lượt thử là `[...geminiAttempts, ...groqAttempts]` hay `[...groqAttempts, ...geminiAttempts]`.

### 2.3. Công thức Chia Quỹ Thời Gian Cứng `<= 30 giây` (`analyzePetHealthWithAi`, `L569-666`)
```text
deadline = startedAt + 30000ms (AI_TIMEOUT_MS)
Với mỗi attempt i trong danh sách attempts:
  remainingMs = deadline - Date.now()
  Nếu remainingMs <= 0 -> đánh dấu sawTimeout = true -> dừng vòng lặp
  remainingAttempts = attempts.length - i
  Nếu còn lượt dự phòng (remainingAttempts > 1):
    perAttemptTimeoutMs = ceil(remainingMs / min(remainingAttempts, 3))
  Ngược lại (lượt cuối cùng):
    perAttemptTimeoutMs = remainingMs
  Gọi provider kèm AbortController(perAttemptTimeoutMs)
```
- **Tại sao phải chia như vậy?** Nếu có 4 key mà không chia, key #1 bị treo mạng sẽ nuốt trọn 30 giây khiến 3 key dự phòng phía sau không có cơ hội chạy. Chia tối đa 3 phần giúp key #1 chỉ tối đa ~10s; nếu treo sẽ tự hủy bằng `AbortController` và chuyển ngay sang key #2 / Groq trong cùng 1 request!
- **Phân biệt mã lỗi cuối cùng (`L665`):**
  - Nếu **không có key nào** trong `.env` → trả ngay **`503`** (`L580-582`).
  - Nếu thử hết tất cả key/provider đều fail: từng gặp timeout (`sawTimeout === true`) → ném **`504`**, ngược lại (429 hết quota, 401 sai key, 500/503 từ hãng AI, JSON hỏng) → ném **`503`** — cả hai đều trả thông điệp chuẩn **`MSG34`**: `'Dịch vụ AI đang bận. Vui lòng thử lại sau.'`

---

## 3. Ngữ Cảnh Lâm Sàng, Prompt An Toàn & Chống Ảo Giác (Anti-Hallucination)

1. **Bơm ngữ cảnh thật từ 8 Collection (`gatherPetAndClinicContext`, `aiAssessment.service.js:71-180`):**
   - Chạy `Promise.all` đọc: 10 đơn khám gần nhất, 10 bệnh án SOAP + đơn thuốc cũ, 5 đợt nội trú gần nhất, cận lâm sàng (`SubtaskRequest`), 5 ghi chú Grooming, danh mục dịch vụ đang `Active`, số chuồng trống (`status === 'Available'`, loại trừ chuồng `Deleted`) và số Bác sĩ đang `Active`.
   - Tính tuổi thú cưng thân thiện từ `dob` (`computePetAgeText`, `L26-46`: `"Dưới 1 tháng tuổi"`, `"8 tháng tuổi"`, `"2 tuổi 3 tháng"`).
2. **Prompt chuẩn AAHA/AVMA Veterinary Teletriage (`gemini.js:119-218`):**
   - Cấm chẩn đoán khẳng định bệnh, cấm kê thuốc/liều lượng (`BR-20`), bắt buộc trả về JSON đúng cấu trúc.
3. **Bóc & Chuẩn hóa JSON (`extractJsonObject` + `parseAndNormalizeAiJson`, `L223-376`):**
   - `extractJsonObject` xử lý cả JSON trần, block ```` ```json ... ``` ```` hoặc văn bản thừa quanh `{...}`.
   - **Chuẩn hóa `urgency`:** Giữ nguyên enum chuẩn **`Routine` | `Monitor` | `Urgent`** để FE lọc tab/gắn màu badge; riêng trong **`bookingNoteDraft`** (≤ 500 ký tự, `L355-361`) map sang tiếng Việt **`Khẩn cấp` / `Cần theo dõi` / `Thông thường`** qua `URGENCY_LABELS_VI` để Lễ tân và Bác sĩ đọc tự nhiên khi khách bấm đặt lịch 1 chạm.
   - **Chống AI bịa dịch vụ (`L307-350`):** Build 2 bảng tra cứu `serviceByCode` và `serviceByName` từ danh sách dịch vụ `Active` thật trong MongoDB. Mọi dịch vụ AI gợi ý **bắt buộc khớp `Map` mới được giữ lại** (tối đa 3 dịch vụ, gắn đủ `serviceId`, `code`, `name`, `category`, `basePrice`, `reason`); mã bịa sẽ bị loại sạch.
   - **Luôn gắn cảnh báo an toàn:** Nếu AI bỏ sót `contraindications`, BE tự chèn cảnh báo cấm tự ý cho uống thuốc người (Paracetamol, Ibuprofen, `L300-305`); luôn gắn cứng `disclaimer: AI_DISCLAIMER` (`MSG33`, `L374`).

---

## 4. Bảng Tổng Hợp Toàn Bộ Case (Tốt → Fail)

| Endpoint | Case | HTTP | Response / Message thực tế | Code ở đâu |
| :--- | :--- | :-: | :--- | :--- |
| `POST /api/ai-assessments` | Đánh giá thành công (0–3 ảnh) | **`201`** | `{ message, assessment }` (gồm `urgency`, `recommendedServices[]`, `bookingNoteDraft`, `disclaimer` `MSG33`, `aiProvider`, `aiModel`, `responseTimeMs`, `imageUrls[]`) | `aiAssessment.controller.js:42`, `service.js:225-249` |
| `GET /api/ai-assessments` | `PetOwner` xem lịch sử đánh giá của mình | **`200`** | `{ items, pagination }` | `aiAssessment.controller.js:66` |
| `GET /api/ai-assessments/:id` | `PetOwner` xem chi tiết 1 đánh giá của mình | **`200`** | `{ assessment }` | `aiAssessment.controller.js:87` |
| Cả 3 API | Chưa đăng nhập / Role khác `PetOwner` (`Vet`, `Groomer`, `Recep`, `Admin`) | **`401`** / **`403`** | `'Chưa đăng nhập'` / `'Bạn không có quyền...'` (`BR-20`) | `aiAssessment.routes.js:9`, `service.js:259, 307` |
| `POST /` | `description` `<10` hoặc `>1000`, `petId` sai, `>3` ảnh, `>5MB`, sai MIME/Magic Bytes JPG-PNG (`MSG35`), `>20` triệu chứng | **`400`** | `{ message, errors }` | `upload.middleware.js:70,156`, `aiAssessment.validator.js:96-149` |
| Cả 3 API | `PetOwner` gửi/xem cho thú cưng hoặc bản ghi của người khác (IDOR) | **`403`** | `'Bạn chỉ được gửi đánh giá AI cho thú cưng thuộc sở hữu của mình'` | `aiAssessment.service.js:195, 270, 319` |
| Cả 3 API | Thú cưng không tồn tại / đã `Deleted` / không thấy bản ghi AI | **`404`** | `'Không tìm thấy hồ sơ thú cưng'` / `'Không tìm thấy bản ghi đánh giá AI'` | `aiAssessment.service.js:191, 267, 315` |
| `POST /` | AI đã trả kết quả nhưng upload ảnh lên Cloudinary lỗi | **`502`** | `'Không thể tải ảnh đánh giá AI lên hệ thống, vui lòng thử lại sau'` | `aiAssessment.service.js:58` |
| `POST /` | Không cấu hình key nào HOẶC tất cả key Gemini & Groq đều trả lỗi / 429 hết quota / JSON hỏng (`MSG34`) | **`503`** | `'Dịch vụ AI đang bận. Vui lòng thử lại sau.'` | `gemini.js:581, 665` |
| `POST /` | Tất cả lượt gọi thất bại và có ít nhất 1 lượt vượt timeout (`<= 30s`, `MSG34`) | **`504`** | `'Dịch vụ AI đang bận. Vui lòng thử lại sau.'` | `gemini.js:443, 520, 665` |

---

## 5. Câu hỏi hội đồng hay xoáy về AI (Defense Q&A)

1. **Nếu Google Gemini hết quota (429) hoặc bị sập (503) ngay lúc bảo vệ thì sao?**
   - **Trả lời:** `buildProviderAttempts` tự động trượt lần lượt qua `GEMINI_API_KEY_1 → GEMINI_API_KEY_2 → ...` rồi tự động failover sang **Groq** (`GROQ_API_KEY_1 → GROQ_API_KEY_2`). Nếu khách có gửi ảnh, BE tự động chuyển model Groq từ text (`openai/gpt-oss-120b`) sang Vision (`qwen/qwen3.8-27b`). Mọi lần chuyển xảy ra trong suốt với người dùng trong cùng 1 request `<= 30s`, và trường `aiProvider`/`aiModel` trên kết quả ghi rõ nhà cung cấp nào đã xử lý.
2. **Tại sao không dùng SDK `@google/genai` hay `groq-sdk` mà gọi trực tiếp qua `fetch`?**
   - **Trả lời:** Dùng native `fetch` của Node.js giúp: (1) Không phụ thuộc version SDK hay bloat `node_modules`; (2) Toàn quyền gắn `AbortController` để kiểm soát chính xác ngân sách timeout tổng 30s và chia động từng lượt; (3) Viết unit test/integration test dễ dàng chỉ bằng `jest.spyOn(global, 'fetch')` mà không cần mock tầng SDK phức tạp.
3. **Nếu AI trả về JSON bị lỗi cú pháp hoặc thiếu trường thì hệ thống có crash `500` không?**
   - **Trả lời:** Không. Nếu `parseAndNormalizeAiJson` ném lỗi parse JSON, vòng `for` trong `analyzePetHealthWithAi` (`gemini.js:652-662`) bắt lỗi đó như 1 lượt thất bại và tự động thử key/model tiếp theo; nếu tất cả đều hỏng mới trả **`503`** `MSG34` sạch sẽ và tuyệt đối không lưu bản ghi rác vào DB.
4. **Tại sao kết quả AI giữ `urgency` là tiếng Anh (`Urgent/Monitor/Routine`) nhưng `bookingNoteDraft` lại ghi tiếng Việt (`Khẩn cấp/Cần theo dõi/Thông thường`)?**
   - **Trả lời:** `urgency` là enum chuẩn hóa dùng cho filter API (`GET /api/ai-assessments?urgency=Urgent`), index DB và gắn màu badge ở FE; còn `bookingNoteDraft` là đoạn văn bản hiển thị trực tiếp cho người dùng copy sang ghi chú lịch hẹn (`AppointmentOrder.note`), nên dịch qua `URGENCY_LABELS_VI` (`gemini.js:355-358`) để Lễ tân và Bác sĩ đọc tự nhiên bằng tiếng Việt.
