# Lesson 03: Android Deep Dive — Internals, Memory Management & Concurrency

## Learning Objectives
- Understand under-the-hood mechanics of Kotlin/JVM bytecode, Android Framework internals (Lifecycle, Binder IPC, Rendering Pipeline), and ART.
- Master JVM/ART memory management, Garbage Collection, and how to diagnose and prevent Memory Leaks & OOMs.
- Gain fluency from low-level threading (`Looper/Handler`, Java Concurrency Primitives) to modern **Kotlin Coroutines & Flow**.

---

## 1. Kotlin & JVM Internals

### 1.1 Kotlin Features at the Bytecode Level
- **`inline`, `noinline`, `crossinline`**:
  - Every Kotlin lambda compiles to a JVM `FunctionN` object (causing heap allocations inside hot loops).
  - `inline` copies both the function body and lambda body directly to the call site -> eliminates lambda allocation overhead and unlocks `reified` type parameters (bypassing JVM Type Erasure).
  - `crossinline` forbids non-local `return` when an inlined lambda is executed in a different context (e.g., inside a `Runnable` or async callback).
- **`@JvmInline value class`**: Wraps an underlying type without runtime wrapper allocation (except when boxed via nullability, generics, or interface types).
- **Variance (`in` / `out`)**:
  - `out T` (Covariance — Producer): `List<out T>` allows assigning `List<Cat>` to `List<Animal>`.
  - `in T` (Contravariance — Consumer): `Comparable<in T>` allows using `Comparable<Animal>` for `Cat`.
- **How `suspend` Functions Work**:
  - The Kotlin compiler applies **CPS (Continuation Passing Style)**, transforming each `suspend` function into a **State Machine** with an extra hidden `Continuation<T>` parameter.
  - Each suspension point (`delay`, `withContext`, `await`) becomes a `label` in a `switch`. When suspended, it returns `COROUTINE_SUSPENDED` and frees the underlying thread (non-blocking!).

---

## 2. Android Framework & App Internals

### 2.1 Process Lifecycle & State Restoration
- **Process Priority Hierarchy**: Foreground > Visible > Service > Cached. Under memory pressure, the Linux **Low Memory Killer (LMK)** terminates processes from bottom to top.
- **Process Death vs Configuration Change**:
  - Configuration Change (rotation, locale/dark-mode switch): `ViewModel` survives (via `NonConfigurationInstances`), while `Activity` is destroyed and recreated.
  - Process Death (OS kills backgrounded app): Both `ViewModel` and in-memory Singletons are wiped! Only data saved in `SavedStateHandle` / `onSaveInstanceState` (`Bundle`, size-limited) or persistent storage (DB/DataStore) survives.
- **Launch Modes**: `standard`, `singleTop`, `singleTask`, `singleInstance`, plus `Intent` flags controlling Task & Back Stack behavior.

### 2.2 Binder IPC (Android's Communication Backbone)
- Android isolates every app in its own Linux process for security. Communication between Apps and System Server (`ActivityManagerService`, `WindowManagerService`) happens over **Binder**.
- **Why is Binder faster than Pipes/Sockets?**: Binder uses kernel **memory mapping (`mmap`)** -> requires only **1 data copy** (sender user-space -> kernel buffer, which is mapped directly into receiver space), versus 2 copies for pipes/sockets.
- **Classic Pitfall**: The shared per-process Binder transaction buffer is **~1MB**. Passing Bitmaps or large lists via `Intent` / `Bundle` throws `TransactionTooLargeException`.

### 2.3 Rendering Pipeline & Jetpack Compose
- **View System**:
  1. Hardware **VSYNC** fires every 16.6ms (60Hz) or 8.3ms (120Hz).
  2. `Choreographer` triggers 3 Main-Thread phases: **Input -> Animation -> Traversal (Measure -> Layout -> Draw)**.
  3. `Draw` records commands into a `DisplayList` and syncs them to **RenderThread**, which submits draw calls to the GPU.
- **Jetpack Compose**:
  - 3 phases: **Composition** (build UI tree) -> **Layout** (measure & place) -> **Drawing** (render to Canvas).
  - **Smart Recomposition**: Compose skips recomposing a Composable if all inputs are **Stable** (primitives, `@Immutable`, `@Stable`, or Strong Skipping Mode) and unchanged. Passing unstable types like standard Kotlin `List` (mutable interface under the hood) or capturing unstable lambdas can cause redundant recompositions.

---

## 3. Memory Management (JVM / ART)

### 3.1 How ART Manages Memory
- **ART (Android Runtime)** combines **JIT + AOT + Profile-Guided Optimization (PGO)** and **Baseline Profiles** to balance install size and runtime speed.
- **Heap & Garbage Collection**:
  - ART uses a **Generational Concurrent Copying (CC) GC**: splits heap into Young Generation (short-lived objects collected very cheaply) and Old Generation.
  - Most marking/copying runs concurrently with minimal **Stop-the-World (STW)** pauses, *but* allocating thousands of short-lived objects per frame (**Memory Churn / Thrashing**) triggers frequent GC cycles and causes UI jank.
- **Native Heap**: Pixel buffers for Bitmaps (Android 8.0+ stores pixels in Native Heap tracked via `NativeAllocationRegistry`), JNI allocations, WebView.
- **Reference Types**: `Strong` (never GC'd) -> `SoftReference` (cleared before OOM) -> `WeakReference` (cleared on next GC if no strong refs) -> `PhantomReference` (post-finalization cleanup tracking).

### 3.2 Classic Android Memory Leaks
1. **Holding `Activity` Context in a Singleton / static field**: Keeps the entire Activity, View tree, and Bitmaps alive for the process lifetime. *(Fix: use `applicationContext` for long-lived dependencies).*
2. **Non-static Inner Class / Anonymous `Runnable` / `Handler`**: Holds an implicit reference (`this$0`) to the enclosing `Activity`. A `Handler.postDelayed(..., 60_000)` leaks the Activity until the delay expires. *(Fix: `static` class + `WeakReference` or `removeCallbacksAndMessages(null)` in `onDestroy`).*
3. **Fragment `ViewBinding` Leak**: A Fragment outlives its View when placed on the back stack. Failing to set `_binding = null` in `onDestroyView()` leaks the entire View hierarchy.
4. **Unregistered Listeners / BroadcastReceivers / `GlobalScope`**: Always unregister in matching lifecycle callbacks and scope coroutines to `viewModelScope` / `lifecycleScope`.

---

## 4. Multithreading & Concurrency

### 4.1 Android Main Thread: Looper, MessageQueue & Handler
- The Main Thread (`ActivityThread`) runs an infinite `Looper.loop()` pulling `Message` items sequentially from its `MessageQueue`.
- **Why doesn't `Looper.loop()` burn 100% CPU or cause an ANR?**
  - When the queue is empty, `nativePollOnce()` invokes Linux **`epoll_wait()`**, putting the thread to sleep in kernel space with zero CPU usage. New messages wake it via `eventfd`.
  - An ANR happens when a **single Message blocks too long** (>5s for input events), starving the `Looper` from processing the next message.

### 4.2 Java Concurrency Primitives
- **`volatile`**: Guarantees **Visibility** (reads/writes bypass stale CPU caches) and prevents instruction reordering, but does **NOT guarantee Atomicity** (`count++` still races).
- **`synchronized` / `ReentrantLock`**: Guarantees both Mutual Exclusion (Atomicity) and Visibility (happens-before). `ReentrantLock` adds `tryLock`, timeouts, interruptibility, and fairness.
- **`Atomic*` (`AtomicInteger`, `AtomicReference`)**: Lock-free atomicity powered by CPU **CAS (Compare-And-Swap)** instructions — faster than locks under low-to-moderate contention.
- **Deadlock**: Requires all 4 Coffman conditions (Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait). Most practical prevention: **Consistent Lock Ordering**.

### 4.3 Kotlin Coroutines & Flow
- **Structured Concurrency**: Every coroutine runs inside a `CoroutineScope`. Parents wait for children; cancelling a parent cancels all children.
- **`Job` vs `SupervisorJob`**:
  - `Job`: An uncaught child exception (other than `CancellationException`) **cancels the parent and all sibling coroutines**.
  - `SupervisorJob`: A child's failure is **isolated** and does not cancel the parent or siblings (which is why `viewModelScope` uses `SupervisorJob()`).
- **Cooperative Cancellation**:
  - Calling `job.cancel()` only marks the job as *Cancelling*. Tight CPU loops without suspension points will **not stop** unless you check `isActive` or call `ensureActive()` / `yield()`.
  - **Critical Pitfall**: `catch (e: Exception)` swallows `CancellationException` and breaks Structured Concurrency! Always rethrow `CancellationException` or catch specific exceptions.
- **Dispatchers**:
  - `Dispatchers.Main` / `Main.immediate`: UI thread (`Main.immediate` executes inline if already on Main Thread instead of re-posting to `Handler`).
  - `Dispatchers.Default`: CPU-bound work (thread pool sized to CPU core count, min 2).
  - `Dispatchers.IO`: Blocking I/O (up to 64 threads by default; shares underlying worker threads with `Default` to minimize context switching across `withContext(Dispatchers.IO)` hops).
- **Flow**:
  - **Cold Flow** (`flow { }`): Starts executing only when collected; each collector gets an independent stream.
  - **Hot Flow** (`StateFlow`, `SharedFlow`): Exists independently of collectors. `StateFlow` always has an initial value, conflates to the latest value, and deduplicates using `equals`.
  - **Lifecycle-aware collection**: Always use `repeatOnLifecycle(Lifecycle.State.STARTED)` or `collectAsStateWithLifecycle()`.

---

## 5. Self-Check Questions (Android)
1. Compare how `launch` and `async` propagate exceptions inside `coroutineScope { }` vs `supervisorScope { }`.
2. Why do `Dispatchers.IO` and `Dispatchers.Default` share the same underlying thread pool in `kotlinx.coroutines`?
3. A `RecyclerView` displaying high-res photos (4000x3000) crashes with `OutOfMemoryError`. Walk through your step-by-step diagnosis and fix.
