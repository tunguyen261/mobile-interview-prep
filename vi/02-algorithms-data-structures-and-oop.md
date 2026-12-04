# Bài 02: Algorithms, Data Structures & OOP

## Mục tiêu bài học
- Hệ thống hóa các cấu trúc dữ liệu và mẫu thuật toán (patterns) có tỷ lệ xuất hiện cao nhất trong phỏng vấn Mobile Engineer.
- Nắm vững các bài toán DSA gắn liền với hệ thống Mobile (LRU Cache, Trie, Rate Limiter, Diffing).
- Hiểu sâu OOP, SOLID và các Design Patterns ở góc độ ứng dụng thực tế chứ không học thuộc lòng lý thuyết.

---

## 1. Data Structures & Algorithms (DSA)

### 1.1 Độ phức tạp cần nhớ nhanh (Big-O Cheat Sheet)

| Cấu trúc dữ liệu | Truy cập (Access) | Tìm kiếm (Search) | Chèn (Insert) | Xóa (Delete) | Ghi chú thực tế |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Dynamic Array** (`ArrayList`/`Array`) | $O(1)$ | $O(N)$ | $O(1)$ amortized cuối / $O(N)$ giữa | $O(N)$ | Cache-friendly (nằm liên tiếp trong RAM) |
| **Linked List** | $O(N)$ | $O(N)$ | $O(1)$ nếu có con trỏ node | $O(1)$ nếu có con trỏ node | Dùng trong LRU Cache (Doubly Linked List) |
| **Hash Map / Dictionary** | N/A | $O(1)$ avg / $O(N)$ worst | $O(1)$ avg | $O(1)$ avg | Hiểu load factor, rehashing, hash collision |
| **Binary Heap (PriorityQueue)** | $O(1)$ peek | $O(N)$ | $O(\log N)$ | $O(\log N)$ | Top-K elements, Task Scheduler, Dijkstra |
| **Balanced BST** (`TreeMap`) | N/A | $O(\log N)$ | $O(\log N)$ | $O(\log N)$ | Duy trì thứ tự sắp xếp, range query |
| **Trie (Prefix Tree)** | N/A | $O(L)$ ($L$: độ dài từ) | $O(L)$ | $O(L)$ | Autocomplete, search bar, routing |

### 1.2 8 Mẫu Thuật Toán Trọng Tâm Cần Thành Thạo

1. **Two Pointers & Sliding Window**:
   - Dùng cho bài toán mảng/chuỗi con liên tiếp (Longest Substring Without Repeating Characters, Minimum Window Substring, Container With Most Water).
2. **HashMap / Frequency Counting**:
   - Đánh đổi không gian lấy thời gian ($O(N^2) \rightarrow O(N)$): Two Sum, Group Anagrams, Subarray Sum Equals K (kết hợp Prefix Sum).
3. **Stack & Monotonic Stack**:
   - Valid Parentheses, Min Stack, Daily Temperatures, Largest Rectangle in Histogram.
4. **Binary Search (và Binary Search on Answer)**:
   - Không chỉ tìm kiếm trên mảng đã sắp xếp, mà còn tìm giá trị tối ưu trên một không gian đơn điệu (Koko Eating Bananas, Capacity To Ship Packages).
5. **Tree & Graph Traversal (BFS / DFS)**:
   - BFS (Queue): Tìm đường đi ngắn nhất trên đồ thị không trọng số, duyệt theo tầng (Level Order).
   - DFS (Recursion / Stack): Duyệt cây (Pre/In/Post-order), tìm thành phần liên thông (Number of Islands), phát hiện chu trình.
   - **Topological Sort (Kahn's Algorithm)**: Cực kỳ liên quan tới bài toán **Dependency Resolution / Task Execution Order** (ví dụ: thứ tự khởi tạo module hoặc OperationQueue dependencies).
6. **Heap / Priority Queue**:
   - Merge K Sorted Lists, Top K Frequent Elements, Find Median from Data Stream (2 Heaps).
7. **Union-Find (Disjoint Set Union - DSU)**:
   - Kiểm tra kết nối động, gộp nhóm, phát hiện chu trình trên đồ thị vô hướng (nhớ dùng Path Compression + Union by Rank).
8. **Dynamic Programming (DP) căn bản**:
   - Hiểu cách xác định State, Transition Formula và Base Case: Climbing Stairs, House Robber, Coin Change, Longest Increasing Subsequence (LIS), Edit Distance.

### 1.3 Bài Toán DSA Gắn Với Thực Tế Mobile

#### Bài toán kinh điển #1: Thiết kế LRU Cache ($O(1)$ cho cả `get` và `put`)
- **Ý tưởng**: Kết hợp **HashMap** (trỏ từ `key` -> `Node` để tìm kiếm $O(1)$) và **Doubly Linked List** (đưa node vừa dùng lên đầu và xóa node ở cuối trong $O(1)$).
- **Câu hỏi mở rộng (Follow-up hay gặp ở mức Senior)**:
  - Làm sao biến LRU Cache thành **thread-safe**? (Dùng `ReentrantReadWriteLock` / `synchronized` trên Android; `NSLock` / `os_unfair_lock` hoặc `actor` trên iOS). Lưu ý: ngay cả hàm `get()` cũng thay đổi thứ tự Doubly Linked List nên `get()` thực chất là thao tác *ghi* vào cấu trúc dữ liệu -> ReadWriteLock không giúp nhiều nếu mỗi `get` đều phải lock write!
  - Nếu tính theo **byte size** (ví dụ Image Cache 50MB) thay vì số lượng item thì sửa thế nào?

#### Bài toán kinh điển #2: Debounce / Throttle & Rate Limiter
- **Token Bucket** hoặc **Sliding Window Log/Counter** để giới hạn số request gửi lên server hoặc số sự kiện analytics.

#### Bài toán kinh điển #3: View Tree Traversal & Diffing
- Tìm **Lowest Common Ancestor (LCA)** của 2 `UIView` / `View` trong cây giao diện.
- Hiểu tư duy của **Myers Diff Algorithm** (đằng sau `DiffUtil` của RecyclerView và `CollectionDifference` của Swift).

---

## 2. OOP & SOLID Principles Thực Chiến

### 2.1 4 Trụ Cột OOP (Góc nhìn sâu hơn mức cơ bản)
- **Encapsulation**: Che giấu trạng thái nội bộ để đảm bảo *invariant* (tính bất biến hợp lệ). Ví dụ: Expose `StateFlow` (read-only) thay vì `MutableStateFlow`.
- **Abstraction**: Tập trung vào *hành vi* (contract/protocol/interface) thay vì cách cài đặt.
- **Inheritance vs Composition**:
  - Kế thừa tạo ra **tight coupling** (Fragile Base Class Problem: sửa `BaseActivity`/`BaseViewController` dễ làm hỏng hàng loạt màn hình con).
  - **Ưu tiên Composition over Inheritance**: Tách tính năng dùng chung (analytics, loading overlay, permission handler) thành các component nhỏ và gắn vào qua Delegation / Protocol Extension / Decorator.
- **Polymorphism**:
  - Static (Compile-time): Method overloading, Generics.
  - Dynamic (Runtime): Method overriding qua Virtual Table / Witness Table.

### 2.2 SOLID Áp Dụng Vào Code Mobile

| Nguyên tắc | Ý nghĩa cốt lõi | Ví dụ vi phạm & cách sửa trong Mobile |
| :--- | :--- | :--- |
| **S - Single Responsibility** | Một class chỉ nên có **một lý do để thay đổi**. | *Vi phạm*: `ViewController`/`Activity` vừa gọi API, vừa parse JSON, vừa format ngày tháng, vừa vẽ UI. *Sửa*: Tách Repository, Mapper, Formatter, ViewModel. |
| **O - Open/Closed** | Mở để mở rộng, đóng để sửa đổi. | *Vi phạm*: Dùng `when`/`switch` dài dằng dặc để xử lý 10 loại payment method. *Sửa*: Định nghĩa interface `PaymentProcessor`, mỗi phương thức là một implementation riêng. |
| **L - Liskov Substitution** | Class con phải thay thế được class cha mà không làm sai lệch hành vi. | *Vi phạm*: Subclass override một method nhưng ném `UnsupportedOperationException`. *Sửa*: Tách hierarchy hợp lý hơn. |
| **I - Interface Segregation** | Không ép client implement những method không dùng. | *Vi phạm*: 1 interface `MediaPlayer` gồm cả `playAudio()`, `playVideo()`, `downloadOffline()`. *Sửa*: Tách thành `AudioPlayable`, `VideoPlayable`, `Downloadable`. |
| **D - Dependency Inversion** | Module cấp cao không phụ thuộc trực tiếp module cấp thấp; cả hai phụ thuộc vào abstraction. | *Vi phạm*: `FeedViewModel` khởi tạo trực tiếp `RetrofitFeedApi`. *Sửa*: `FeedViewModel` nhận interface `FeedRepository` qua constructor. |

---

## 3. Design Patterns Thực Chiến Trong Mobile

- **Observer**: `Flow`, `LiveData`, `Combine`, `NotificationCenter`, KVO. *(Lưu ý rủi ro: Memory leak nếu quên unsubscribe).*
- **Strategy**: Thay đổi thuật toán linh hoạt ở runtime (ví dụ: chiến lược cache `NetworkFirst`, `CacheFirst`, `CacheOnly`; chiến lược nén ảnh).
- **Adapter**: Chuyển đổi interface không tương thích (ví dụ: bọc SDK tracking bên thứ 3 vào interface `AnalyticsTracker` nội bộ để dễ thay thế sau này).
- **Decorator**: Bổ sung hành vi mà không sửa class gốc (ví dụ: `LoggingHttpClient` bọc ngoài `HttpClient`, `CachingRepository` bọc ngoài `RemoteRepository`).
- **Facade**: Đơn giản hóa một hệ thống con phức tạp thành 1 API gọn gàng (ví dụ: `MediaUploadManager` che giấu bước nén video -> lấy presigned URL -> upload chunk -> retry).
- **Builder**: Khởi tạo object có nhiều tham số tùy chọn (`OkHttpClient.Builder`, `AlertDialog.Builder`).
- **Singleton**: Chỉ dùng khi thực sự cần 1 instance duy nhất và không mang mutable user-session state khó kiểm soát; ưu tiên quản lý qua DI Container thay vì `static getInstance()` cứng để đảm bảo khả năng Unit Test.

---

## 4. Low-Level Design (LLD / OOD) Thực Chiến & Code Smells

Ở mức 3+ năm kinh nghiệm, phỏng vấn OOP thường không hỏi *"4 tính chất OOP là gì?"* mà đưa ra một đề bài thiết kế class/interface trực tiếp (LLD / Object-Oriented Design).

### 4.1 Quy trình giải bài LLD trong 25–30 phút
1. **Chốt Use Cases & Constraints**: Hệ thống cần làm gì? Có cần thread-safe không? Có cần dễ mở rộng nhà cung cấp mới (extensible) không?
2. **Xác định Core Entities & Interfaces**: Tách biệt rõ *dữ liệu* (Models/Value Objects) và *hành vi* (Protocols/Interfaces).
3. **Vẽ quan hệ & Áp dụng SOLID / Patterns**: Ưu tiên Composition, Inject dependencies qua constructor, đặt rõ ranh giới `public`/`internal`/`private`.
4. **Đi qua 1–2 luồng thực thi chính + Edge Cases**: Lỗi mạng, trùng lặp, hủy tác vụ, concurrency.

### 4.2 Ví dụ mẫu: Thiết kế Analytics & Logging SDK nội bộ
- **Yêu cầu**: App gửi event tới nhiều đích (Firebase, Amplitude, Server nội bộ); hỗ trợ lọc/ẩn dữ liệu nhạy cảm (PII); gửi theo lô (batching) khi offline; dễ thêm provider mới mà không sửa code gọi tracking ở màn hình.
- **Thiết kế OOD chuẩn**:
  - `AnalyticsEvent` (Immutable Value Object: `name`, `properties`, `timestamp`).
  - `AnalyticsDestination` (Interface): `track(event)`, `flush()` -> mỗi SDK bên thứ 3 là 1 **Adapter** (`FirebaseDestination`, `ServerDestination`).
  - `EventInterceptor` (Interface — **Chain of Responsibility**): `PiiScrubbingInterceptor`, `CommonMetadataInterceptor` (tự gắn `appVersion`, `osVersion`).
  - `EventBatcher` / `EventStorage` (Interface — **Strategy**): lưu đĩa khi offline, gom batch 50 event hoặc mỗi 60s.
  - `AnalyticsTracker` (**Facade**): điểm giao tiếp duy nhất cho toàn bộ app.

### 4.3 Code Smells phổ biến cần nhận diện khi Review & Refactor
- **God Class / Massive ViewModel**: Class > 500–800 dòng ôm quá nhiều trách nhiệm -> tách theo feature/use-case hoặc delegate.
- **Primitive Obsession**: Dùng `String`/`Int` cho mọi thứ (`userId: String`, `currency: String`, `amount: Double`) dễ truyền nhầm thứ tự -> bọc bằng Value Object / `value class` (`UserId`, `Money`).
- **Feature Envy**: Hàm trong class A liên tục truy cập 5–6 property của class B để tính toán -> nên di chuyển logic đó sang class B.
- **Boolean Flag Explosion**: `loadData(forceRefresh: Boolean, showLoading: Boolean, isFromCache: Boolean)` -> thay bằng Enum/Sealed class rõ nghĩa (`LoadPolicy.CacheFirst`, `LoadPolicy.ForceNetwork`).

---

## 5. Bài Tập Tự Luyện
1. Tự code **LRU Cache** bằng Kotlin hoặc Swift trong vòng 15 phút, đảm bảo $O(1)$ và xử lý hết edge cases (`capacity == 0`, `capacity == 1`, cập nhật key đã tồn tại).
2. Tự code hàm tìm **Lowest Common Ancestor** của 2 node trong cây View (không có con trỏ `parent` và có con trỏ `parent`).
3. Tự thiết kế LLD (các interface & class chính) cho **Notification Manager** (hỗ trợ In-App Banner, Local Notification, Push Notification với mức độ ưu tiên và giới hạn tần suất hiển thị).
4. Lấy một class lớn trong dự án cũ của bạn và chỉ ra 3 điểm vi phạm SOLID / Code Smells cùng cách refactor.
