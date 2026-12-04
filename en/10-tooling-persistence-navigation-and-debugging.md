# Lesson 10: Platform Engineering — Tooling, Persistence, Navigation & Production Debugging

## Learning Objectives
- Understand **Build Systems & Tooling** (Gradle/R8/AAB on Android; Xcode/Linking/dSYM on iOS) to speed up builds and shrink app size.
- Read and diagnose **real Production Crash & ANR logs** (`traces.txt`, Tombstones, `.ips` crash reports, `0x8badf00d`, Jetsam).
- Master **SQLite internals, Safe Schema Migrations, and Defensive Serialization**.
- Architect **Navigation & Deep Linking** cleanly across multi-module codebases.

---

## 1. Build Systems, Tooling & App Size

### 1.1 Android Build & Tooling
- **Gradle's 3 Phases**: `Initialization` (`settings.gradle`, discovers modules) -> `Configuration` (builds the task graph) -> `Execution` (runs requested tasks).
- **Build Speed Optimization**:
  - Enable **Gradle Build Cache** and **Configuration Cache** (use lazy `tasks.register` instead of eager `tasks.create`).
  - Migrate **KAPT -> KSP** (Kotlin Symbol Processing — ~2x faster by avoiding Java stub generation).
  - Split features into `api`/`impl` modules to maximize incremental compilation.
- **R8 & App Size**:
  - R8 performs *tree shaking*, *bytecode optimization*, *obfuscation*, and *resource shrinking* (`isShrinkResources = true`).
  - Know how to write targeted **Keep Rules** (`-keep`) for reflection-based models (Gson, JNI, Parcelable) to prevent Release-only crashes.
  - Shrink downloads via **Android App Bundles (AAB)** (ABI/density/language splits), WebP/VectorDrawables, and **APK Analyzer** to audit bloated native `.so` libraries.

### 1.2 iOS Build & Tooling
- **Static vs Dynamic Linking**:
  - Too many dynamic frameworks slow down **`dyld` pre-main launch time**.
  - Static libraries / static frameworks / **Mergeable Libraries (Xcode 15+)** reduce launch overhead and enable better dead-code stripping.
- **Dependency & Build Management**: Swift Package Manager (SPM), CocoaPods, Tuist / Bazel (for large monorepos with remote build caching).
- **Symbolication & dSYMs**: Release binaries strip debug symbols to save space; archive `.dSYM` bundles (matched by build UUID) so crash reporters translate raw memory addresses (`0x0000000104a2b...`) back into exact filenames and line numbers.

---

## 2. Production Debugging: Crash, ANR & Observability

### 2.1 Android: Reading ANR `traces.txt` & Native Crashes
- **ANR (Application Not Responding)**: Triggered when the Main Thread is blocked >5s (input) or a BroadcastReceiver exceeds 10s.
- **How to triage `traces.txt`**:
  1. Jump straight to **`"main" prio=5 tid=1`**.
  2. Inspect its thread state:
     - `Blocked` / `Waiting to lock <0x...> held by thread X`: **Lock Contention / Deadlock** -> Inspect `thread X` (often holding a lock while doing disk or network I/O!).
     - `Native` inside `BinderProxy.transactNative`: Synchronous **Binder IPC** stalled talking to System Server (e.g., excessive `PackageManager` or `ConnectivityManager` calls on Main Thread).
     - `Runnable` stuck in `SharedPreferencesImpl.awaitLoadedLocked` or SQLite: Synchronous disk I/O on Main Thread.
- **Native Crashes (Tombstones)**: Check fault signals (`SIGSEGV` — invalid/null memory dereference; `SIGABRT` — JNI/C++ abort).

### 2.2 iOS: Reading `.ips` Crash Reports & Termination Codes
- **`EXC_BAD_ACCESS (SIGSEGV / SIGBUS)`**: Dereferencing invalid/freed memory (e.g., accessing a deallocated `unowned` object or memory corruption from a Data Race).
- **`EXC_CRASH (SIGABRT)`**: Force-unwrapping `nil` (`!`), array index out of bounds, uncaught Obj-C exception.
- **Termination Code `0x8badf00d` ("ate bad food")**: **Watchdog Timeout** — Main Thread hung too long during launch, resume, or background transition.
- **Jetsam Events (OOM / FOOM)**: No traditional crash stack trace — reported via MetricKit (`MXExitData`) / Jetsam logs showing memory exceeded `per-process-limit`.

### 2.3 Designing Production Observability
- Attach **Breadcrumbs** (last 10–20 user actions, screens, network state transitions) to make production crashes reproducible.
- Use **Sampling** (e.g., 5–10% of sessions for detailed performance traces) to control backend ingestion cost, battery, and bandwidth.
- Enforce **PII Scrubbing** automatically before shipping any logs or crash payloads off-device.

---

## 3. Data Persistence, SQLite Internals & Safe Migrations

### 3.1 SQLite Internals (Powering Room, SQLDelight, CoreData, GRDB)
- **WAL Mode (Write-Ahead Logging)**: Enabled by default in Room/CoreData. Writes append to a `-wal` file instead of locking the main DB file -> **Readers never block Writers and Writers never block Readers**, vastly improving concurrency.
- **Indexing**: Missing indexes on columns used in `WHERE` / `ORDER BY` / `JOIN` trigger **$O(N)$ Full Table Scans**. Verify hot queries with `EXPLAIN QUERY PLAN`. *(Trade-off: extra indexes slow down `INSERT`/`UPDATE` and increase disk usage).*
- **Transaction Batching**: 1,000 individual inserts = 1,000 flash `fsync` calls (seconds). Wrapping all 1,000 inside **1 Transaction** = 1 `fsync` (~20ms!).

### 3.2 Safe Schema Migrations
- Real users frequently jump straight from **v1.0 to v1.5**, skipping intermediate releases.
- **Production Rules**:
  - Never leave `fallbackToDestructiveMigration()` enabled for user-generated or offline-queued data!
  - Write explicit incremental migrations (`1->2`, `2->3`, `3->4`) and back them with **Automated Migration Tests** (Room `MigrationTestHelper` / CoreData `NSMappingModel` tests) verifying old user data survives intact.

### 3.3 Defensive Serialization & API Evolution
- Backends deploy faster than mobile users update apps -> **always parse defensively**:
  - Ignore unknown JSON fields (`ignoreUnknownKeys = true`).
  - Every API-backed `Enum` (e.g., `OrderStatus`) **must include an `UNKNOWN` fallback case** so adding a new enum value on the backend never crashes existing mobile clients!

---

## 4. Navigation Architecture & Deep Linking at Scale

### 4.1 Verified Deep Links (App Links & Universal Links)
- **Android App Links** (`/.well-known/assetlinks.json`) and **iOS Universal Links** (`/.well-known/apple-app-site-association`) securely open standard HTTPS URLs directly in your app, avoiding the hijacking risks of custom URL schemes (`myapp://`).

### 4.2 Auth-Gated Deep Links (Classic System Design Prompt)
*Scenario*: A logged-out user taps `https://shop.com/order/123` from an email while the app is terminated (Cold Start).
- **Clean Architecture**:
  1. `DeepLinkParser` maps the raw URL into a typed destination: `Route.OrderDetail(id = "123")`.
  2. `AppRouter / Coordinator` checks `AuthSession`: sees unauthenticated -> stores `Route.OrderDetail("123")` as `pendingDeepLink` and routes to `Route.Login`.
  3. Upon successful Login -> `AppRouter` consumes `pendingDeepLink` and synthesizes a proper back stack (`Home -> OrderDetail("123")`) so pressing Back lands gracefully on Home instead of exiting the app.

### 4.3 Multi-Module Navigation
- To let `feature-feed-impl` navigate to `feature-profile-impl` with zero direct coupling:
  - Expose lightweight route contracts in `core-navigation` or `feature-profile-api` (e.g., `interface ProfileNavigator { fun openProfile(userId: String) }`).
  - Implement it inside `feature-profile-impl` and wire all feature navigation graphs together exclusively in the top-level `app` composition root.

---

## 5. Self-Study Exercises
1. Audit one of your existing apps: if the backend adds a new JSON enum value tomorrow, will your parser handle it gracefully or crash?
2. Diagram an **Auth-Gated Deep Link** flow for both (a) Cold Start and (b) Warm Start when the user already has a modal sheet open.
3. Run **APK Analyzer** (Android) or **Xcode Archive Size Report** (iOS) on a project and identify the top 3 contributors to binary size.
