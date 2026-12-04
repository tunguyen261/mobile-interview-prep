# Lesson 05: Performance Optimization — Profiling, Tracing & End-to-End Tuning

## Learning Objectives
- Build a disciplined performance engineering workflow (**Measure -> Trace -> Fix -> Verify & Guard**).
- Master profiling and tracing tools across Android and iOS.
- Diagnose and optimize the 5 core pillars: **App Startup, CPU/UI Rendering, Memory, Battery, and Network**.

---

## 1. The Senior Performance Engineering Workflow

> **Golden Rule**: *"Don't guess, measure."* Guessing wastes time and adds complexity without solving the real bottleneck.

1. **Define Metrics**: Track **P50, P90, and P99** on real hardware (especially mid/low-end devices, always in **Release builds**, never Debug!).
2. **Profile & Trace**:
   - **Sampling Profilers** (CPU Profiler / Time Profiler): Pinpoint which functions consume CPU cycles.
   - **System Tracing** (Perfetto / Instruments System Trace): See the full picture — thread scheduling, lock contention, Main Thread blocked by I/O, Binder IPC, and GPU frame deadlines.
3. **Hypothesize & Optimize**: Fix the highest-impact bottleneck first (80/20 rule).
4. **Verify & Guard**: Re-measure with benchmarks (Macrobenchmark / XCTest Performance Metrics) and set up CI regression gates + production telemetry (Android Vitals, MetricKit, Firebase Performance).

---

## 2. Optimizing the 5 Performance Pillars

### 2.1 App Startup Time
- **Types**:
  - **Cold Start** (heaviest): Process does not exist -> OS forks process, loads binaries/DEX, runs `Application.onCreate()` / `didFinishLaunching`, renders first frame.
  - **Warm Start**: Process alive, Activity/UI needs recreation.
  - **Hot Start**: App brought from background to foreground.
- **Key Metrics**:
  - **TTID (Time to Initial Display)**: Time until the first frame is drawn.
  - **TTFD (Time to Full Display)**: Time until primary content finishes loading and rendering.
- **Optimization Techniques**:
  - **Defer / Lazy Initialization**: Move non-critical SDKs (secondary analytics, chat, maps) off the launch path — initialize asynchronously or after the first frame (`Choreographer.postFrameCallback` / `reportFullyDrawn` / post-`viewDidAppear`).
  - **Eliminate Main-Thread Disk I/O & JSON Parsing**: Avoid synchronous `SharedPreferences` reads blocking Main Thread -> migrate to `DataStore` or async preloading.
  - **Android-specific**: Ship **Baseline Profiles** (AOT-compile hot startup paths), consolidate auto-initialized `ContentProvider`s via the `App Startup` library.
  - **iOS-specific**: Reduce dynamic frameworks (static / mergeable libraries), eliminate `+load` and C++ static initializers, simplify heavy storyboards/XIBs.

### 2.2 CPU & UI Rendering (Eliminating Jank / Hitches / ANR / Hang)
- **Frame Budget**: 60Hz = **16.6ms**, 90Hz = **11.1ms**, 120Hz = **8.3ms**. Missing the budget drops frames (Jank/Hitch).
- **Tools**:
  - Android: **Perfetto** (`Choreographer#doFrame`, `RenderThread`, Frame Timeline), Layout Inspector, GPU Overdraw.
  - iOS: **Instruments** (Animation Hitches, Time Profiler, Core Animation), View Hierarchy Debugger.
- **Common Root Causes & Fixes**:
  - **Main-Thread Blocking**: JSON parsing, SQLite queries, encryption, disk reads, image decoding -> move completely to background threads.
  - **Deep Layout / Overdraw**: Deeply nested layouts (`LinearLayout` weights, ambiguous Auto Layout constraints) -> flatten view hierarchies (`ConstraintLayout`, Compose, remove redundant opaque backgrounds).
  - **Scroll Jank in Feeds**:
    - Allocating `SimpleDateFormat`/`DateFormatter` or parsing rich text inside `onBindViewHolder` / `cellForRowAt` -> cache formatters and pre-compute layout models off-main.
    - Decoding large images on Main Thread -> use an image pipeline with background decoding & downsampling.
    - Diffing large lists on Main Thread -> use `AsyncListDiffer` / background `DiffableDataSource`.
  - **Compose / SwiftUI**: Audit excessive Recomposition / `body` evaluations caused by unstable state or overly broad state scopes.

### 2.3 Memory Optimization (Preventing OOM / Jetsam & GC Churn)
- **Tools**:
  - Android: Memory Profiler (Heap Dump + Allocation Tracker), **LeakCanary**, `adb shell dumpsys meminfo <pkg>`.
  - iOS: Instruments (**Allocations, Leaks, VM Tracker**), Xcode **Memory Graph Debugger**.
- **Techniques**:
  - **Image Downsampling**: A 4000x3000 (12MP) photo decoded as `ARGB_8888` (4 bytes/pixel) consumes **~48MB of RAM** even if displayed in a 200x200px view (~160KB)! Always downsample to target display dimensions (Android: `inSampleSize`; iOS: `CGImageSourceCreateThumbnailAtIndex` instead of `UIImage(data:)`).
  - **Reduce Memory Churn**: Never allocate temporary objects inside `onDraw()`, `scrollViewDidScroll`, or tight loops.
  - **Respond to Memory Pressure**: Implement `onTrimMemory(level)` (Android) and `didReceiveMemoryWarning()` (iOS) to evict in-memory caches before LMK/Jetsam kills the process.
  - **Use `@autoreleasepool` (iOS)** inside loops processing many Obj-C/Foundation objects.

### 2.4 Battery Optimization
- **Top 3 Battery Drains**: **Display** -> **Radio (Cellular/Wi-Fi/GPS)** -> **CPU Wakeups**.
- **Cellular Radio Tail Energy**: Every small HTTP request wakes the 4G/5G radio into high-power state and keeps it there for 10–20 seconds ("tail time") before returning to idle. Firing one tiny request every 30 seconds keeps the radio awake **continuously**!
- **Techniques**:
  - **Batching & Coalescing**: Batch analytics/logging uploads (e.g., every 5 minutes or 50 events) instead of sending on every tap.
  - **OS-Managed Background Work**: Use **WorkManager** (Android) and **`BGTaskScheduler`** (iOS) so the OS coalesces work across apps (respecting Doze Mode / Low Power Mode).
  - **Location & Sensors**: Choose the lowest accuracy needed, unregister listeners promptly, use Geofencing instead of continuous GPS polling.
  - **Avoid Wake Lock Leaks** (Android) and replace tight polling with Push Notifications or foreground WebSockets.

### 2.5 Network Optimization
- **Fewer Requests**: Eliminate N+1 queries; batch endpoints or use GraphQL; leverage HTTP/2 multiplexing and HTTP/3 (QUIC — dramatically improves handshakes on flaky mobile networks).
- **Smaller Payloads**: Enable **Gzip / Brotli**, adopt modern image formats (**WebP / AVIF**), consider **Protobuf** for high-throughput payloads.
- **Smart Caching**: Respect HTTP caching (`Cache-Control`, `ETag`, `If-None-Match` -> `304 Not Modified`), combine with pagination and selective prefetching.
- **Resilience**: Configure sane connect/read/write timeouts and use **Exponential Backoff + Jitter** to avoid Retry Storms.

---

## 3. Real-World Interview Case Study

> **Prompt**: *"Users report that our News Feed stutters heavily during fast scrolling and the app occasionally exits abruptly after ~5 minutes of browsing. How do you investigate and fix this?"*

### Senior-Level Answer Structure:
1. **Reproduce & Measure First**:
   - Test a **Release build** on a mid-tier physical device.
   - Capture a **Perfetto / Instruments (Animation Hitches + Time Profiler)** trace while scrolling to isolate whether >16.6ms frames are **Main-Thread CPU bound** or **RenderThread/GPU bound**.
   - Profile with **Memory Profiler / Allocations + VM Tracker** to check if RAM climbs monotonically without dropping (indicating a **Memory Leak** or **unbounded Image Cache**) leading to OOM/Jetsam termination.
2. **Prioritized Hypotheses**:
   - *Jank*: Full-resolution images decoded on Main Thread? `DateFormatter`/Markdown parsing inside cell binding? Deep layout or off-screen rendering (shadows/masks)?
   - *Silent Exit (no standard crash stack on iOS)*: Classic signature of **FOOM / Jetsam** or **Watchdog/ANR kill**. Inspect MetricKit/Android Vitals peak memory, check decoded image cache limits, and audit retain cycles in feed cells or inline video players.
3. **Fix & Prevent Regression**:
   - Implement downsampling, background image decoding, cached formatters, and a bounded LRU memory cache scaled to device RAM.
   - Add automated scroll-jank benchmarks (Macrobenchmark / XCTest scroll metrics) to CI to prevent future regressions.
