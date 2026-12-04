# Lesson 02: Algorithms, Data Structures, OOP & Low-Level Design

## Learning Objectives
- Master the highest-yield data structures and algorithmic patterns in Mobile Engineering interviews.
- Solve classic mobile-relevant algorithmic problems (LRU Cache, Trie, Rate Limiter, View Tree LCA, Diffing).
- Apply OOP, SOLID, Design Patterns, and **Low-Level Design (LLD / OOD)** practically instead of memorizing textbook definitions.

---

## 1. Data Structures & Algorithms (DSA)

### 1.1 Big-O Quick Reference

| Data Structure | Access | Search | Insert | Delete | Practical Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Dynamic Array** (`ArrayList`/`Array`) | $O(1)$ | $O(N)$ | $O(1)$ amortized end / $O(N)$ middle | $O(N)$ | CPU cache-friendly (contiguous memory) |
| **Linked List** | $O(N)$ | $O(N)$ | $O(1)$ with node pointer | $O(1)$ with node pointer | Backbone of LRU Cache (Doubly Linked List) |
| **Hash Map / Dictionary** | N/A | $O(1)$ avg / $O(N)$ worst | $O(1)$ avg | $O(1)$ avg | Know load factor, rehashing, collision handling |
| **Binary Heap (PriorityQueue)** | $O(1)$ peek | $O(N)$ | $O(\log N)$ | $O(\log N)$ | Top-K elements, Task Scheduler, Dijkstra |
| **Balanced BST** (`TreeMap`) | N/A | $O(\log N)$ | $O(\log N)$ | $O(\log N)$ | Maintains sorted order, supports range queries |
| **Trie (Prefix Tree)** | N/A | $O(L)$ ($L$: word length) | $O(L)$ | $O(L)$ | Autocomplete, search bar, URL routing |

### 1.2 8 Core Algorithmic Patterns

1. **Two Pointers & Sliding Window**: Contiguous subarray/substring problems (Longest Substring Without Repeating Characters, Minimum Window Substring, Container With Most Water).
2. **HashMap & Prefix Sum**: Trade space for time ($O(N^2) \rightarrow O(N)$) — Two Sum, Group Anagrams, Subarray Sum Equals K.
3. **Stack & Monotonic Stack**: Valid Parentheses, Min Stack, Daily Temperatures, Largest Rectangle in Histogram.
4. **Binary Search (including Binary Search on Answer)**: Finding optimal values over a monotonic search space (Koko Eating Bananas, Capacity To Ship Packages).
5. **Tree & Graph Traversal (BFS / DFS / Topological Sort)**:
   - BFS (Queue): Shortest path in unweighted graphs, level-order traversal.
   - DFS (Recursion / Stack): Tree traversals, connected components, cycle detection.
   - **Topological Sort (Kahn's Algorithm)**: Directly applies to **Dependency Resolution & Task Execution Order** (module initialization, `OperationQueue` dependencies).
6. **Heap / Priority Queue**: Merge K Sorted Lists, Top K Frequent Elements, Find Median from Data Stream (Two Heaps).
7. **Union-Find (Disjoint Set Union — DSU)**: Dynamic connectivity, grouping, cycle detection in undirected graphs (use Path Compression + Union by Rank).
8. **Dynamic Programming (DP) Fundamentals**: Define State, Transition, and Base Case — Climbing Stairs, House Robber, Coin Change, LIS, Edit Distance.

### 1.3 Mobile-Specific DSA Classics

#### Classic #1: LRU Cache ($O(1)$ `get` and `put`)
- **Design**: Combine a **HashMap** (`key -> Node` for $O(1)$ lookup) with a **Doubly Linked List** ($O(1)$ move-to-head and evict-tail).
- **Senior Follow-ups**:
  - How do you make it **thread-safe**? (`synchronized`/`ReentrantLock` on Android; `os_unfair_lock`/`NSLock` or `actor` on iOS). *Trap*: Even `get()` mutates the linked list order, so `get()` is a structural **write** — a ReadWriteLock does not help unless you relax strict recency updates!
  - How do you bound capacity by **byte size** (e.g., 50MB image cache) instead of item count?

#### Classic #2: Debounce / Throttle & Rate Limiter
- **Token Bucket** or **Sliding Window Counter** to throttle analytics bursts or API retries.

#### Classic #3: View Hierarchy & Diffing
- Find the **Lowest Common Ancestor (LCA)** of two `UIView` / `View` nodes.
- Understand the intuition behind **Myers Diff Algorithm** (powering `DiffUtil` in Android `RecyclerView` and Swift's `CollectionDifference`).

---

## 2. OOP & SOLID Principles in Practice

### 2.1 The 4 Pillars Beyond Definitions
- **Encapsulation**: Protecting internal invariants (e.g., exposing read-only `StateFlow` instead of `MutableStateFlow`).
- **Abstraction**: Programming against behavioral contracts (interfaces/protocols) rather than concrete implementations.
- **Composition over Inheritance**:
  - Deep inheritance creates **tight coupling** (Fragile Base Class Problem: changing `BaseActivity`/`BaseViewController` unexpectedly breaks dozens of subclasses).
  - Favor composing small, single-purpose behaviors via Delegation, Protocol Extensions, or Decorators.
- **Polymorphism**: Static/compile-time (overloading, generics) vs Dynamic/runtime (V-Table, Witness Table, message dispatch).

### 2.2 SOLID Applied to Mobile Codebases

| Principle | Core Meaning | Mobile Violation & Fix |
| :--- | :--- | :--- |
| **S — Single Responsibility** | A class should have **one reason to change**. | *Violation*: `Activity`/`ViewController` does networking, JSON parsing, date formatting, and rendering. *Fix*: Split into Repository, Mapper, Formatter, and ViewModel. |
| **O — Open/Closed** | Open for extension, closed for modification. | *Violation*: Giant `when`/`switch` handling 10 payment methods. *Fix*: Define a `PaymentProcessor` interface with a dedicated implementation per provider. |
| **L — Liskov Substitution** | Subtypes must be substitutable for their base types without altering expected behavior. | *Violation*: A subclass overrides a method only to throw `UnsupportedOperationException`. *Fix*: Redesign the abstraction hierarchy. |
| **I — Interface Segregation** | Do not force clients to depend on methods they don't use. | *Violation*: One `MediaPlayer` interface containing `playAudio()`, `playVideo()`, `downloadOffline()`. *Fix*: Split into `AudioPlayable`, `VideoPlayable`, `Downloadable`. |
| **D — Dependency Inversion** | High-level modules depend on abstractions, not low-level concrete implementations. | *Violation*: `FeedViewModel` directly instantiates `RetrofitFeedApi`. *Fix*: Inject `FeedRepository` interface via constructor. |

---

## 3. High-Value Design Patterns in Mobile

- **Observer**: `Flow`, `LiveData`, Combine, `NotificationCenter`, KVO *(watch for leaks if not unsubscribed)*.
- **Strategy**: Swappable runtime algorithms (`NetworkFirst` vs `CacheFirst` policy, image compression strategies).
- **Adapter**: Wrapping third-party SDKs (e.g., Firebase/Amplitude) behind an internal `AnalyticsTracker` interface so you can swap vendors painlessly.
- **Decorator**: Layering behavior without modifying the original class (`LoggingHttpClient` wrapping `HttpClient`, `CachingRepository` wrapping `RemoteRepository`).
- **Facade**: Simplifying a complex subsystem behind one clean API (`MediaUploadManager` hiding video compression -> presigned URL -> chunk upload -> retry).
- **Builder**: Constructing objects with many optional configurations (`OkHttpClient.Builder`).
- **Singleton**: Use sparingly and avoid mutable user-session state; prefer DI-managed singletons over rigid `static getInstance()` to preserve testability.

---

## 4. Low-Level Design (LLD / OOD) & Code Smells

Senior OOP interviews frequently ask you to design classes and interfaces for a concrete component (LLD / OOD) in 25–30 minutes.

### 4.1 4-Step LLD Framework
1. **Clarify Use Cases & Constraints**: Functional scope, thread safety, extensibility, memory limits.
2. **Identify Core Entities & Contracts**: Separate immutable data models from behavioral interfaces.
3. **Wire Relationships with SOLID & Patterns**: Prefer composition, constructor injection, explicit access modifiers.
4. **Walk Through Main Flows & Edge Cases**: Network failure, duplicates, cancellation, concurrency.

### 4.2 Worked Example: Designing an Internal Analytics SDK
- **Requirements**: Send events to multiple backends (Firebase, Amplitude, Internal Server); scrub sensitive PII; batch & persist offline; make adding new vendors trivial.
- **Clean OOD Design**:
  - `AnalyticsEvent` (Immutable Value Object: `name`, `properties`, `timestamp`).
  - `AnalyticsDestination` (Interface: `track(event)`, `flush()`) -> **Adapter** per vendor (`FirebaseDestination`, `ServerDestination`).
  - `EventInterceptor` (**Chain of Responsibility**): `PiiScrubbingInterceptor`, `CommonMetadataInterceptor` (adds `appVersion`, `osVersion`).
  - `EventBatcher` / `EventStorage` (**Strategy**): Disk persistence when offline, flush every 50 events or 60s.
  - `AnalyticsTracker` (**Facade**): Single entry point for the rest of the app.

### 4.3 Code Smells to Catch During Reviews & Refactoring
- **God Class / Massive ViewModel**: >500–800 lines owning unrelated concerns -> split by use case or delegate.
- **Primitive Obsession**: Passing raw `String`/`Double` everywhere (`userId`, `currency`, `amount`) -> wrap in Value Objects / `@JvmInline value class` (`UserId`, `Money`).
- **Feature Envy**: A method in class A repeatedly inspects 5+ properties of class B -> move the logic into class B.
- **Boolean Flag Explosion**: `load(forceRefresh: Boolean, showLoading: Boolean, useCache: Boolean)` -> replace with a clear Enum/Sealed type (`LoadPolicy.CacheFirst`, `LoadPolicy.ForceNetwork`).

---

## 5. Self-Study Exercises
1. Implement an $O(1)$ **LRU Cache** in Kotlin or Swift from scratch in 15 minutes (cover `capacity == 0`, `capacity == 1`, and updating an existing key).
2. Implement **Lowest Common Ancestor** for two nodes in a View tree (both with and without a `parent` pointer).
3. Design the LLD interfaces/classes for a **Notification Manager** supporting In-App Banners, Local Notifications, and Push Notifications with priority queuing and rate-limiting.
4. Audit a large class from a past project: identify 3 SOLID violations or code smells and outline how you would refactor it.
