# Lesson 09: Testing, Mobile Security & Release Safety (CI/CD)

## Learning Objectives
- Design a practical, fast, low-flake **Mobile Testing Strategy**.
- Master production **Mobile Security** essentials (Keystore/Keychain, SSL Pinning, Obfuscation, WebView/Deep Link hardening).
- Apply **CI/CD and Release Safety** practices that protect millions of users when mobile rollbacks aren't instant.

---

## 1. Testing & Quality Engineering

### 1.1 The Mobile Test Pyramid
- **Unit Tests (~70–80%)**: Run locally on JVM / macOS in milliseconds without emulators. Cover **Domain Logic, ViewModels/Reducers, Repositories, Mappers, Caches, and State Transitions**.
- **Integration & Snapshot Tests (~15–20%)**:
  - Integration: Test DAOs against in-memory SQLite; test networking layers via `MockWebServer` / custom `URLProtocol`.
  - Snapshot Tests (Paparazzi / Roborazzi on Android; `swift-snapshot-testing` on iOS): Render UI components across Dark Mode, Dynamic Type, RTL, and Empty/Error states to catch visual regressions rapidly without slow E2E suites.
- **End-to-End / UI Tests (~5–10%)**: Reserve strictly for **Critical User Journeys (CUJs)** (Login -> Search -> Checkout) since E2E tests are slow and prone to timing flakiness.

### 1.2 Designing for Testability
- **Inject all non-determinism**: Abstract `Clock` / `TimeProvider` (never call `System.currentTimeMillis()` or `Date()` directly in business logic), `UUIDGenerator`, `CoroutineDispatcher` / `Scheduler`, and HTTP clients.
- **Prefer Fakes Over Heavy Mocks**:
  - **Mocks** (MockK, Mockito) verify *interactions* (*"was method X called once?"*), coupling tests tightly to implementation details so harmless refactors break tests.
  - **Fakes** (e.g., `InMemoryUserRepository` implementing `UserRepository`) verify **observable state & outputs**, surviving refactors cleanly.
- **Testing Async & Concurrency Deterministically**:
  - Android: `runTest`, `StandardTestDispatcher`, and **Turbine** for `Flow` assertions (never `Thread.sleep()`!).
  - iOS: Swift Testing / `XCTest` with `async/await` and injectable `Clock` abstractions (`ImmediateClock` / `TestClock`) so debounce/timeout tests execute instantaneously.

---

## 2. Mobile Security Essentials

> **Core Security Principle**: The client device is an **untrusted environment** (can be decompiled, rooted/jailbroken, or hooked via Frida). All authorization, pricing, and quota enforcement **must live on the Backend**.

### 2.1 Protecting Sensitive Data at Rest
- **NEVER** store Access Tokens, Refresh Tokens, PINs, or PII in plain `SharedPreferences`, `UserDefaults`, plaintext files, or unencrypted SQLite.
- **Do it right**:
  - **Android**: Hardware-backed **Android Keystore** (TEE/StrongBox) + `EncryptedSharedPreferences` / Tink + DataStore, or **SQLCipher** for sensitive local databases.
  - **iOS**: **Keychain** with strict accessibility attributes (e.g., `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly` — excluded from iCloud sync and device migrations).
- Wipe sensitive caches/keychain entries cleanly on logout, and obscure sensitive screens in the App Switcher (Android: `FLAG_SECURE`; iOS: blur overlay on `willResignActive`).

### 2.2 Network Security
- Enforce **HTTPS / TLS 1.2+** everywhere (Android: `network_security_config.xml` disabling cleartext; iOS: App Transport Security — ATS).
- **SSL / Certificate Pinning**: Defends against Man-in-the-Middle (MITM) proxy interception.
  - *Production Survival Rule*: **Pin the Public Key / SPKI hash** (not the short-lived leaf certificate) and **always bundle a backup pin** so certificate rotation never bricks older app versions in the wild!

### 2.3 Binary Hardening & Platform Attack Surfaces
- **Obfuscation & Shrinking**: Enable **R8** (Android) and strip debug symbols (iOS) on Release builds.
- **No Hardcoded Secrets**: Never embed private API keys in source code or `BuildConfig`. Use a Backend Proxy or issue short-lived tokens gated by hardware attestation (**Play Integrity API** on Android / **App Attest** on iOS).
- **Deep Link & WebView Hardening**:
  - Validate and sanitize every parameter arriving via Deep Links / Intents (prevent open redirects or unauthorized actions).
  - Restrict WebView JavaScript and allowed origins; never expose privileged native bridges to untrusted URLs.

---

## 3. CI/CD & Release Safety

Unlike web deployments that can roll back in minutes, **shipped mobile binaries live on users' phones indefinitely** (gated by App Store / Play Store review and user update rates). Senior engineers build strong safety nets:

- **Automated CI Gates**:
  - Per PR: Static analysis & formatting (`ktlint`/`detekt`/`SwiftLint`) -> Build -> Unit Tests -> Snapshot Tests -> Module dependency checks.
  - Every Release build automatically uploads **R8 `mapping.txt`** and **`.dSYM`** archives to Crashlytics/Sentry for readable crash symbolication.
- **Feature Flags & Kill Switches**:
  - Gate every high-risk or new feature behind a Remote Feature Flag.
  - If crash rates spike post-release -> **flip the Kill Switch remotely** in minutes without waiting days for an emergency hotfix review.
- **Staged Rollouts**:
  - Ramp gradually: `1% -> 5% -> 20% -> 50% -> 100%`.
  - Monitor vital health gates at each step: **Crash-free users (>99.5%)**, **ANR rate**, **Startup P90**, and core business funnels (login/checkout conversion).
- **Force Update & Graceful Degradation**:
  - Support server-driven `min_supported_version` checks to safely retire broken or insecure legacy builds.
