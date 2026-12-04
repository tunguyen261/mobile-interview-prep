# Bài 05: Performance Optimization — Profiling, Tracing & Tối Ưu Toàn Diện

## Mục tiêu bài học
- Xây dựng quy trình tư duy tối ưu hiệu năng có hệ thống (**Measure -> Trace -> Fix -> Verify & Guard**).
- Thành thạo các công cụ Profiling/Tracing trên cả Android và iOS.
- Nắm vững kỹ thuật chẩn đoán và tối ưu 5 trụ cột: **App Startup, CPU/UI Rendering, Memory, Battery và Network**.

---

## 1. Quy Trình Xử Lý Performance Chuẩn Senior

> **Nguyên tắc vàng**: *"Don't guess, measure."* Tối ưu theo cảm tính thường gây phức tạp hóa code mà không đánh trúng bottleneck thực sự.

1. **Define Metrics (Định nghĩa chỉ số)**: Đo ở các phân vị **P50, P90, P99** trên thiết bị thật (đặc biệt là máy tầm trung/thấp, bản Release build, không dùng Debug build để đo hiệu năng!).
2. **Profile & Trace (Đo đạc & Truy vết)**:
   - **Sampling Profiler** (CPU Profiler / Time Profiler): Xem hàm nào ngốn nhiều CPU nhất.
   - **System Tracing** (Perfetto / Instruments System Trace): Nhìn bức tranh toàn cảnh — thread scheduling, lock contention, Main Thread bị chặn bởi I/O, IPC Binder, GPU frame timing.
3. **Hypothesize & Optimize**: Sửa đúng điểm nghẽn có tác động lớn nhất (Pareto 80/20).
4. **Verify & Guard**: Đo lại bằng benchmark (Macrobenchmark / XCTest Performance Metrics), và gắn cảnh báo hồi quy (regression alert) trên CI hoặc production (Android Vitals, MetricKit, Firebase Performance).

---

## 2. Tối Ưu 5 Trụ Cột Hiệu Năng

### 2.1 App Startup Time
- **Phân loại**:
  - **Cold Start** (nặng nhất): Process chưa tồn tại -> OS tạo process, load binary/DEX, chạy `Application.onCreate()` / `didFinishLaunching`, render frame đầu tiên.
  - **Warm Start**: Process còn sống nhưng Activity/UI cần tạo lại.
  - **Hot Start**: Chỉ đưa app từ background lên foreground.
- **Chỉ số quan trọng**:
  - **TTID (Time to Initial Display)**: Thời gian tới khi vẽ xong frame đầu tiên.
  - **TTFD (Time to Full Display)**: Thời gian tới khi dữ liệu chính tải xong và hiển thị đầy đủ.
- **Kỹ thuật tối ưu**:
  - **Defer / Lazy Initialization**: Chuyển việc khởi tạo các SDK không thiết yếu lúc mở app (Analytics, Crashlytics phụ, Chat SDK, Maps) sang chạy bất đồng bộ hoặc sau khi vẽ frame đầu tiên (`Choreographer.postFrameCallback` / `reportFullyDrawn` / sau `viewDidAppear`).
  - **Tránh Disk I/O & JSON parsing trên Main Thread**: Ví dụ `SharedPreferences` (Android) đọc file XML đồng bộ có thể block Main Thread -> chuyển sang `DataStore` hoặc preload bất đồng bộ.
  - **Android-specific**: Dùng **Baseline Profiles** (biên dịch AOT trước các code path khởi động nóng), giảm số lượng `ContentProvider` tự động khởi tạo (dùng `App Startup` library).
  - **iOS-specific**: Giảm số lượng dynamic frameworks (merge hoặc chuyển static), loại bỏ code trong `+load` và C++ static initializers, tối ưu storyboard/XIB phức tạp.

### 2.2 CPU & UI Rendering (Chống Jank / Frame Drop / ANR / Hang)
- **Ngân sách mỗi frame**: 60Hz = **16.6ms**, 90Hz = **11.1ms**, 120Hz = **8.3ms**. Vượt quá ngân sách -> rớt frame (Jank/Hitch).
- **Công cụ soi**:
  - Android: **Perfetto** (xem `Choreographer#doFrame`, `RenderThread`, Frame Timeline), Layout Inspector, GPU Overdraw.
  - iOS: **Instruments** (Animation Hitches, Time Profiler, Core Animation), View Hierarchy Debugger.
- **Nguyên nhân phổ biến & cách xử lý**:
  - **Chặn Main Thread**: JSON parsing, SQLite query, mã hóa/giải mã, đọc file, decode ảnh trên Main Thread -> Đẩy toàn bộ sang background thread.
  - **Layout phức tạp / Overdraw**: View lồng nhau quá sâu (`Nested LinearLayout` với `weight`, Auto Layout constraint mơ hồ/quá nhiều) -> Phẳng hóa layout (`ConstraintLayout`, `Compose`, tránh transparent background chồng chéo).
  - **List / Feed giật khi scroll**:
    - Tính toán kích thước cell / format date (`SimpleDateFormat`/`DateFormatter` khởi tạo lại liên tục rất tốn CPU!) ngay trong `onBindViewHolder` / `cellForRowAt` -> Cache formatter và pre-compute dữ liệu trước.
    - Decode ảnh lớn ngay trên Main Thread -> Dùng Image Loader có background decoding & downsampling.
    - Diffing danh sách lớn trên Main Thread -> Dùng `AsyncListDiffer` / `DiffableDataSource` trên background queue.
  - **Compose / SwiftUI**: Theo dõi số lần Recomposition / Body evaluation bất thường do state không ổn định hoặc đặt state quá cao trong cây UI.

### 2.3 Memory Optimization (Chống OOM / Jetsam & GC Churn)
- **Công cụ soi**:
  - Android: Memory Profiler (Heap Dump + Allocation Tracker), **LeakCanary**, `adb shell dumpsys meminfo <pkg>`.
  - iOS: Instruments (**Allocations, Leaks, VM Tracker**), Xcode **Memory Graph Debugger**.
- **Kỹ thuật tối ưu**:
  - **Downsampling Ảnh**: Một ảnh 4000x3000 (12MP) khi decode ở `ARGB_8888` (4 bytes/pixel) tốn **~48MB RAM** dù chỉ hiển thị trong `ImageView` 200x200px (~160KB RAM)! Luôn resize/downsample đúng kích thước hiển thị (Android: `inSampleSize`; iOS: `CGImageSourceCreateThumbnailAtIndex` thay vì `UIImage(data:)`).
  - **Giảm Memory Churn**: Không cấp phát object mới trong hàm `onDraw()` / `scrollViewDidScroll` / vòng lặp chặt.
  - **Phản hồi khi OS báo thiếu RAM**: Implement `onTrimMemory(level)` (Android) và `didReceiveMemoryWarning()` (iOS) để giải phóng in-memory cache kịp thời trước khi bị LMK/Jetsam kill.
  - **Sử dụng `@autoreleasepool` (iOS)** trong vòng lặp xử lý lượng lớn dữ liệu bridged với Obj-C.

### 2.4 Battery Optimization
- **3 thứ ăn pin nhất trên thiết bị di động**: **Màn hình (Display)** -> **Radio (Cellular/Wi-Fi/GPS)** -> **CPU Wakeups**.
- **Radio Tail Energy**: Mỗi lần app gửi 1 HTTP request nhỏ, chip 4G/5G phải chuyển sang trạng thái công suất cao và giữ trạng thái đó thêm 10–20 giây ("tail time") trước khi về idle. Gửi 1 request mỗi 30 giây sẽ khiến radio gần như **không bao giờ ngủ**!
- **Kỹ thuật tối ưu**:
  - **Batching & Coalescing**: Gom các sự kiện analytics/logging lại gửi theo lô (ví dụ mỗi 5 phút hoặc khi đủ 50 events), không gửi lẻ tẻ từng click.
  - **Background Scheduling chuẩn OS**: Dùng **WorkManager** (Android) và **`BGTaskScheduler`** (iOS) để OS tự gom việc chạy cùng lúc với các app khác (tôn trọng Doze Mode / App Standby / Low Power Mode).
  - **Location & Sensors**: Chọn độ chính xác vừa đủ (`PRIORITY_BALANCED_POWER_ACCURACY` / `kCLLocationAccuracyHundredMeters`), tắt ngay listener khi không cần, dùng Geofencing thay vì polling GPS liên tục.
  - **Tránh Wake Lock bị rò rỉ** (Android) và **hạn chế Polling** (chuyển sang Push Notification hoặc WebSocket khi ở foreground).

### 2.5 Network Optimization
- **Giảm số lượng request**: Tránh bài toán N+1 (gọi 1 API lấy danh sách 20 ID rồi gọi 20 API lấy chi tiết); dùng batch endpoint hoặc GraphQL; dùng HTTP/2 multiplexing hoặc HTTP/3 (QUIC — giảm độ trễ handshake trên mạng di động chập chờn).
- **Giảm kích thước payload**: Bật **Gzip / Brotli** compression, chọn định dạng ảnh hiện đại (**WebP / AVIF**), dùng **Protobuf** cho các luồng dữ liệu lớn/liên tục.
- **Caching thông minh**: Tận dụng HTTP Cache headers (`Cache-Control`, `ETag`, `If-None-Match` -> trả về `304 Not Modified`), kết hợp Prefetching cho màn hình tiếp theo và Pagination hợp lý.
- **Bảo vệ Server & Client khi mạng lỗi**: Luôn cấu hình timeout hợp lý (connect/read/write), áp dụng **Exponential Backoff + Jitter** để tránh *Retry Storm* khi server vừa hồi phục.

---

## 3. Case Study Thực Chiến (Thường Hỏi Trong Phỏng Vấn)

> **Đề bài**: *"Người dùng báo màn hình News Feed trên app bị giật mạnh khi scroll nhanh và thỉnh thoảng app tự văng (crash/kill) sau 5 phút lướt. Bạn sẽ điều tra và xử lý thế nào?"*

### Cách trả lời chuẩn Senior:
1. **Khoanh vùng & Đo đạc trước**:
   - Kiểm tra bản Release trên máy tầm trung.
   - Mở **Perfetto / Instruments (Animation Hitches + Time Profiler)** khi scroll để xem frame vượt 16.6ms do **Main Thread (CPU)** hay **RenderThread/GPU**.
   - Mở **Memory Profiler / Allocations + VM Tracker** để xem RAM có tăng tuyến tính không giảm (dấu hiệu **Memory Leak** hoặc **Image Cache không giới hạn**) dẫn tới OOM/Jetsam kill.
2. **Các giả thuyết ưu tiên kiểm tra**:
   - *Về Jank*: Ảnh chưa downsample và đang decode trên Main Thread? Khởi tạo `DateFormatter`/parse Markdown trong `bind()`? Layout quá sâu hoặc có off-screen rendering (shadow/mask)?
   - *Về App tự văng (không có crash stack trace rõ ràng trên iOS)*: Dấu hiệu điển hình của **FOOM / Jetsam** hoặc **ANR/Watchdog kill**. Kiểm tra Peak Memory từ MetricKit/Android Vitals, kiểm tra kích thước Bitmap/UIImage trong cache, kiểm tra retain cycle ở các cell hoặc video player trong feed.
3. **Sửa chữa & Phòng ngừa lâu dài**:
   - Áp dụng downsampling, background decode, tối ưu tái sử dụng view/formatter, giới hạn kích thước LRU Memory Cache theo % RAM thiết bị.
   - Viết benchmark scroll (Macrobenchmark / XCTest scroll metric) chạy trên CI để đảm bảo không bị regression ở các bản release sau.
