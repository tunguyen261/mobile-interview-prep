# Lesson 01: Core System Architecture & Platform-Level Thinking

## Learning Objectives
- Understand modern mobile application architecture patterns and how to choose the right one based on team size and product complexity.
- Master modularization strategies and Dependency Injection (DI) at scale.
- Build a structured **Mobile System Design** mindset for real-world problems: Offline-first, Sync Engines, Networking, Real-time systems, and SDK Design.

---

## 1. Application Architecture

At 3+ years of experience, there is no single "best" architecture for every app — only the architecture whose trade-offs best fit your product complexity, team scale, and lifecycle.

### 1.1 Comparing Architectural Patterns

| Pattern | Core Idea | Strengths | Trade-offs / Risks |
| :--- | :--- | :--- | :--- |
| **MVVM** | View observes ViewModel via `StateFlow` / `LiveData` / Combine / `@Observable`. | Simple, easy onboarding, first-party support from Google & Apple. | ViewModels can bloat ("Massive ViewModel") without a Domain/UseCase layer; scattered mutable properties easily cause inconsistent UI states. |
| **MVI** | **Unidirectional Data Flow (UDF)**: `Intent -> Reducer -> Immutable State -> View`. | Consistent Single Source of Truth, predictable debugging, easy unit testing & state replay. | Higher boilerplate; requires care with copying/diffing large state objects and handling one-time side effects (navigation, toasts). |
| **Clean Architecture** | 3-layer separation: **Presentation -> Domain (Entities, UseCases, Repository Interfaces) <- Data (Impl, API, DB)**. | Framework-independent business logic, highly testable, swappable data sources. | Easy to over-engineer simple CRUD screens with pass-through UseCases. |
| **VIPER / RIBs** | Strict separation of Routing (Router), Business Logic (Interactor), Presentation (Presenter). | Proven at super-app scale (Uber, Grab) with hundreds of engineers. | Steep learning curve and heavy file boilerplate for small features. |

### 1.2 Core State Management Principles
- **Single Source of Truth (SSOT)**: UI should observe one authoritative source (typically Local DB or an immutable UI state stream).
- **One-time Events (Side Effects)**: Avoid naive `SharedFlow`/`Channel` event buses that can drop events when the UI is in the background; prefer modeling critical events as state with explicit consumption (`eventId`).

---

## 2. Modularization at Scale

As an app grows from 10 to 50+ screens with 10–20 engineers, a monolith leads to **slow builds, constant merge conflicts, and eroded architectural boundaries**.

### 2.1 Common Multi-Module Topology
```text
app/                      <-- Composition root (DI wiring, app startup)
├── feature/
│   ├── auth-api/         <-- Public interfaces, navigation contracts, lightweight models
│   ├── auth-impl/        <-- UI, ViewModels, internal data (never exposed directly)
│   ├── feed-api/
│   └── feed-impl/
├── core/
│   ├── network/          <-- HTTP client, interceptors, serialization
│   ├── database/         <-- Room / CoreData / SQLite wrapper
│   ├── design-system/    <-- Shared UI components, theme, typography
│   └── analytics/        <-- Logging and telemetry abstractions
```

### 2.2 Why Separate `api` and `impl`?
- If `feature-feed` needs to navigate to a screen in `feature-profile`, it only depends on `feature-profile-api` (tiny and rarely changes).
- Modifying implementation details inside `feature-profile-impl` does **not** trigger recompilation of `feature-feed` -> dramatically improves incremental build times and eliminates circular dependencies.

---

## 3. Dependency Injection (DI)

- **True Purpose of DI**: Enforcing the **Dependency Inversion Principle (DIP)** — decoupling *object creation* from *object usage*, making Unit Testing with Fakes/Mocks straightforward and enforcing explicit object lifecycles (Scopes).
- **Compile-time DI** (Dagger/Hilt, Needle): Catches missing bindings at compile time with minimal runtime overhead; trade-off is higher build time (annotation processing / KSP).
- **Runtime / Service Locator DI** (Koin, Swinject, Factory): Fast setup and build times; missing bindings are only caught at runtime unless guarded by graph verification tests.
- **Scoping Discipline**:
  - `Singleton / AppScope`: HTTP client, Database, Analytics.
  - `SessionScope`: Auth tokens, User profile (must be cleanly torn down on logout!).
  - `Feature / Screen Scope`: ViewModels and screen-specific UseCases.

---

## 4. Mobile System Design (Platform-Level Thinking)

When tackling a Mobile System Design interview (e.g., *"Design a News Feed / Chat App / Image Loader / Offline-first Notes App"*), follow a **5-step framework**:

1. **Clarify Requirements**:
   - Functional: Core MVP features.
   - Non-functional: Offline support? Real-time latency? Payload size? Battery/RAM/weak-network (2G/3G) constraints?
2. **High-Level Architecture**:
   - Diagram the end-to-end flow: `UI <-> ViewModel <-> Repository <-> (Local DB | Remote API)`.
3. **Deep Dive into Hard Components**:
   - Data schema & local storage.
   - Networking, pagination & multi-level caching.
   - Concurrency & thread safety.
   - Offline sync & conflict resolution.
4. **Edge Cases & Reliability**:
   - Mid-flight network drop, OS process death, 5 concurrent requests hitting `401 Unauthorized`, duplicate submissions (idempotency).
5. **Performance & Observability**:
   - Key metrics to track (P50/P90/P99) and how to optimize memory, battery, and startup.

### 4.1 Offline-First & Sync Engine
- **Read Path**: UI always observes Local DB (reactive stream). When online, Repository fetches from API and upserts into DB -> UI updates automatically.
- **Write Path (Optimistic UI)**:
  1. Persist the user action locally with status `PENDING_SYNC`, a `local_id`, and a client-generated `idempotency_key` (UUID).
  2. Immediately reflect the update in UI.
  3. Background Sync Worker (`WorkManager` / `BGProcessingTask`) drains the FIFO queue to the server.
  4. On transient errors (5xx, timeout): Retry using **Exponential Backoff + Jitter**.
  5. **Conflict Resolution**: Last-Write-Wins (server timestamp/version), field-level merge, or CRDTs for collaborative apps.

### 4.2 Production-Grade Networking Layer
- **Token Refresh Race Condition**: Suppose 5 parallel requests all return `401 Unauthorized`. Without synchronization, the app fires 5 `/refresh-token` calls (which may trigger token revocation on the server).
  - *Solution*: Guard refresh with a **Mutex / Lock / Serial Queue / Swift Actor**. Request #1 acquires the lock and refreshes; requests #2–#5 wait, observe that the stored token is now newer than what they sent, attach the fresh token, and retry without refreshing again.
- **Pagination**:
  - **Offset-based** (`?page=2&limit=20`): Simple, but produces duplicates or skipped items when new items are inserted at the top of a live feed.
  - **Cursor-based** (`?after=cursor_xyz&limit=20`): Stable for real-time feeds and faster at the database layer.
- **Protocols**: REST (JSON) for standard CRUD; GraphQL to prevent over-fetching/under-fetching across complex graphs; gRPC/Protobuf for compact payloads and low latency; WebSockets/SSE for real-time chat or streaming.

### 4.3 SDK / Platform Library Design
When building internal or external SDKs consumed by feature teams:
- **Minimal Public API Surface**: Hide all internals (`internal`/`private`); expose narrow, stable contracts.
- **Backward Compatibility**: Never break public signatures abruptly; use `@Deprecated` with clear migration paths.
- **Crash Isolation & Zero Main-Thread Abuse**: Catch internal failures so the SDK never crashes the host app, avoid blocking the host's Main Thread, and minimize transitive dependencies to avoid version conflicts.

---

## 5. Self-Study Exercises
1. Design an **Image Loader library** (similar to Glide/SDWebImage): 3-tier cache (Memory LRU -> Disk -> Network), request cancellation on recycled cells, request deduplication when two views request the same URL simultaneously, and downsampling.
2. Design a **safe Logout flow**: cancel all in-flight requests, clear session-scoped objects, wipe sensitive caches/DB tables, and navigate to Login without crashing or leaking user A's data into user B's session.
