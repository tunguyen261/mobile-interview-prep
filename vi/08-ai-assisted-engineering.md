# Bài 08: Cách Sử Dụng AI Hiện Đại Cho Mobile Engineer

## Mục tiêu bài học
- Biết cách khai thác AI Coding Assistants / Agents như một **đòn bẩy năng suất (force multiplier)** mà không đánh mất tư duy kiến trúc và chất lượng code.
- Nhận diện và chặn đứng các **lỗi ẩn nguy hiểm** mà AI rất hay tạo ra trên Mobile (concurrency, memory leak, hallucination, security).
- Nắm tư duy nền tảng khi **tích hợp tính năng AI vào ứng dụng Mobile** (Streaming UX, On-device ML, Latency, Cost & Privacy).

---

## 1. Quy Trình Làm Việc Hiệu Quả Với AI Coding Agents

Kỹ sư bình thường dùng AI để *"sinh code nhanh rồi copy-paste"*. Kỹ sư Senior dùng AI theo quy trình **Spec -> Context -> Small Diff -> Strict Verification**:

### 1.1 Nguyên tắc "Spec-First & Context Engineering"
- **Đừng prompt mơ hồ** kiểu *"Viết giúp tôi màn hình giỏ hàng"*. AI sẽ đoán mò kiến trúc, tạo thêm thư viện lạ hoặc vi phạm convention của dự án.
- **Cung cấp Context & Constraints rõ ràng**:
  1. **Mục tiêu & Edge cases**: Trạng thái loading/empty/error, hành vi offline, race condition cần tránh.
  2. **Kiến trúc & Quy ước dự án**: Đang dùng MVI hay MVVM? DI là Hilt hay Swinject? StateFlow hay `@Observable`? Đính kèm 1 file mẫu chuẩn trong repo để AI bắt chước đúng style.
  3. **Ràng buộc kỹ thuật**: Phiên bản minSDK / iOS deployment target, không thêm dependency mới, bắt buộc viết Unit Test kèm theo.

### 1.2 Chia nhỏ tác vụ (Decompose & Iterate)
- Yêu cầu AI **lập kế hoạch (Plan) trước khi sửa code** cho mọi task chạm quá 3–4 file. Review plan cùng AI để sửa sai từ tầng thiết kế (rẻ hơn gấp 10 lần so với sửa code đã sinh ra).
- Chia thành các bước nhỏ kiểm chứng được: `1. Domain model & Interface` -> `2. Implementation` -> `3. Unit Test` -> `4. UI wiring`.

### 1.3 Những việc AI làm CỰC TỐT (nên tận dụng tối đa)
- Viết boilerplate (DTO <-> Domain mappers, mock/fake objects cho Unit Test, serialization models).
- Viết Unit Test phủ các edge cases (null, empty, timeout, cancellation, concurrency).
- Phân tích & giải thích nhanh stack trace / crash log / legacy codebase lớn.
- So sánh trade-off các phương án kiến trúc, viết bản nháp đầu tiên cho RFC / PR description / tài liệu API.
- Chuyển đổi code lặp lại quy mô lớn (ví dụ: migrate từ XML sang Compose, từ Completion Handler sang `async/await`, từ LiveData sang StateFlow).

---

## 2. Kỹ Năng Quan Trọng Nhất: Review & Kiểm Chứng Code Do AI Sinh Ra

> **Tư duy Ownership**: *"AI có thể viết code, nhưng **bạn** là người chịu trách nhiệm 100% khi code đó chạy trên máy của hàng triệu người dùng."*

### 6 Bẫy Kinh Điển Của AI Trên Mobile Bạn Phải Luôn Soi Kỹ
1. **Hallucination API & Deprecated APIs**: AI hay bịa ra tham số không tồn tại hoặc dùng API đã bị deprecated từ 2–3 phiên bản Android/iOS trước (ví dụ dùng `AsyncTask`, `ObservableObject` khi dự án đã lên iOS 17 `@Observable`, hoặc modifier Compose bản cũ).
2. **Lỗi Concurrency & Lifecycle tinh vi**:
   - Dùng `GlobalScope`, quên rethrow `CancellationException` trong `catch (e: Exception)`.
   - Quên `[weak self]` trong escaping closure, hoặc bỏ qua **Actor Reentrancy** khi viết Swift `actor`.
   - Đẩy nhầm tác vụ nặng (JSON decode, image resize, DB query) lên Main Thread.
3. **Memory Leaks & Performance Degradation**:
   - Khởi tạo `DateFormatter`/`SimpleDateFormat`/`Regex` bên trong hàm render/bind.
   - Bỏ qua downsampling ảnh, hoặc không hủy listener/observer khi View destroy.
4. **Over-engineering & Dead Code**: AI thường tạo ra hàng loạt abstraction/interface thừa không cần thiết, hoặc tự viết lại hàm tiện ích vốn đã có sẵn trong codebase.
5. **Lỗ hổng Bảo mật & Quyền riêng tư**:
   - Lưu token vào `SharedPreferences`/`UserDefaults` thường thay vì EncryptedStorage/Keychain.
   - Log thẳng token, mật khẩu hoặc PII ra console.
   - **Tuyệt đối không dán API key, bí mật công ty, dữ liệu thật của khách hàng** vào các công cụ AI chưa được công ty cấp phép (Data Leakage).
6. **Tests "xanh giả" (Tautological Tests)**: AI đôi khi viết test chỉ mock hết mọi thứ và assert lại chính giá trị vừa mock -> test luôn pass nhưng không phát hiện được bug thật!

### Checklist 30 Giây Trước Khi Commit Code Có Sự Hỗ Trợ Của AI
- [ ] Mình có hiểu **từng dòng code** này hoạt động thế nào không? (Nếu không hiểu -> không merge).
- [ ] Đã kiểm tra Threading (Main vs Background), Lifecycle & Memory Leak chưa?
- [ ] Code có tuân thủ kiến trúc module, đặt tên và chuẩn của team không?
- [ ] Đã chạy build, lint, unit test và tự test các edge case thật trên máy/simulator chưa?

---

## 3. Tư Duy Tích Hợp Tính Năng AI Vào Ứng Dụng Mobile (AI Product Engineering)

Nếu phỏng vấn hỏi về việc xây dựng tính năng AI (Chat assistant, tóm tắt nội dung, gợi ý thông minh, nhận diện ảnh) trên Mobile:

### 3.1 Kiến trúc Cloud AI (LLM API)
- **Không bao giờ gọi thẳng OpenAI/Gemini API với API Key hardcode trong app!** -> Luôn đi qua **Backend Proxy** để bảo vệ key, kiểm soát rate limit, tính phí và lọc nội dung (safety/guardrails).
- **UX giảm cảm giác chờ (Perceived Latency)**: LLM trả lời chậm (2–10s) -> Bắt buộc dùng **Streaming (SSE — Server-Sent Events hoặc WebSocket)** để hiển thị từng token theo thời gian thực, hỗ trợ nút **Stop Generating** (hủy HTTP stream đúng cách) và xử lý markdown render mượt mà không gây giật scroll.
- **Structured Output & Fallback**: Khi dùng AI sinh JSON cho UI, luôn có cơ chế validate schema và fallback UI an toàn nếu model trả về dữ liệu lệch định dạng.

### 3.2 On-Device AI (Edge ML)
- **Công cụ**: Apple **Core ML / Foundation Models**, Google **LiteRT (TensorFlow Lite) / MediaPipe / ML Kit / Gemini Nano (AICore)**.
- **Khi nào chọn On-Device thay vì Cloud?**
  - Cần **độ trễ siêu thấp** (real-time camera filter, OCR, nhận diện giọng nói tức thì).
  - Cần **Offline** hoàn toàn và **bảo mật tuyệt đối** (dữ liệu không rời khỏi thiết bị).
  - Muốn **tiết kiệm chi phí server** ở quy mô hàng triệu user.
- **Trade-off cần cân nhắc**: Kích thước model làm phình dung lượng app (nên tải động *on-demand* thay vì nhét vào APK/IPA), tiêu tốn RAM/GPU/NPU và làm nóng máy (thermal throttling) / hao pin.

---

## 4. Câu Hỏi Phỏng Vấn Hay Gặp Về AI
1. *"Bạn đang sử dụng AI như thế nào trong công việc hàng ngày? Kể một lần AI giúp bạn tiết kiệm thời gian và một lần AI tạo ra bug mà bạn phải phát hiện và sửa."*
2. *"Làm thế nào để đảm bảo chất lượng codebase của team không bị xuống cấp khi cả team dùng AI sinh code với tốc độ rất nhanh?"*
   - *Gợi ý*: Tự động hóa guardrails (CI lint, static analysis, architecture tests, strict concurrency checks, bắt buộc coverage/meaningful tests), quy trình PR nhỏ gọn và văn hóa review kỹ theo ownership.
