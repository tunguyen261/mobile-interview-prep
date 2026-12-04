# Bài 10: Platform-Level Thực Chiến — Build Tooling, Persistence, Navigation & Production Debugging

## Mục tiêu bài học
- Hiểu sâu tầng **Build System & Tooling** (Gradle/R8 trên Android; Xcode/Linking/dSYM trên iOS) để tối ưu tốc độ build và dung lượng app.
- Thành thạo kỹ năng **đọc & phân tích log sự cố Production** (ANR traces, Tombstones, iOS Crash Reports, Watchdog/Jetsam).
- Nắm vững **SQLite internals, Safe Schema Migration & Serialization Compatibility**.
- Thiết kế **Navigation Architecture & Deep Linking** sạch, mở rộng được ở quy mô multi-module.

---

## 1. Build Systems, Tooling & App Size

### 1.1 Android Build & Tooling
- **3 Pha của Gradle**: `Initialization` (đọc `settings.gradle`, xác định modules) -> `Configuration` (cấu hình task graph cho các module) -> `Execution` (chạy các task cần thiết).
- **Tối ưu Build Time**:
  - Bật **Gradle Build Cache** và **Configuration Cache** (tránh tạo task ở pha configuration bằng `tasks.register` thay vì `tasks.create`).
  - Chuyển từ **KAPT** sang **KSP** (Kotlin Symbol Processing — nhanh hơn gấp 2 lần vì không sinh Java stubs).
  - Chia module hợp lý (`api`/`impl`) để tận dụng incremental compilation.
- **R8 & APK/AAB Size**:
  - R8 thực hiện 4 việc: *Tree shaking (xóa code thừa)*, *Optimization*, *Obfuscation (đổi tên ngắn)*, *Resource shrinking* (`isShrinkResources = true`).
  - Biết viết **Keep Rules** (`-keep`) cho các class dùng Reflection (Gson, JNI, Parcelable) để tránh crash chỉ xuất hiện ở bản Release!
  - Giảm dung lượng app: Dùng **Android App Bundle (AAB)** (Dynamic delivery theo ABI/density/ngôn ngữ), chuyển ảnh PNG sang WebP/VectorDrawable, dùng **APK Analyzer** soi thư viện native (`.so`) nặng.

### 1.2 iOS Build & Tooling
- **Static vs Dynamic Linking**:
  - Dynamic framework tăng thời gian **dyld pre-main launch** nếu có quá nhiều framework riêng lẻ.
  - Static library / Static framework / **Mergeable Libraries (Xcode 15+)** gộp vào binary chính giúp app khởi động nhanh hơn và compiler tối ưu dead-code stripping tốt hơn.
- **Quản lý Dependency**: Swift Package Manager (SPM), CocoaPods, Tuist / Bazel (cho monorepo lớn có remote build cache).
- **Symbolication & dSYM**: Bản Release loại bỏ debug symbols để giảm kích thước binary; phải lưu trữ file `.dSYM` (theo đúng UUID build) để chuyển đổi địa chỉ bộ nhớ (`0x0000000104a2b...`) thành tên file & dòng code khi có crash.

---

## 2. Production Debugging: Đọc Hiểu Crash, ANR & Observability

### 2.1 Android: Đọc ANR `traces.txt` & Crash
- **ANR (Application Not Responding)**: Xảy ra khi Main Thread bị block > 5s (Input) hoặc BroadcastReceiver > 10s.
- **Cách đọc `traces.txt`**:
  1. Tìm ngay thread **`"main" prio=5 tid=1`**.
  2. Xem trạng thái của nó:
     - `Blocked` / `Waiting to lock <0x...> held by thread X`: **Lock Contention / Deadlock** -> Nhảy ngay sang xem `thread X` đang làm gì (thường đang giữ lock để làm disk I/O hoặc network!).
     - `Native` ở `BinderProxy.transactNative`: Đang gọi **IPC Binder đồng bộ** sang System Server bị nghẽn (ví dụ gọi `PackageManager`, `ConnectivityManager` quá nhiều trên Main Thread).
     - `Runnable` nhưng stack ở `SharedPreferencesImpl.awaitLoadedLocked` hoặc SQLite: Disk I/O trên Main Thread.
- **Native Crash (Tombstone)**: Kiểm tra tín hiệu (`SIGSEGV` — truy cập vùng nhớ null/đã giải phóng; `SIGABRT` — abort từ JNI/C++).

### 2.2 iOS: Đọc Crash Report (`.ips`) & Termination Codes
- **`EXC_BAD_ACCESS (SIGSEGV / SIGBUS)`**: Truy cập vùng nhớ không hợp lệ (ví dụ `unowned` object đã bị dealloc, hoặc data race làm hỏng vùng nhớ).
- **`EXC_CRASH (SIGABRT)`**: Force unwrap `nil` (`!`), array index out of bounds, uncaught Obj-C exception.
- **Termination Reason `0x8badf00d` ("ate bad food")**: **Watchdog Timeout** — Main Thread bị treo quá lâu khi launch, resume hoặc chuyển background.
- **Jetsam Event (OOM / FOOM)**: Không có stack trace crash thông thường mà là báo cáo bộ nhớ từ hệ điều hành (MetricKit `MXExitData` / Jetsam log) cho thấy app vượt quá `per-process-limit`.

### 2.3 Thiết Kế Hệ Thống Observability Chuẩn
- Gắn **Breadcrumbs** (10–20 hành động gần nhất của user: màn hình đã mở, API đã gọi, trạng thái mạng) trước khi crash xảy ra để dễ tái hiện.
- **Sampling** (ví dụ chỉ gửi 5–10% trace performance trên production) để không làm quá tải server và tốn băng thông/pin của user.
- **PII Scrubbing**: Tự động che (redact) email, số điện thoại, token, số thẻ trước khi gửi log/crash report ra ngoài.

---

## 3. Data Persistence, SQLite Internals & Safe Migration

### 3.1 SQLite Internals (Cốt lõi của Room, SQLDelight, CoreData, GRDB)
- **WAL Mode (Write-Ahead Logging)**: Mặc định nên bật (Room và CoreData bật sẵn). Thay vì khóa toàn bộ file DB khi ghi, WAL ghi thay đổi vào file phụ `-wal` -> **Reader không bị block bởi Writer và ngược lại**, tăng tốc độ đọc/ghi đồng thời rất lớn.
- **Indexing**: Thiếu index trên cột hay `WHERE` / `ORDER BY` / `JOIN` sẽ gây **Full Table Scan ($O(N)$)** làm chậm query khi bảng lên vài chục nghìn dòng. Dùng `EXPLAIN QUERY PLAN` để kiểm tra. *(Trade-off: Quá nhiều index làm chậm thao tác `INSERT`/`UPDATE` và tốn dung lượng).*
- **Transaction Batching**: Chèn 1.000 dòng rời rạc = 1.000 lần fsync xuống ổ flash (mất vài giây). Bọc 1.000 dòng trong **1 Transaction** = 1 lần fsync (mất ~20ms!).

### 3.2 Safe Schema Migration
- Người dùng có thể nhảy cóc từ app **v1.0 lên thẳng v1.5** (bỏ qua 1.1–1.4).
- **Quy tắc sống còn**:
  - Không bao giờ bật `fallbackToDestructiveMigration()` trên production cho dữ liệu người dùng tạo ra (drafts, offline queue, messages)!
  - Viết migration tuần tự từng phiên bản (`1->2`, `2->3`, `3->4`) và **viết Automated Migration Tests** dùng schema export JSON (Room `MigrationTestHelper` / CoreData `NSMappingModel` tests) để kiểm tra dữ liệu cũ không bị hỏng.

### 3.3 Serialization & API Compatibility
- Backend luôn thay đổi nhanh hơn tốc độ user cập nhật Mobile App -> **Mọi model parse JSON phải có tính phòng thủ (Defensive Parsing)**:
  - Luôn cho phép bỏ qua field lạ từ server (`ignoreUnknownKeys = true`).
  - Với `Enum` nhận từ API (ví dụ `OrderStatus`), **LUÔN có nhánh `UNKNOWN` / fallback** để app không bị crash khi backend thêm một trạng thái mới!

---

## 4. Navigation Architecture & Deep Linking Quy Mô Lớn

### 4.1 Deep Linking (App Links & Universal Links)
- **Android App Links** (xác thực qua `/.well-known/assetlinks.json`) và **iOS Universal Links** (xác thực qua `/.well-known/apple-app-site-association`) giúp mở thẳng app từ link HTTPS an toàn hơn custom URL scheme (`myapp://`) vốn dễ bị app khác chiếm quyền (hijack).

### 4.2 Luồng Auth-Gated Deep Link (Câu hỏi System Design cực hay gặp)
*Tình huống*: User chưa đăng nhập, bấm vào link `https://shop.com/order/123` khi app đang tắt (Cold Start).
- **Cách thiết kế sạch**:
  1. `DeepLinkParser` chuyển URL thành typed route: `Route.OrderDetail(id = "123")`.
  2. `AppRouter / Coordinator` kiểm tra `AuthSession`: thấy chưa đăng nhập -> lưu `Route.OrderDetail("123")` vào `pendingDeepLink` và điều hướng sang `Route.Login`.
  3. Sau khi Login thành công -> `AppRouter` kiểm tra `pendingDeepLink`, xóa nó đi và điều hướng thẳng tới `Route.OrderDetail("123")` (kèm dựng sẵn back stack hợp lý như `Home -> OrderDetail` để bấm Back không bị thoát app đột ngột).

### 4.3 Multi-Module Navigation
- Để `feature-feed-impl` mở được màn hình `feature-profile-impl` mà không phụ thuộc trực tiếp vào nhau:
  - Định nghĩa contract/route nhẹ ở `core-navigation` hoặc `feature-profile-api` (ví dụ `interface ProfileNavigator { fun openProfile(userId: String) }`).
  - `feature-profile-impl` cài đặt `ProfileNavigator` và bind qua DI; module `app` nối toàn bộ đồ thị navigation lại ở tầng cao nhất (Composition Root).

---

## 5. Bài Tập Tự Luyện
1. Kiểm tra một dự án của bạn: Nếu backend trả thêm một giá trị mới trong một trường `enum` JSON ngày mai, app hiện tại có bị crash hay decode lỗi không?
2. Vẽ sơ đồ luồng xử lý **Auth-gated Deep Link** trong 2 trường hợp: (a) App đang Cold Start, và (b) App đang ở Background (Warm Start) tại một màn hình modal bất kỳ.
3. Hãy thử chạy `APK Analyzer` (Android) hoặc `Xcode Archive Size Report` (iOS) trên 1 dự án để xác định 3 thành phần chiếm dung lượng lớn nhất.
