# Bài 09: Testing, Mobile Security & Release Safety (CI/CD)

## Mục tiêu bài học
- Xây dựng chiến lược **Testing thực tế** (nhanh, không flaky, dễ bảo trì) cho ứng dụng Mobile.
- Nắm vững các nguyên tắc **Bảo mật Mobile (Mobile Security)** bắt buộc ở mức production.
- Hiểu quy trình **CI/CD và phát hành an toàn (Release Safety)** giúp giảm thiểu rủi ro sự cố trên hàng triệu thiết bị.

---

## 1. Testing & Quality Engineering

### 1.1 Kim Tự Tháp Kiểm Thử Trên Mobile (Test Pyramid)
- **Unit Tests (~70–80%)**: Chạy trên JVM / macOS không cần máy ảo, tốc độ mili-giây. Phủ **Domain Logic, ViewModel/Reducer, Repository, Mapper, Cache, State transitions**.
- **Integration & Snapshot Tests (~15–20%)**:
  - Integration: Test DAO với in-memory SQLite, test Network layer với MockWebServer / URLProtocol.
  - Snapshot Tests (Paparazzi / Roborazzi trên Android; `swift-snapshot-testing` trên iOS): Chụp ảnh component UI ở nhiều trạng thái (Dark mode, Font lớn, RTL, Empty/Error) để phát hiện lỗi vỡ giao diện tự động mà không cần chạy UI test chậm chạp.
- **End-to-End / UI Tests (~5–10%)**: Chỉ phủ các **Critical User Journeys (CUJ)** cốt lõi (Login -> Search -> Checkout). Giữ số lượng nhỏ vì chậm và dễ *flaky* (lúc pass lúc fail do animation/timing).

### 1.2 Testability: Thiết Kế Code Để Dễ Test
- **Inject mọi thứ không tất định (Non-deterministic)**: `Clock` / `TimeProvider` (không gọi thẳng `System.currentTimeMillis()` hay `Date()` trong logic), `UUIDGenerator`, `CoroutineDispatcher` / `Scheduler`, `NetworkClient`.
- **Fake vs Mock**:
  - **Mock** (MockK, Mockito): Kiểm tra tương tác (*"hàm X có được gọi đúng 1 lần không?"*). Lạm dụng Mock khiến test bị **gắn chặt vào chi tiết cài đặt** (sửa refactor nhỏ là test gãy hàng loạt).
  - **Fake** (ví dụ `InMemoryUserRepository` cài đặt interface `UserRepository`): Hành xử giống thật hơn, kiểm tra **kết quả/trạng thái đầu ra (State verification)** -> test bền vững hơn nhiều khi refactor!
- **Test Concurrency đúng cách**:
  - Android: Dùng `runTest`, `StandardTestDispatcher` / `UnconfinedTestDispatcher`, **Turbine** để test `Flow` (không dùng `Thread.sleep()`!).
  - iOS: Dùng `Swift Testing` / `XCTest` với `async/await`, `Clock` abstraction (như `ImmediateClock` / `TestClock`) để test debounce/timeout tức thì không phải chờ thời gian thật.

---

## 2. Mobile Security (Bảo Mật Ứng Dụng Di Động)

> **Nguyên tắc gốc**: Mọi thứ nằm trên thiết bị người dùng (client) đều **không thể tin cậy tuyệt đối** (có thể bị decompile, hook bằng Frida, hoặc chạy trên máy Root/Jailbreak). Mọi kiểm tra phân quyền, tính tiền, giới hạn lượt phải được xác thực ở **Backend**.

### 2.1 Lưu Trữ Dữ Liệu Nhạy Cảm An Toàn
- **KHÔNG BAO GIỜ** lưu Access Token, Refresh Token, PIN, thông tin cá nhân vào `SharedPreferences` thường, `UserDefaults`, file text, hoặc SQLite chưa mã hóa.
- **Cách làm đúng**:
  - **Android**: Mã hóa bằng **Android Keystore** (hardware-backed TEE/StrongBox) kết hợp `EncryptedSharedPreferences` / Tink + DataStore, hoặc **SQLCipher** cho DB nhạy cảm.
  - **iOS**: Lưu vào **Keychain** với mức `kSecAttrAccessible` phù hợp (ví dụ `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` — không đồng bộ iCloud, không migrate sang máy khác).
- **Xóa sạch dữ liệu khi Logout** và chú ý tắt/làm mờ màn hình nhạy cảm khi app vào App Switcher (Android: `FLAG_SECURE`; iOS: overlay blur trong `willResignActive`).

### 2.2 Bảo Mật Mạng (Network Security)
- Luôn bắt buộc **HTTPS / TLS 1.2+** (Android: `network_security_config.xml` tắt cleartext; iOS: App Transport Security - ATS).
- **SSL / Certificate Pinning**: Ngăn chặn tấn công Man-in-the-Middle (MITM) bằng proxy giả mạo.
  - *Bẫy production cần nhớ*: **Pin vào Public Key / SPKI hash** (không pin cứng leaf certificate vì cert hết hạn liên tục) và **luôn có backup pin** để tránh làm hỏng toàn bộ app trên máy người dùng khi server xoay vòng chứng chỉ!

### 2.3 Bảo Vệ Mã Nguồn & Giao Tiếp Hệ Thống
- **Code Obfuscation & Shrinking**: Bật **R8** (Android) và strip debug symbols (iOS) cho bản Release.
- **Không hardcode Secret / API Key** trong source code hoặc `BuildConfig` (có thể dịch ngược trong 1 phút). Dùng Backend Proxy hoặc cấp short-lived token sau khi xác thực thiết bị (**Play Integrity API** trên Android / **App Attest** trên iOS).
- **Deep Link & WebView Security**:
  - Luôn validate dữ liệu nhận từ Deep Link / Intent (không tin tưởng URL truyền vào để tự động gọi API nhạy cảm hoặc mở WebView tùy ý -> nguy cơ Open Redirect / XSS).
  - Với WebView: chỉ bật JavaScript khi thực sự cần, giới hạn domain được phép load, không expose native bridge nhạy cảm cho trang web không tin cậy.

---

## 3. CI/CD & Release Safety (Phát Hành An Toàn)

Khác với Web (có thể rollback server trong 2 phút), **Mobile app đã lên máy người dùng thì không thể thu hồi ngay lập tức** (còn phụ thuộc App Store/Play Store review và việc user có chịu bấm Update hay không). Vì vậy **Release Safety** là tư duy bắt buộc ở mức Senior:

- **CI Pipeline chuẩn**:
  - Trên mỗi PR: Lint/Format (ktlint/detekt/SwiftLint) -> Build -> Unit Tests -> Snapshot Tests -> Architecture/Dependency checks.
  - Tự động upload **mapping.txt (R8)** và **dSYM** lên Crashlytics/Sentry mỗi khi build Release để giải mã được stack trace.
- **Feature Flags & Kill Switch**:
  - Mọi tính năng mới/rủi ro cao đều bọc sau Remote Feature Flag (Firebase Remote Config, LaunchDarkly, Flagship...).
  - Khi phát hiện crash tăng đột biến sau release -> **tắt Feature Flag ngay lập tức (Kill Switch)** mà không cần chờ duyệt bản hotfix mới.
- **Staged Rollout (Phát hành từng bước)**:
  - Mở dần: `1% -> 5% -> 20% -> 50% -> 100%` người dùng.
  - Theo dõi các chỉ số sống còn ở mỗi mốc: **Crash-free users rate (>99.5%)**, **ANR rate**, **Startup time P90**, và các chỉ số business cốt lõi (login/checkout conversion).
- **Force Update & Graceful Degradation**:
  - Luôn có cơ chế kiểm tra `min_supported_version` từ server để yêu cầu cập nhật khi có thay đổi breaking hoặc lỗ hổng bảo mật nghiêm trọng.
