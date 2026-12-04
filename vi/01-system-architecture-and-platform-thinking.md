# Bài 01: Core System Architecture & Platform-Level Thinking

## Mục tiêu bài học
- Hiểu sâu các mẫu kiến trúc ứng dụng hiện đại và biết chọn đúng kiến trúc theo quy mô dự án.
- Nắm vững tư duy chia module (Modularization) và quản lý Dependency Injection (DI) ở quy mô nhiều lập trình viên.
- Làm chủ khung tư duy **Mobile System Design** cho các bài toán thực tế: Offline-first, Sync Engine, Networking, Real-time và SDK Design.

---

## 1. Kiến Trúc Ứng Dụng (App Architecture)

Ở mức 3+ năm kinh nghiệm, không có kiến trúc nào là "tốt nhất cho mọi dự án" — chỉ có kiến trúc phù hợp nhất với độ phức tạp, quy mô team và vòng đời sản phẩm.

### 1.1 So sánh các Architectural Patterns

| Pattern | Đặc điểm cốt lõi | Ưu điểm | Nhược điểm / Rủi ro |
| :--- | :--- | :--- | :--- |
| **MVVM** | View quan sát (observe) ViewModel qua StateFlow / LiveData / Combine / `@Observable`. | Đơn giản, dễ onboard, được Google & Apple hỗ trợ mạnh. | ViewModel dễ bị phình to ("Massive ViewModel") nếu không tách Domain/UseCase; nhiều state rời rạc dễ gây inconsistent state. |
| **MVI** | **Unidirectional Data Flow (UDF)**: `Intent -> Reducer -> Immutable State -> View`. | Trạng thái UI nhất quán (Single Source of Truth), dễ debug, dễ test & time-travel state. | Boilerplate nhiều hơn; cần cẩn thận với hiệu năng copy/diff object lớn và one-time events (navigation, toast). |
| **Clean Architecture** | Tách 3 lớp: **Presentation -> Domain (Entities, UseCases, Repository Interfaces) <- Data (Impl, API, DB)**. | Độc lập framework, business logic dễ test, dễ thay thế data source. | Over-engineering cho màn hình CRUD đơn giản nếu lạm dụng UseCase rỗng. |
| **VIPER / RIBs** | Tách sâu Routing (Router), Business (Interactor), Presentation (Presenter). | Phù hợp siêu ứng dụng (Uber, Grab) với hàng trăm dev. | Đường cong học tập cao, nhiều file cho một tính năng nhỏ. |

### 1.2 Nguyên tắc thiết kế State Management chuẩn
- **Single Source of Truth (SSOT)**: Dữ liệu hiển thị trên UI nên bắt nguồn từ một nguồn duy nhất (thường là Local DB hoặc immutable UI State).
- **One-time Events (Side Effects)**: Không dùng `SharedFlow`/`Channel` một cách tùy tiện cho UI event nếu có nguy cơ mất event khi UI chưa sẵn sàng; cân nhắc biểu diễn event dưới dạng state (kèm `eventId` đã tiêu thụ).

---

## 2. Modularization (Chia Module Ở Quy Mô Lớn)

Khi app phát triển từ 10 lên 50+ màn hình với 10–20 dev cùng làm việc, monolith sẽ gây ra: **build chậm, merge conflict liên tục, ranh giới code bị phá vỡ**.

### 2.1 Chiến lược chia module phổ biến
```text
app/                      <-- Composition root (nối DI, App startup)
├── feature/
│   ├── auth-api/         <-- Public interface, navigation contract, models
│   ├── auth-impl/        <-- UI, ViewModel, internal data (không expose ra ngoài)
│   ├── feed-api/
│   └── feed-impl/
├── core/
│   ├── network/          <-- HTTP client, interceptors, serialization
│   ├── database/         <-- Room / CoreData / SQLite wrapper
│   ├── design-system/    <-- UI components, theme, typography
│   └── analytics/        <-- Logging, tracking abstraction
```

### 2.2 Tại sao tách `api` và `impl`?
- Nếu `feature-feed` cần mở màn hình của `feature-profile`, nó chỉ phụ thuộc vào `feature-profile-api` (rất nhẹ, ít thay đổi).
- Khi dev sửa code trong `feature-profile-impl`, Gradle/Xcode **không cần biên dịch lại** `feature-feed` -> giảm mạnh incremental build time và tránh circular dependency.

---

## 3. Dependency Injection (DI)

- **Mục đích thực sự của DI**: Không phải để "cho ngầu", mà để **đảo ngược sự phụ thuộc (DIP)**, tách việc *khởi tạo* khỏi việc *sử dụng*, từ đó viết Unit Test với Mock/Fake dễ dàng và quản lý vòng đời (Scope) chặt chẽ.
- **Compile-time DI** (Dagger/Hilt, Needle): Phát hiện thiếu dependency ngay lúc build, hiệu năng runtime tốt; đổi lại tăng thời gian compile (annotation processing / KSP).
- **Runtime / Service Locator DI** (Koin, Swinject, Factory): Setup nhanh, build nhanh; nhưng lỗi thiếu binding chỉ phát hiện ở runtime nếu không viết test kiểm tra graph.
- **Quản lý Scope**:
  - `Singleton / AppScope`: Network client, Database, Analytics.
  - `SessionScope`: User profile, Auth token (phải hủy sạch khi logout!).
  - `Feature / Screen Scope`: ViewModel, UseCase đặc thù màn hình.

---

## 4. Mobile System Design (Platform-Level Thinking)

Khi gặp đề bài System Design (ví dụ: *"Thiết kế News Feed / Chat App / Image Caching Library / Offline-first Notes App"*), hãy đi theo khung **5 bước**:

1. **Làm rõ yêu cầu (Clarify Requirements)**:
   - Functional: Các tính năng cốt lõi (MVP) là gì?
   - Non-functional: Offline support? Real-time latency? Kích thước dữ liệu? Giới hạn pin/RAM/mạng yếu (2G/3G)?
2. **Kiến trúc tổng thể (High-Level Architecture)**:
   - Vẽ luồng dữ liệu: `UI <-> ViewModel <-> Repository <-> (Local DB | Remote API)`.
3. **Thiết kế chi tiết các thành phần khó (Deep Dive)**:
   - Data Schema & Local Storage.
   - Networking & Caching.
   - Concurrency & Threading.
   - Pagination & Sync.
4. **Edge Cases & Reliability**:
   - Mất mạng giữa chừng, app bị OS kill, token hết hạn đồng thời ở 5 request, dữ liệu trùng lặp (idempotency).
5. **Performance & Observability**:
   - Đo lường metric nào? Tối ưu memory/battery/startup ra sao?

### 4.1 Offline-First & Sync Engine
- **Read path**: UI luôn đọc từ Local DB (reactive stream). Khi có mạng, Repository gọi API và ghi đè/merge vào DB -> UI tự cập nhật.
- **Write path (Optimistic UI)**:
  1. Ghi thao tác vào Local DB kèm trạng thái `PENDING_SYNC` và một `local_id` / `idempotency_key` (UUID).
  2. UI hiển thị ngay kết quả cho người dùng.
  3. Background Sync Worker (WorkManager / `BGProcessingTask`) gửi lên server theo thứ tự (FIFO queue).
  4. Nếu lỗi tạm thời (5xx, timeout): Retry theo **Exponential Backoff + Jitter**.
  5. **Conflict Resolution**: Last-Write-Wins (dựa trên server timestamp/version), hoặc Field-level Merge, hoặc hỏi người dùng (CRDT cho app cộng tác).

### 4.2 Networking Layer Chuẩn Production
- **Token Refresh Race Condition**: Giả sử 5 API gọi song song cùng nhận `401 Unauthorized`. Nếu không đồng bộ hóa, app sẽ gọi `/refresh-token` 5 lần (có thể làm token bị revoke trên server).
  - *Giải pháp*: Dùng **Mutex / Lock / Serial Queue** trong Authenticator/Interceptor. Request đầu tiên khóa lại và gọi refresh; 4 request còn lại chờ lấy token mới rồi retry.
- **Pagination**:
  - **Offset-based** (`?page=2&limit=20`): Dễ làm nhưng bị trùng/lệch item khi feed có bài mới chèn vào đầu.
  - **Cursor-based** (`?after=cursor_xyz&limit=20`): Ổn định cho real-time feed, hiệu năng DB tốt hơn.
- **Protocol**: REST (JSON) cho CRUD phổ biến; GraphQL khi client cần gom nhiều nguồn và tránh over-fetching; gRPC / Protobuf khi cần payload nhỏ, tốc độ cao; WebSocket / SSE cho real-time chat/ticker.

### 4.3 Tư duy thiết kế SDK / Platform Library
Nếu bạn làm ở team Platform/Core cung cấp SDK cho các team tính năng khác:
- **API Surface tối giản**: Ẩn toàn bộ implementation detail (`internal`/`private`), chỉ expose interface rõ ràng.
- **Backward Compatibility**: Không phá vỡ public signature; dùng `@Deprecated` với lộ trình migration rõ ràng.
- **Zero-crash & Isolation**: Bắt lỗi nội bộ trong SDK, không để lỗi của SDK làm crash host app; không chiếm dụng Main Thread của host app; hạn chế kéo theo transitive dependencies nặng (tránh xung đột version).

---

## 5. Bài Tập Tự Luyện
1. Hãy tự vẽ kiến trúc cho **một thư viện Image Loader** (tương tự Glide/SDWebImage): 3 tầng cache (Memory LRU -> Disk -> Network), hủy request khi cell bị recycle, xử lý khi 2 `ImageView` cùng load 1 URL (request deduplication), và downsample ảnh.
2. Mô tả cách bạn xử lý **logout** một cách an toàn: hủy toàn bộ in-flight network requests, xóa session-scoped objects, xóa cache/DB nhạy cảm và điều hướng về màn hình Login mà không gây crash hay leak dữ liệu sang tài khoản kế tiếp.
