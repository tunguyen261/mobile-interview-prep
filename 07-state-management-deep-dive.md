# Bài 07: Quản Lý State Chuyên Sâu (State Management Deep-Dive)

## Mục tiêu bài học
- Phân loại đúng các tầng State trong ứng dụng Mobile để tránh "state hỗn loạn" (impossible states).
- Nắm vững **Unidirectional Data Flow (UDF)**, cách xử lý **One-time Events (Side Effects)** an toàn và **Process Death / State Restoration**.
- Tránh các bẫy quản lý state kinh điển trên Declarative UI (**Jetpack Compose** và **SwiftUI**).

---

## 1. Phân Loại State Trong Ứng Dụng Mobile

Một lỗi rất phổ biến là nhét tất cả mọi thứ vào 1 chỗ (hoặc phân tán ra quá nhiều biến rời rạc). Hãy tách bạch **4 loại state**:

1. **Domain / Business State (SSOT)**: Dữ liệu cốt lõi của ứng dụng (User profile, danh sách đơn hàng, giỏ hàng). Thường sống ở **Repository / Local DB / Session Store** và được chia sẻ giữa nhiều màn hình.
2. **Screen UI State**: Trạng thái hiển thị của 1 màn hình cụ thể (`Loading`, `Content(items, filter)`, `Error(message)`). Sống ở **ViewModel / Store**.
3. **Local UI / Ephemeral State**: Trạng thái giao diện thuần túy không ảnh hưởng business logic (vị trí scroll, tab đang chọn, tooltip đang mở, animation progress). Sống ngay trong **UI / Composable / SwiftUI View** (hoặc UI State Holder).
4. **Navigation State**: Back stack, deep link pending, modal/sheet đang hiển thị.

---

## 2. Thiết Kế State Không Thể Rơi Vào Trạng Thái Bất Hợp Lệ

### Anti-pattern: Nhiều cờ Boolean rời rạc
```kotlin
// XẤU: Có thể xảy ra isLoading = true CÙNG LÚC với errorMessage != null và items không rỗng!
data class BadUiState(
    val isLoading: Boolean = false,
    val items: List<Item> = emptyList(),
    val errorMessage: String? = null
)
```

### Best Practice: Modeling bằng Sealed Interface / Swift Enum (Make Illegal States Unrepresentable)
```kotlin
// TỐT: Mỗi thời điểm chỉ tồn tại ĐÚNG 1 trạng thái hợp lệ
sealed interface FeedUiState {
    data object Loading : FeedUiState
    data class Success(
        val items: List<Item>,
        val isRefreshing: Boolean = false,
        val paginationError: String? = null
    ) : FeedUiState
    data class Error(val message: String, val canRetry: Boolean) : FeedUiState
}
```
*(Trên Swift dùng `enum FeedUiState { case loading; case success(...); case error(...) }` tương tự).*

### Nguyên tắc vàng với State
- **Immutability**: State luôn là immutable (`data class` với `val` / `struct` với `let`). Mọi cập nhật đều đi qua hàm reducer/copy nguyên tử (ví dụ `_uiState.update { it.copy(...) }` trên Kotlin `MutableStateFlow` để tránh race condition khi nhiều coroutine cùng cập nhật state!).
- **Derived State (Tránh nhân bản state)**: Nếu `totalPrice` có thể tính từ `cartItems`, **đừng lưu `totalPrice` thành một biến state riêng** vì rất dễ bị lệch (out of sync). Hãy tính động (computed property / `derivedStateOf`).

---

## 3. Bài Toán Khó: One-Time Events (Side Effects)

Làm sao xử lý các sự kiện chỉ xảy ra 1 lần như: **Hiển thị Toast/Snackbar, Điều hướng sang màn hình khác, Mở dialog xác nhận**?

| Cách làm | Cơ chế | Rủi ro / Nhược điểm |
| :--- | :--- | :--- |
| **`SharedFlow(replay = 0)`** | Phát sự kiện cho collector đang lắng nghe. | **Mất sự kiện (Dropped event)** nếu phát đúng lúc UI vừa vào background / đang xoay màn hình. |
| **`Channel(BUFFERED)`** | Đảm bảo gửi tới đúng 1 consumer. | Nếu UI chết giữa chừng khi đang tiêu thụ hoặc có >1 collector, hành vi khó lường; vẫn tồn tại khe hở nhỏ với lifecycle. |
| **Event-as-State (Khuyến nghị của Google)** | Đưa event vào trong `UiState` (ví dụ `val userMessages: List<UserMessage>` kèm `id`), UI hiển thị xong thì gọi `onMessageShown(id)` để ViewModel xóa khỏi state. | Thêm chút boilerplate nhưng **100% không bao giờ mất sự kiện** và luôn nhất quán qua configuration change. |

---

## 4. Process Death & State Restoration

Một ứng viên 3+ năm kinh nghiệm **phải phân biệt rõ** giữa Configuration Change và Process Death:
- **Khi app ở background và OS thu hồi RAM (Process Death)**: Toàn bộ object trong RAM (ViewModel, Singleton, in-memory cache) đều bị hủy. Khi user quay lại app từ Recent Apps, OS dựng lại màn hình gần nhất.
- **Cần lưu những gì để khôi phục?**
  - **Không lưu toàn bộ danh sách 500 items vào `Bundle`/`SavedStateHandle`** (vì giới hạn Binder ~1MB -> `TransactionTooLargeException`!).
  - **Chỉ lưu các tham số định danh nhỏ**: `productId`, `searchQuery`, `selectedTab`, `draftText`, `filterId` vào `SavedStateHandle` / `rememberSaveable` (Android) hoặc `@SceneStorage` / `NSUserActivity` (iOS). Dữ liệu nặng lấy lại từ Local DB hoặc gọi lại API.

---

## 5. Bẫy Quản Lý State Trên Declarative UI

### 5.1 Jetpack Compose (Android)
- **State Hoisting**: Đẩy state lên tổ tiên chung thấp nhất cần dùng, truyền xuống `(state, onEvent)` để Composable trở nên stateless, dễ preview và dễ test.
- **Recomposition Scope & Reading State Late**:
  - Đọc giá trị `scrollState.value` ở tầng cao sẽ khiến toàn bộ màn hình recompose ở mỗi pixel kéo!
  - *Cách sửa*: Dùng **lambda modifier** (`Modifier.offset { IntOffset(0, scrollState.value) }`) để trì hoãn việc đọc state xuống tận pha **Layout/Draw**, bỏ qua hoàn toàn pha Composition.
- **`derivedStateOf`**: Khi state thay đổi tần suất cao (ví dụ `firstVisibleItemIndex`), nhưng UI chỉ cần 1 boolean `showScrollToTopButton = index > 0`, hãy bọc trong `remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }` để chỉ recompose khi boolean thực sự đổi `true <-> false`.
- **Lifecycle-aware collection**: Luôn dùng `collectAsStateWithLifecycle()` thay vì `collectAsState()` để tự dừng lắng nghe Flow khi app xuống background.

### 5.2 SwiftUI (iOS)
- **Observation (`@Observable` - iOS 17+ vs `ObservableObject`)**:
  - `ObservableObject` + `@Published` phát tín hiệu cho *toàn bộ* View đang observe mỗi khi *bất kỳ* property `@Published` nào thay đổi.
  - `@Observable` (Observation framework) theo dõi chính xác **property nào thực sự được đọc trong `body`** -> giảm mạnh số lần re-render thừa.
- **Vòng đời `@State` / `@StateObject` vs `@ObservedObject`**:
  - View sở hữu (tạo ra) object phải dùng `@State` (với `@Observable`) hoặc `@StateObject` (với `ObservableObject`). Nếu dùng nhầm `@ObservedObject` cho object được khởi tạo bên trong View, mỗi lần parent re-render thì ViewModel sẽ bị **khởi tạo lại và mất sạch state**!
- **Structural Identity vs Explicit Identity (`id`)**: Thay đổi `.id(...)` một cách tùy tiện sẽ ép SwiftUI **hủy hoàn toàn** View cũ (mất hết `@State` và animation) và tạo lại từ đầu.

---

## 6. Câu Hỏi Tự Kiểm Tra
1. Tại sao dùng `_uiState.value = _uiState.value.copy(...)` trên nhiều coroutine song song lại có thể bị mất dữ liệu (lost update), còn `_uiState.update { it.copy(...) }` thì không?
2. Giải thích cách bạn test kịch bản **Process Death** trên Android (hoặc State Restoration trên iOS) và xử lý màn hình Checkout khi app bị OS kill lúc user chuyển sang app ngân hàng lấy mã OTP.
3. Trong Jetpack Compose / SwiftUI, bạn phát hiện 1 màn hình bị re-render 60 lần/giây dù dữ liệu không đổi. Bạn chẩn đoán và sửa bằng cách nào?
