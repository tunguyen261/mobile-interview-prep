# Bài 03: Chuyên Sâu Android — Internals, Memory Management & Concurrency

## Mục tiêu bài học
- Hiểu rõ cách hoạt động bên dưới (under-the-hood) của Kotlin/JVM, Android Framework (Lifecycle, Binder IPC, Rendering Pipeline) và ART.
- Làm chủ cơ chế quản lý bộ nhớ JVM/ART, nhận diện và phòng tránh mọi dạng Memory Leak & OOM.
- Nắm vững từ nền tảng threading (`Looper/Handler`, Java Concurrency Primitives) tới hiện đại (**Kotlin Coroutines & Flow**).

---

## 1. Kotlin & JVM Internals

### 1.1 Những cơ chế Kotlin cần hiểu ở mức Bytecode
- **`inline`, `noinline`, `crossinline`**:
  - Mỗi lambda trong Kotlin khi compile sang JVM sẽ tạo ra một object `FunctionN` (gây cấp phát bộ nhớ nếu gọi trong vòng lặp).
  - `inline` sao chép thân hàm và thân lambda trực tiếp vào call-site -> loại bỏ overhead tạo object, đồng thời cho phép `reified` type parameters (tránh Type Erasure của JVM).
  - `crossinline` ngăn non-local return khi lambda được truyền vào một execution context khác (ví dụ: `Runnable` hoặc callback chạy trên thread khác).
- **`value class` (`@JvmInline`)**: Bọc primitive/object mà không tạo wrapper allocation ở runtime (trừ trường hợp boxing như nullable hoặc generic).
- **Variance (`in` / `out`)**:
  - `out T` (Covariance — Producer): `List<out T>` cho phép gán `List<Cat>` vào `List<Animal>`.
  - `in T` (Contravariance — Consumer): `Comparable<in T>` cho phép dùng `Comparable<Animal>` cho `Cat`.
- **`suspend` function hoạt động thế nào?**:
  - Compiler áp dụng **CPS (Continuation Passing Style)**: biến hàm `suspend` thành một **State Machine** có thêm tham số ẩn `Continuation<T>`.
  - Mỗi điểm suspension (`delay`, `withContext`, `await`) là một `label` trong câu lệnh `switch`. Khi suspend, hàm trả về `COROUTINE_SUSPENDED` và giải phóng thread hiện tại (không block thread!).

---

## 2. Android Framework & App Internals

### 2.1 Process, Lifecycle & State Restoration
- **Process Priority Hierarchy**: Foreground > Visible > Service > Cached. Khi thiếu RAM, Low Memory Killer (LMK) sẽ kill từ dưới lên.
- **Process Death vs Configuration Change**:
  - Configuration Change (xoay màn hình, đổi ngôn ngữ): `ViewModel` sống sót (nhờ `NonConfigurationInstances`), Activity bị destroy và recreate.
  - Process Death (app ở background bị OS kill): Cả `ViewModel` lẫn Singleton trong RAM đều mất sạch! Chỉ dữ liệu trong `SavedStateHandle` / `onSaveInstanceState` (lưu qua `Bundle` -> giới hạn kích thước) hoặc Local DB/DataStore mới còn.
- **Launch Modes**: `standard`, `singleTop`, `singleTask`, `singleInstance` và cách `Intent` flags tác động lên Task & Back Stack.

### 2.2 Binder IPC (Cốt lõi giao tiếp của Android)
- Android tách mỗi app thành một Linux process riêng biệt vì bảo mật. Giao tiếp giữa App <-> System Server (`ActivityManagerService`, `WindowManagerService`) diễn ra qua **Binder**.
- **Tại sao Binder nhanh hơn Socket/Pipe?**: Binder sử dụng **memory mapping (`mmap`)** trong kernel space -> chỉ cần **1 lần copy** dữ liệu từ user space của sender sang kernel buffer (receiver đọc trực tiếp qua vùng nhớ map chung), thay vì 2 lần copy như pipe/socket.
- **Bẫy kinh điển**: Binder transaction buffer dùng chung cho cả process chỉ có dung lượng **~1MB** -> Truyền Bitmap hoặc danh sách object lớn qua `Intent` / `Bundle` sẽ gây `TransactionTooLargeException`.

### 2.3 Rendering Pipeline & Jetpack Compose
- **View System**:
  1. Tín hiệu **VSYNC** phát ra mỗi 16.6ms (60Hz) hoặc 8.3ms (120Hz).
  2. `Choreographer` kích hoạt 3 pha trên Main Thread: **Input -> Animation -> Traversal (Measure -> Layout -> Draw)**.
  3. Pha `Draw` ghi các lệnh vẽ vào `DisplayList` và đồng bộ sang **RenderThread** để gửi xuống GPU (Skia/Impeller).
- **Jetpack Compose**:
  - 3 pha: **Composition** (tạo UI tree) -> **Layout** (đo đạc & đặt vị trí) -> **Drawing** (vẽ lên Canvas).
  - **Smart Recomposition**: Compose có thể *skip* một composable nếu toàn bộ tham số của nó là **Stable** (immutable primitives, `@Immutable`, `@Stable`, hoặc Strong Skipping Mode) và không thay đổi giá trị. Truyền `List` (mutable interface trong Kotlin) hoặc lambda không ổn định vào Composable có thể gây recomposition thừa.

---

## 3. Memory Management (JVM / ART)

### 3.1 Cách ART quản lý bộ nhớ
- **ART (Android Runtime)** sử dụng mô hình kết hợp **JIT + AOT + Profile-Guided Optimization (PGO)** và **Baseline Profiles** để vừa tối ưu dung lượng cài đặt vừa tăng tốc thực thi code nóng.
- **Heap & Garbage Collector**:
  - ART dùng **Generational Concurrent Copying (CC) GC**: Chia thành vùng Young Generation (object mới tạo, đa số chết sớm -> dọn rất nhanh) và Old Generation.
  - Phần lớn việc đánh dấu và di chuyển object chạy song song (concurrent) nên giảm tối đa **Stop-the-World (STW)** pause, nhưng nếu bạn tạo hàng nghìn object mỗi frame (**Memory Churn / Thrashing**), GC vẫn phải chạy liên tục gây rớt frame (jank).
- **Native Heap**: Bitmap (từ Android 8.0+ pixel data nằm ở Native Heap nhưng vẫn gắn vòng đời với Java wrapper thông qua `NativeAllocationRegistry`), JNI allocations, WebView.
- **Reference Types**: `Strong` (không bao giờ bị GC) -> `SoftReference` (bị GC khi sắp OOM) -> `WeakReference` (bị GC ngay kỳ GC tiếp theo nếu không còn strong ref) -> `PhantomReference` (theo dõi sau khi object finalized).

### 3.2 Các Memory Leak kinh điển trên Android
1. **Giữ `Activity` Context trong Singleton / static field**: Singleton sống suốt vòng đời Process -> giữ nguyên cây View và toàn bộ Bitmap của Activity đã `finish()`. *(Cách sửa: dùng `applicationContext` cho các dependency sống lâu).*
2. **Non-static Inner Class / Anonymous Runnable / `Handler`**: Giữ tham chiếu ẩn (`this$0`) tới `Activity`. Nếu `Handler.postDelayed(..., 60_000)` chưa chạy xong khi Activity đóng -> Activity bị leak ít nhất 60 giây. *(Cách sửa: `static` class + `WeakReference` hoặc remove callbacks trong `onDestroy`).*
3. **Fragment `ViewBinding` leak**: Lifecycle của `Fragment` dài hơn `Fragment.View` (khi Fragment vào back stack). Nếu không gán `_binding = null` trong `onDestroyView()`, toàn bộ View hierarchy bị giữ lại trong RAM.
4. **Listener / BroadcastReceiver / CoroutineScope không hủy**: Đăng ký listener vào Singleton nhưng quên unregister; dùng `GlobalScope` thay vì `viewModelScope` / `lifecycleScope`.

---

## 4. Multithreading & Concurrency

### 4.1 Android Main Thread: Looper, MessageQueue & Handler
- Một Thread bình thường chạy hết `run()` là kết thúc. Main Thread (`ActivityThread`) chạy một vòng lặp vô hạn `Looper.loop()` để lấy `Message` từ `MessageQueue` ra xử lý tuần tự.
- **Tại sao `Looper.loop()` không làm CPU chạy 100% và gây ANR?**
  - Khi `MessageQueue` rỗng, `nativePollOnce()` gọi Linux **`epoll_wait()`** đưa thread vào trạng thái ngủ (idle/blocked ở kernel), không tiêu tốn CPU. Khi có `Message` mới (từ input, VSYNC, hoặc `Handler.post`), kernel đánh thức thread qua `eventfd`.
  - ANR xảy ra khi **một Message mất quá lâu** (ví dụ > 5 giây cho input event) khiến `Looper` không thể lấy Message tiếp theo.

### 4.2 Java Concurrency Primitives
- **`volatile`**: Đảm bảo **Visibility** (đọc/ghi trực tiếp từ Main Memory, không dùng bản cache cũ của CPU core) và chống instruction reordering; nhưng **KHÔNG đảm bảo Atomicity** (`count++` vẫn bị race condition).
- **`synchronized` / `ReentrantLock`**: Đảm bảo cả Mutual Exclusion (Atomicity) lẫn Visibility (happens-before). `ReentrantLock` linh hoạt hơn (có `tryLock`, timeout, fairness, interruptible).
- **`AtomicInteger` / `AtomicReference`**: Lock-free dựa trên chỉ thị CPU **CAS (Compare-And-Swap)** — nhanh hơn lock khi mức độ tranh chấp (contention) thấp/trung bình.
- **Deadlock**: Xảy ra khi thỏa mãn đủ 4 điều kiện Coffman (Mutual Exclusion, Hold and Wait, No Preemption, Circular Wait). Cách phòng tránh phổ biến nhất: **Lock Ordering** (luôn acquire các lock theo cùng một thứ tự cố định).

### 4.3 Kotlin Coroutines & Flow
- **Structured Concurrency**: Mọi coroutine phải chạy trong một `CoroutineScope`. Cha chờ tất cả con hoàn thành; khi cha bị hủy, toàn bộ con tự động bị hủy theo.
- **`Job` vs `SupervisorJob`**:
  - `Job`: Một coroutine con ném exception (không phải `CancellationException`) sẽ làm **hủy cha và hủy toàn bộ các coroutine anh em khác**.
  - `SupervisorJob`: Lỗi ở một coroutine con **không ảnh hưởng** đến cha và các con khác (rất quan trọng trong `viewModelScope`, vốn dùng `SupervisorJob()`).
- **Cooperative Cancellation**:
  - Gọi `job.cancel()` chỉ chuyển trạng thái sang *Cancelling*. Nếu coroutine đang chạy vòng lặp tính toán nặng không gọi hàm `suspend`, nó sẽ **không dừng** trừ khi bạn kiểm tra `isActive` hoặc gọi `ensureActive()` / `yield()`.
  - **Bẫy cực hay gặp**: `catch (e: Exception)` sẽ nuốt mất `CancellationException` và phá vỡ Structured Concurrency! Luôn rethrow `CancellationException` hoặc bắt ngoại lệ cụ thể.
- **Dispatchers**:
  - `Dispatchers.Main` / `Main.immediate`: UI thread (`Main.immediate` chạy ngay không cần post lại qua `Handler` nếu đã đang ở Main Thread).
  - `Dispatchers.Default`: CPU-bound work (thread pool mặc định = số CPU cores, tối thiểu 2).
  - `Dispatchers.IO`: Blocking I/O work (mặc định tối đa 64 threads, chia sẻ thread pool với `Default` để giảm context switching khi chuyển giữa `Default` và `IO`).
- **Flow**:
  - **Cold Flow** (`flow { }`): Chỉ chạy khi có collector; mỗi collector tạo một luồng thực thi độc lập.
  - **Hot Flow** (`StateFlow`, `SharedFlow`): Tồn tại độc lập với collector. `StateFlow` luôn có giá trị ban đầu, conflate (chỉ giữ giá trị mới nhất) và dùng `equals` để bỏ qua giá trị trùng lặp.
  - **Lifecycle-aware collection**: Trên UI luôn dùng `repeatOnLifecycle(Lifecycle.State.STARTED)` hoặc `collectAsStateWithLifecycle()` để tránh tiêu tốn tài nguyên khi app xuống background.

---

## 5. Câu Hỏi Tự Kiểm Tra (Android)
1. So sánh sự khác nhau giữa `launch` và `async` khi xảy ra exception bên trong `coroutineScope { }` và `supervisorScope { }`.
2. Giải thích tại sao `Dispatchers.IO` và `Dispatchers.Default` lại dùng chung một thread pool ở tầng nội bộ của Kotlinx Coroutines.
3. Nếu một màn hình đang dùng `RecyclerView` hiển thị nhiều ảnh độ phân giải cao (4000x3000) và bị crash `OutOfMemoryError`, bạn xử lý từng bước ra sao?
