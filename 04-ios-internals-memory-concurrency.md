# Bài 04: Chuyên Sâu iOS — Internals, Memory Management & Concurrency

## Mục tiêu bài học
- Hiểu sâu tầng Runtime của Swift & Objective-C (Value vs Reference, Method Dispatch, Memory Layout, Obj-C Messaging).
- Nắm vững kiến trúc iOS SDK: App Lifecycle, Core Animation Render Pipeline, RunLoop và App Launch (dyld).
- Làm chủ **ARC**, nhận diện & phá vỡ mọi dạng **Retain Cycle**, hiểu cơ chế Jetsam/Memory Footprint.
- Thành thạo cả **GCD / OperationQueue** lẫn **Swift Concurrency (`async/await`, `Actor`, `Sendable`)**.

---

## 1. Swift & Objective-C Runtime Fundamentals

### 1.1 Value Types vs Reference Types & Copy-on-Write (CoW)
- **Value Types (`struct`, `enum`, `tuple`)**:
  - Sao chép theo giá trị (mỗi biến sở hữu một bản độc lập -> an toàn mặc định với multithreading, không có retain cycle giữa các struct thuần túy).
  - Thường cấp phát trên **Stack** (rất nhanh, không tốn ARC overhead), *nhưng* lưu ý: một `struct` vẫn có thể nằm trên **Heap** nếu nó là property của một `class`, bị capture bởi escaping closure, hoặc được bọc trong Existential Container (`any Protocol`) lớn hơn 3 words (24 bytes).
- **Copy-on-Write (CoW)**: `Array`, `Dictionary`, `Set`, `String` là `struct` nhưng dữ liệu thực sự nằm trên Heap buffer. Khi bạn gán `var b = a`, Swift chưa copy dữ liệu ngay; chỉ khi `b` bị mutate và `isKnownUniquelyReferenced(&storage)` trả về `false`, Swift mới cấp phát buffer mới và copy.
- **Reference Types (`class`, `actor`, closures)**: Cấp phát trên Heap, quản lý bằng ARC.

### 1.2 Method Dispatch (Yếu tố cốt lõi về hiệu năng Swift)
1. **Static / Direct Dispatch** (Nhanh nhất, cho phép compiler inline): Áp dụng cho `struct`, `enum`, `final class`, `private` methods, `static` methods, và protocol extensions (nếu method không khai báo trong protocol requirement).
2. **Table Dispatch (V-Table / Witness Table)**:
   - `class` (non-final): Dùng **V-Table** để hỗ trợ kế thừa và override.
   - `protocol` (`any P` — Existential): Dùng **Protocol Witness Table (PWT)** + Existential Container (có overhead boxing/indirection). Dùng Generics (`some P` / `<T: P>`) giúp compiler thực hiện **Specialization** -> chuyển về Static Dispatch!
3. **Message Dispatch (`objc_msgSend`)** (Linh hoạt nhất, chậm nhất):
   - Áp dụng cho `@objc dynamic` và Objective-C. Tra cứu method qua con trỏ `isa` -> method cache -> method list của class -> superclass -> Dynamic Method Resolution -> Message Forwarding.
   - Là nền tảng của **KVO** và **Method Swizzling**.

---

## 2. iOS SDK & App Internals

### 2.1 App Launch & Linking (Pre-main vs Post-main)
- **Pre-main time** (trước khi vào `main()` / `@main`):
  1. **dyld** load Mach-O executable và tất cả dynamic libraries (`.dylib` / dynamic frameworks).
  2. **Rebase & Bind** (fixup pointers do ASLR — Address Space Layout Randomization).
  3. **Obj-C setup**: Đăng ký class, category, selector uniquing.
  4. **Initializers**: Chạy `+load` (Obj-C) và C++ static initializers.
  - *Bài học tối ưu*: Giảm số lượng dynamic frameworks (chuyển sang static frameworks hoặc mergeable libraries), tuyệt đối tránh làm việc nặng trong `+load`.
- **Post-main time**: Từ `didFinishLaunchingWithOptions` đến khi frame đầu tiên render xong.

### 2.2 Rendering Pipeline (UIKit & Core Animation)
- **`UIView` vs `CALayer`**: `UIView` là lớp bọc quản lý layout và touch events (`UIResponder`); `CALayer` mới là đối tượng thực sự giữ nội dung đồ họa (backing store) và gửi sang **Render Server** (một system process riêng biệt gọi là `backboardd`).
- **Chu kỳ render 1 frame (16.6ms @ 60Hz / 8.3ms @ 120Hz ProMotion)**:
  1. **Layout**: `layoutSubviews()`, cập nhật Auto Layout constraints.
  2. **Display**: `draw(_:)`, vẽ text/Core Graphics vào backing store.
  3. **Prepare**: Giải mã ảnh (Image decoding — **rất nặng nếu làm trên Main Thread!**).
  4. **Commit**: Đóng gói layer tree gửi qua IPC sang Render Server để GPU render.
- **Off-screen Rendering**: Khi GPU không thể vẽ trực tiếp vào framebuffer mà phải tạo một buffer trung gian (tốn RAM + context switch GPU). Nguyên nhân phổ biến: `shadow` không set `shadowPath`, `layer.mask`, `shouldRasterize = true` dùng sai chỗ, hoặc `cornerRadius` + `masksToBounds = true` trên một số cấu hình phức tạp.

### 2.3 RunLoop
- Mỗi `Thread` có tối đa 1 `RunLoop` (Main Thread luôn có RunLoop chạy sẵn; background thread mặc định không bật).
- RunLoop dùng `mach_msg()` đưa thread vào trạng thái ngủ khi không có sự kiện (Input Sources / Timer Sources) -> tiết kiệm pin & CPU.
- **Bẫy kinh điển (`RunLoop.Mode`)**: Khi user đang scroll `UIScrollView`, Main RunLoop chuyển từ `.default` sang `.tracking`. Một `Timer` gắn ở mode `.default` sẽ bị **tạm dừng** khi user đang kéo scroll; muốn timer vẫn chạy phải add vào `.common` mode.

---

## 3. Memory Management (ARC)

### 3.1 Cơ chế ARC & Side Tables
- ARC (Automatic Reference Counting) là cơ chế quản lý bộ nhớ **compile-time**: compiler tự động chèn lệnh `retain` / `release` vào đúng vị trí, không có Garbage Collector pause như JVM.
- **`strong`**: Tăng strong reference count.
- **`weak`**: Không giữ object sống; khi object bị deallocate, runtime tự động set biến `weak` về `nil` (Zeroing Weak Reference). Từ Swift 4+, `weak` trỏ vào một **Side Table** nên bộ nhớ của object có thể giải phóng ngay phần lớn khi strong count = 0, còn side table chỉ giải phóng khi weak count = 0.
- **`unowned`**: Không tăng strong count và không cần optional; **crash ngay lập tức** nếu truy cập sau khi object đã bị dealloc. Chỉ dùng khi chắc chắn 100% vòng đời của object bị tham chiếu >= vòng đời của object đang giữ nó.

### 3.2 Retain Cycles & Cách Phá Vỡ
1. **Closures**: Closure là reference type và mặc định **capture strong** các biến nó sử dụng.
   - *Non-escaping closure* (như `Array.map`, `UIView.animate`): Chạy xong ngay trong hàm -> không tạo retain cycle vĩnh viễn.
   - *Escaping closure* (network callback, lưu vào property): Phải dùng `[weak self]` để phá vỡ chu trình `self -> closure -> self`.
2. **Delegate**: Luôn khai báo `weak var delegate: SomeDelegate?` (protocol phải kế thừa `AnyObject`).
3. **`Timer` & `NotificationCenter`**: `Timer.scheduledTimer` giữ strong reference tới `target` cho tới khi `invalidate()` được gọi -> dùng block-based API với `[weak self]`.
4. **Struct chứa Class**: Dù `struct` là value type, nếu bên trong nó giữ property là `class` (hoặc closure) và `class` đó lại giữ `struct` (qua một class bọc ngoài) thì vẫn có thể tạo retain cycle.

### 3.3 Memory Footprint & Jetsam
- iOS không có swap file trên ổ cứng như macOS (chỉ có compressed memory). Khi tổng **Dirty Memory** (heap allocations, decoded images, frameworks data) vượt ngưỡng của thiết bị, **Jetsam** sẽ kill app ngay lập tức (**OOM / FOOM — Foreground Out Of Memory**).
- Dùng **`@autoreleasepool { }`** trong các vòng lặp lớn có gọi API Objective-C / Foundation (ví dụ decode hàng trăm ảnh `UIImage`) để giải phóng bộ nhớ tạm ngay sau mỗi vòng lặp thay vì chờ hết chu kỳ RunLoop.

---

## 4. Multithreading & Concurrency

### 4.1 GCD (Grand Central Dispatch) & OperationQueue
- **Serial vs Concurrent Queue** kết hợp **Sync vs Async**:
  - **Deadlock kinh điển**: Gọi `DispatchQueue.main.sync { }` khi đang ở trên Main Thread (hoặc gọi `serialQueue.sync` từ chính `serialQueue` đó).
- **Thread Explosion**: GCD có giới hạn thread pool (~64 threads). Nếu bạn dispatch hàng loạt tác vụ blocking (chờ lock, chờ I/O, `DispatchSemaphore.wait()`) vào concurrent queue, GCD sẽ liên tục tạo thêm thread mới -> tốn RAM (mỗi stack thread ~512KB), context switching nặng, dễ gây watchdog hang.
- **Priority Inversion**: Một thread QoS thấp đang giữ lock mà thread QoS cao (`.userInteractive`) cần -> OS phải nâng tạm quyền ưu tiên (chỉ hoạt động tốt với lock có hỗ trợ priority inheritance như `os_unfair_lock`, `NSLock`, `DispatchQueue.sync`; **không hoạt động với `DispatchSemaphore`** vì semaphore không có khái niệm "owner").
- **Synchronization**: `DispatchBarrier` (Reader-Writer lock trên custom concurrent queue), `NSLock`, `os_unfair_lock`, `OSAllocatedUnfairLock` (iOS 16+).
- **`OperationQueue`**: Xây dựng trên GCD, mạnh hơn khi cần **Dependencies** giữa các task, **Cancellation**, **KVO state**, và giới hạn `maxConcurrentOperationCount`.

### 4.2 Swift Concurrency (`async/await`, `Actor`, `Sendable`)
- **Cooperative Thread Pool**:
  - Swift Concurrency chỉ tạo số lượng thread xấp xỉ **số CPU cores** -> triệt tiêu hoàn toàn Thread Explosion và giảm tối đa context switching.
  - **Quy tắc vàng**: Không bao giờ gọi hàm blocking (như `sleep()`, `semaphore.wait()`, synchronous file/network I/O nặng) bên trong Swift Concurrency task vì nó sẽ làm tắc nghẽn cooperative thread pool!
- **Structured vs Unstructured Concurrency**:
  - Structured: `async let`, `withTaskGroup` — tự động quản lý vòng đời, lan truyền cancellation và priority.
  - Unstructured: `Task { }` (kế thừa actor context & priority hiện tại), `Task.detached { }` (không kế thừa gì). Lưu ý: phải tự giữ `Task` handle để `cancel()` khi view biến mất (ví dụ trong `deinit` hoặc `.task` modifier của SwiftUI).
- **Actor & Actor Reentrancy (Câu hỏi Senior cực kỳ hay gặp!)**:
  - `actor` bảo vệ mutable state khỏi **Data Race** bằng cách chỉ cho phép 1 task truy cập state tại một thời điểm.
  - **Bẫy Actor Reentrancy**: Mỗi khi code bên trong actor gặp từ khóa `await`, actor **tạm nhường quyền thực thi (suspend)** và cho phép một caller khác đi vào actor đó! Do đó, trạng thái của actor **có thể đã thay đổi** sau khi `await` kết thúc.
  - *Ví dụ kinh điển*: Một `ImageCache` actor kiểm tra `if let img = cache[url] { return img }`, sau đó `let img = await download(url)`. Nếu 2 caller gọi cùng lúc cho cùng 1 URL, cả 2 đều thấy cache trống và tải ảnh 2 lần!
  - *Cách xử lý*: Lưu trữ **in-flight `Task`** trong dictionary (`enum CacheEntry { case inProgress(Task<UIImage, Error>), case ready(UIImage) }`) trước khi `await`.
- **`@MainActor` & `Sendable`**:
  - `@MainActor` đảm bảo code chạy trên Main Thread.
  - `Sendable` đánh dấu một kiểu dữ liệu an toàn khi truyền qua ranh giới concurrency (giữa các actor/task) — giúp compiler phát hiện Data Race ngay lúc compile (Swift 6 strict concurrency).

---

## 5. Câu Hỏi Tự Kiểm Tra (iOS)
1. Tại sao `DispatchSemaphore` lại dễ gây Priority Inversion hơn `NSLock` hay `os_unfair_lock`?
2. Giải thích **Actor Reentrancy** và viết pseudo-code giải quyết bài toán deduplicate request (tải ảnh hoặc refresh token) bằng `actor`.
3. Tại sao một `struct` trong Swift đôi khi vẫn tốn chi phí cấp phát trên Heap và ARC retain/release?
