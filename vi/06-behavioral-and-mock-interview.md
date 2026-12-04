# Bài 06: Behavioral, Engineering Mindset & Mock Interview Q&A

## Mục tiêu bài học
- Chuẩn bị bộ câu chuyện thực tế sắc bén cho yêu cầu: *"Proactive, open-minded, strong sense of ownership, and eager to learn and grow"*.
- Luyện tập trả lời các câu hỏi kỹ thuật tổng hợp (từ Architecture, Concurrency, Memory tới Performance) theo phong cách **Senior Engineer** (nêu rõ nguyên nhân gốc, trade-off và tác động thực tế).

---

## 1. Kỹ Năng Mềm Thực Chiến Của Mobile Engineer (3+ Năm Kinh Nghiệm)

Ở cấp độ Mid-Senior / Senior, năng lực kỹ thuật chỉ là điều kiện cần. Giá trị của bạn tăng theo cấp số nhân nhờ khả năng **nhân rộng ảnh hưởng (multiplier)** qua giao tiếp, viết tài liệu và phối hợp đội nhóm.

### 1.1 Technical Writing: Viết RFC / Design Doc ngắn gọn, thuyết phục
Trước khi làm một tính năng lớn hoặc refactor kiến trúc, đừng lao vào code ngay — hãy viết một tài liệu 1–2 trang gồm:
1. **Context & Problem**: Vấn đề thực tế là gì? Tác động đến user/dev ra sao (có số liệu nếu được)?
2. **Goals & Non-Goals**: Phạm vi làm gì và *chủ động không làm gì* để tránh phình scope.
3. **Proposed Solution & Alternatives**: Đưa ra ít nhất 2 phương án kèm bảng so sánh **Trade-offs** (Effort, Performance, Risk, Maintainability).
4. **Rollout, Testing & Monitoring Plan**: Cách bật tắt (Feature Flag), đo lường thành công và kế hoạch Rollback nếu lỗi.

### 1.2 Code Review Hiệu Quả & Constructive Feedback
- **Phân biệt rõ mức độ nhận xét**:
  - `Blocker / Must-fix`: Bug logic, memory leak, race condition, lỗ hổng bảo mật, phá vỡ kiến trúc.
  - `Suggestion`: Cách viết sạch hơn, dễ đọc hơn.
  - `Nit`: Đặt tên, format (không nên chặn merge vì nit).
- **Nguyên tắc giao tiếp**: Nhận xét vào **code**, không nhận xét vào **người** (*"Đoạn này có thể gây retain cycle nếu closure escape, mình gợi ý thêm `[weak self]`"* thay vì *"Sao bạn lại quên weak self?"*). Luôn giải thích **"Tại sao"** kèm gợi ý cụ thể.

### 1.3 Làm Việc Cross-Functional (PM, Design, Backend, QA)
- **Xử lý Ambiguity (Yêu cầu mơ hồ)**: Chủ động đặt câu hỏi làm rõ sớm các edge cases mà PM/Design hay quên: trạng thái Empty, Loading, Error, Offline, màn hình nhỏ, xoay màn hình, người dùng bấm liên tục (double-tap).
- **Thương lượng Tech Debt với PM**: Không nói *"Code này xấu lắm cần refactor 2 tuần"*. Hãy dịch sang **ngôn ngữ kinh doanh**: *"Module thanh toán hiện tại coupling chặt nên mỗi lần thêm 1 ví mới tốn 5 ngày và hay gây regression; nếu đầu tư 3 ngày tách interface, các tích hợp sau chỉ còn 1 ngày và giảm rủi ro lỗi production."*
- **Phối hợp với Backend**: Đề xuất API contract tối ưu cho Mobile (pagination cursor, gom payload tránh N+1, backward-compatible schema khi user chưa update app).

### 1.4 Estimation, Ownership & Mentoring
- **Estimate có trách nhiệm**: Luôn tính cả thời gian cho edge cases, viết test, code review, analytics và rủi ro ẩn. Khi phát hiện có nguy cơ trễ deadline, **báo sớm (raise flag early)** kèm phương án cắt scope/giải pháp thay vì im lặng tới ngày cuối.
- **Mentoring Junior**: Thay vì sửa hộ code, hãy gợi ý hướng tìm hiểu, pair-programming ở đoạn khó và giải thích tư duy đằng sau quyết định kiến trúc.

---

## 2. Behavioral Interview — Khung STAR Chuẩn Senior

Với vị trí 3+ năm kinh nghiệm, người phỏng vấn tìm kiếm **Ownership (tinh thần làm chủ)** và **Impact (tác động thực tế)** chứ không chỉ là *"tôi làm theo ticket được giao"*.

### Cấu trúc STAR nâng cao:
- **S (Situation)**: Ngắn gọn bối cảnh (1–2 câu).
- **T (Task)**: Thách thức kỹ thuật hoặc vấn đề kinh doanh cần giải quyết.
- **A (Action)** *(Quan trọng nhất — chiếm 60% thời lượng)*: **Bạn** đã chủ động làm gì? Bạn đã cân nhắc những phương án nào? Trade-off ra sao?
- **R (Result + Reflection)**: **Số liệu cụ thể trước/sau** (ví dụ: giảm crash-free rate từ 98.2% lên 99.7%, giảm cold start từ 2.4s xuống 1.1s, giảm build time 40%) + **bài học rút ra** để ngăn vấn đề tái diễn.

### 5 Câu Chuyện Bắt Buộc Nên Chuẩn Bị Sẵn
1. **Proactive & Performance Impact**: Một lần không ai giao nhưng bạn chủ động phát hiện bottleneck (startup chậm, memory leak, build chậm, hoặc tech debt gây bug lặp lại), tự đo đạc, đề xuất và giải quyết triệt để.
2. **Strong Ownership trong sự cố Production**: Một lỗi nghiêm trọng trên production (crash diện rộng, hỏng thanh toán, lỗi sync dữ liệu). Cách bạn khoanh vùng nhanh, rollback/hotfix, viết post-mortem không đổ lỗi (blameless) và thêm cơ chế phòng vệ (monitoring, automated test, feature flag).
3. **Open-minded & Technical Disagreement**: Một lần bạn và đồng đội/lead bất đồng về kiến trúc hoặc công nghệ. Cách bạn lắng nghe góc nhìn đối phương, đưa ra tiêu chí khách quan / PoC để cùng chọn phương án tốt nhất cho dự án (kể cả khi phương án được chọn không phải của bạn!).
4. **Eager to Learn & Grow**: Một lần bạn bước vào mảng hoàn toàn mới (ví dụ: đụng xuống tầng native/runtime, tự học Perfetto/Instruments để xử lý bài toán khó, hoặc xây dựng module core cho nhiều team dùng) và cách bạn chia sẻ lại kiến thức cho team.
5. **Mistake & Recovery**: Một sai lầm kỹ thuật nghiêm trọng bạn từng mắc phải, bạn nhận trách nhiệm thế nào và đã thay đổi thói quen kỹ thuật ra sao sau đó.

---

## 3. Bộ Câu Hỏi Mock Interview & Gợi Ý Trả Lời

### Phần A: System Architecture & Platform Thinking

**Q1: App của bạn có 50 màn hình, 15 dev cùng làm. Build mất 8 phút và hay conflict. Bạn cải thiện kiến trúc thế nào?**
- *Gợi ý trả lời*:
  - Chia theo cấu trúc **Multi-module**: `core/*` và `feature/*` tách biệt rõ `api` (interfaces, navigation routes, models nhẹ) và `impl` (UI, ViewModel, private data) để tận dụng tối đa incremental build & build cache.
  - Áp dụng **Unidirectional Data Flow** (MVI/MVVM chuẩn hóa) và Design System chung để giảm code trùng lặp.
  - Phân quyền rõ ràng (CODEOWNERS), áp dụng CI checks (lint, module dependency rules, build time tracking).

**Q2: Thiết kế cơ chế Token Refresh khi 5 API gọi song song cùng nhận HTTP 401.**
- *Gợi ý trả lời*:
  - Nếu không đồng bộ hóa, cả 5 request sẽ cùng gọi `/refresh-token` -> gây race condition, server có thể revoke refresh token vì nghi ngờ replay attack.
  - *Cách giải quyết*: Đặt 1 hàng rào đồng bộ (`Mutex` / `synchronized` trong OkHttp `Authenticator` trên Android; `actor` lưu in-flight refresh `Task` trên iOS).
  - Request 1 khóa lại, kiểm tra xem token hiện tại đã được đổi mới chưa; nếu chưa thì gọi `/refresh-token`, lưu token mới rồi retry.
  - Request 2..5 khi đi vào lock sẽ thấy token trong storage đã mới hơn token cũ chúng gửi đi -> **không gọi refresh nữa**, chỉ gắn token mới và retry ngay.
  - Nếu refresh thất bại (401/403 từ endpoint refresh) -> xóa session an toàn và điều hướng về Login một lần duy nhất.

---

### Phần B: Concurrency & Memory

**Q3 (Android): Tại sao dùng `GlobalScope.launch` là anti-pattern? Khi nào thực sự cần một Scope sống lâu hơn ViewModel?**
- *Gợi ý trả lời*:
  - `GlobalScope` phá vỡ **Structured Concurrency**: không gắn với lifecycle nào nên dễ gây memory leak, tốn tài nguyên khi màn hình đã đóng, khó viết Unit Test và khó quản lý exception.
  - Nếu cần tác vụ sống sót qua vòng đời màn hình (ví dụ: hoàn tất gửi log, đồng bộ dữ liệu sau khi user bấm Save và thoát màn hình), hãy inject một **`ApplicationScope`** (`CoroutineScope(SupervisorJob() + Dispatchers.Default)`) qua DI (dễ test, có kiểm soát), hoặc dùng **WorkManager** nếu tác vụ cần đảm bảo chạy ngay cả khi app bị kill.

**Q4 (iOS): Giải thích sự khác nhau giữa `weak` và `unowned`. Trong closure của một network request, dùng `[unowned self]` có an toàn không?**
- *Gợi ý trả lời*:
  - `weak` là optional và tự động chuyển thành `nil` khi object bị dealloc (an toàn). `unowned` không phải optional và sẽ **crash ngay lập tức** nếu truy cập sau khi object bị dealloc.
  - Trong network request, **không an toàn** khi dùng `[unowned self]` vì user hoàn toàn có thể đóng màn hình trước khi API trả về -> `self` bị dealloc -> closure chạy sau đó sẽ gây crash. Luôn dùng `[weak self]` kết hợp `guard let self else { return }`.

**Q5 (Chung): Phân biệt Concurrency và Parallelism. Khi nào tăng thêm Thread lại làm app chạy chậm hơn?**
- *Gợi ý trả lời*:
  - **Concurrency**: Quản lý/cấu trúc nhiều tác vụ có thể tiến triển xen kẽ nhau (kể cả trên 1 CPU core). **Parallelism**: Thực thi đồng thời nhiều tác vụ về mặt vật lý trên nhiều CPU cores.
  - Tăng quá nhiều Thread làm app chậm hơn vì: **Context Switching overhead** (lưu/khôi phục CPU registers, làm bẩn CPU L1/L2 cache), **Lock Contention** (nhiều thread tranh giành cùng 1 lock), và **Memory overhead** (mỗi thread tốn ~512KB–1MB stack).

---

### Phần C: Performance & Platform Debugging

**Q6: Bạn nhận báo cáo Cold Startup Time ở P90 tăng đột biến từ 1.5s lên 3.2s ở bản release mới nhất. Bạn điều tra thế nào?**
- *Gợi ý trả lời*:
  1. So sánh diff git giữa bản cũ và bản mới (đặc biệt các thay đổi ở `Application.onCreate` / `AppDelegate`, các SDK bên thứ 3 mới thêm, hoặc thay đổi DI graph / ContentProvider / dynamic frameworks).
  2. Chạy **Perfetto / Instruments App Launch** trên máy thật (bản Release) để đo chính xác từng giai đoạn: Pre-main/Process init vs App init vs First Frame render.
  3. Tìm xem Main Thread đang bị **CPU-bound** (JSON parsing, reflection, DI init) hay **Blocked/Sleeping** (đọc file đồng bộ, chờ lock từ background thread).
  4. Tối ưu (lazy init, offload khỏi Main Thread, Baseline Profile), đo lại P50/P90 và bổ sung Macrobenchmark / Startup test vào CI.

---

## 4. Checklist Trước Ngày Phỏng Vấn
- [ ] Tự code lại được `LRUCache` và 2–3 bài Tree/Graph/Sliding Window mà không cần gợi ý.
- [ ] Giải thích trôi chảy vòng đời bộ nhớ và concurrency của nền tảng chính (ART/Coroutines hoặc ARC/GCD/Swift Concurrency) kèm ví dụ bug thật đã từng xử lý.
- [ ] Vẽ được trên bảng trắng kiến trúc một app Offline-first kèm xử lý Sync, Caching và Token Refresh.
- [ ] Nắm tên và công dụng của ít nhất 3 công cụ profiling trên nền tảng của mình.
- [ ] Đọc to thành tiếng 5 câu chuyện STAR, mỗi câu chuyện gói gọn trong **2–3 phút**, có số liệu rõ ràng.
