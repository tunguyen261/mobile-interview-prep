# Lesson 07: State Management Deep Dive

## Learning Objectives
- Classify the 4 layers of state in a mobile app to prevent scattered, inconsistent UI states.
- Master **Unidirectional Data Flow (UDF)**, safe **One-Time Events (Side Effects)**, and **Process Death / State Restoration**.
- Avoid classic Declarative UI state pitfalls in **Jetpack Compose** and **SwiftUI**.

---

## 1. The 4 Layers of Mobile App State

A common source of bugs is dumping every variable into one giant bucket — or scattering interdependent flags everywhere. Separate state cleanly into **4 layers**:

1. **Domain / Business State (SSOT)**: Authoritative app data (user profile, cart, orders). Lives in **Repositories / Local DB / Session Stores** and is shared across screens.
2. **Screen UI State**: What a single screen renders right now (`Loading`, `Content(items, filter)`, `Error(message)`). Lives in **ViewModel / Store**.
3. **Local / Ephemeral UI State**: Pure presentation state irrelevant to business logic (scroll position, expanded accordion, tooltip visibility, animation state). Lives inside the **UI / Composable / SwiftUI View** (or a UI State Holder).
4. **Navigation State**: Back stack, pending deep links, presented sheets/modals.

---

## 2. Make Illegal States Unrepresentable

### Anti-Pattern: Independent Mutable Booleans
```kotlin
// BAD: Can end up with isLoading = true AND errorMessage != null AND non-empty items simultaneously!
data class BadUiState(
    val isLoading: Boolean = false,
    val items: List<Item> = emptyList(),
    val errorMessage: String? = null
)
```

### Best Practice: Sum Types (`sealed interface` / Swift `enum`)
```kotlin
// GOOD: Exactly one mutually exclusive valid state at any point in time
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
*(In Swift, model identically with `enum FeedUiState { case loading; case success(...); case error(...) }`.)*

### Golden Rules of State
- **Immutability & Atomic Updates**: Keep state immutable (`data class` with `val` / `struct` with `let`). Mutate via atomic reducers (`_uiState.update { it.copy(...) }` on Kotlin `MutableStateFlow` to avoid lost updates under concurrent coroutines!).
- **Derive Instead of Duplicate**: If `totalPrice` can be computed from `cartItems`, **never store `totalPrice` as a separate mutable state field** — compute it dynamically (computed property / `derivedStateOf`) so it can never drift out of sync.

---

## 3. Handling One-Time Events (Side Effects) Safely

How should you model one-shot actions like **Toasts/Snackbars, Navigation, or Confirmation Dialogs**?

| Approach | Mechanism | Risks / Trade-offs |
| :--- | :--- | :--- |
| **`SharedFlow(replay = 0)`** | Emits to currently active collectors. | **Dropped events** if emitted while the UI is backgrounded or mid-rotation. |
| **`Channel(BUFFERED)`** | Delivers each item to a single consumer. | Subtle lifecycle gaps if the collector cancels mid-consumption or multiple collectors attach. |
| **Event-as-State (Google Recommended)** | Model pending events inside `UiState` (e.g., `val messages: List<UiMessage>` with unique `id`); UI calls `onMessageConsumed(id)` after displaying. | Slightly more boilerplate, but **100% guaranteed delivery** and configuration-change safe. |

---

## 4. Process Death & State Restoration

Senior engineers always design for **OS Process Death**, not just screen rotation:
- When the OS reclaims a backgrounded app's RAM, **all in-memory objects (ViewModels, Singletons, memory caches) vanish**. Returning from Recent Apps recreates the top screen from saved state.
- **What to save**:
  - **Never store large lists (e.g., 500 items) in `Bundle`/`SavedStateHandle`** (hits the ~1MB Binder limit -> `TransactionTooLargeException`).
  - **Save only minimal reconstruction keys**: `productId`, `searchQuery`, `selectedTab`, `draftText`, `filterId` in `SavedStateHandle` / `rememberSaveable` (Android) or `@SceneStorage` / `NSUserActivity` (iOS). Reload heavy payloads from Local DB or API.

---

## 5. Declarative UI State Pitfalls

### 5.1 Jetpack Compose (Android)
- **State Hoisting**: Lift state to the lowest common ancestor that needs it; pass `(state, onEvent)` down so leaf Composables stay stateless, previewable, and testable.
- **Defer State Reads**:
  - Reading `scrollState.value` high in the composition tree triggers full recomposition on every single pixel scrolled!
  - *Fix*: Use **lambda modifiers** (`Modifier.offset { IntOffset(0, scrollState.value) }`) to defer reads to the **Layout/Draw** phase, completely skipping Composition.
- **`derivedStateOf`**: Wrap rapidly changing state when the UI only cares about a low-frequency threshold (e.g., `val showBackToTop by remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }`).
- **Lifecycle-Aware Collection**: Always prefer `collectAsStateWithLifecycle()` over `collectAsState()` so upstream Flows stop emitting in the background.

### 5.2 SwiftUI (iOS)
- **`@Observable` (iOS 17+) vs `ObservableObject`**:
  - `ObservableObject` + `@Published` invalidates *every* observing View whenever *any* `@Published` property changes.
  - `@Observable` tracks **per-property read granularity inside `body`**, drastically cutting unnecessary redraws.
- **Ownership (`@State` / `@StateObject` vs `@ObservedObject`)**:
  - A View that *instantiates* its reference model must own it with `@State` (`@Observable`) or `@StateObject` (`ObservableObject`). Using `@ObservedObject` for a locally created ViewModel recreates and wipes it on every parent re-render!
- **Structural vs Explicit Identity (`.id()`)**: Mutating `.id(...)` forces SwiftUI to **destroy and recreate** the entire View subtree, wiping local `@State` and interrupting animations.

---

## 6. Self-Check Questions
1. Why can `_uiState.value = _uiState.value.copy(...)` lose updates across concurrent coroutines, whereas `_uiState.update { it.copy(...) }` is safe?
2. How do you simulate and test **Process Death** on Android (or State Restoration on iOS) for a multi-step Checkout flow when the user switches to a banking app for an OTP?
3. A Compose / SwiftUI screen is re-rendering 60 times/second even though visible data hasn't changed. How do you diagnose and fix it?
