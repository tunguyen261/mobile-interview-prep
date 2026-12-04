# Lesson 04: iOS Deep Dive — Internals, Memory Management & Concurrency

## Learning Objectives
- Understand Swift & Objective-C runtime fundamentals (Value vs Reference semantics, Method Dispatch, Memory Layout, `objc_msgSend`).
- Master iOS SDK internals: App Launch (`dyld`), Core Animation Rendering Pipeline, and RunLoop mechanics.
- Master **ARC**, Side Tables, breaking **Retain Cycles**, and managing Memory Footprint / Jetsam limits.
- Achieve fluency across **GCD, OperationQueue, and Swift Concurrency (`async/await`, `Actor`, `Sendable`)**.

---

## 1. Swift & Objective-C Runtime Fundamentals

### 1.1 Value Types vs Reference Types & Copy-on-Write (CoW)
- **Value Types (`struct`, `enum`, `tuple`)**:
  - Copied by value (independent ownership -> thread-safe by default, no pure-struct retain cycles).
  - Usually allocated on the **Stack** (fast, zero ARC overhead). *Nuance*: A `struct` can still live on the **Heap** when it is a property of a `class`, captured by an escaping closure, or boxed in an Existential Container (`any Protocol`) larger than 3 words (24 bytes).
- **Copy-on-Write (CoW)**: `Array`, `Dictionary`, `Set`, and `String` are structs backed by a heap buffer. Assigning `var b = a` shares the buffer; only upon mutation when `isKnownUniquelyReferenced(&storage)` is `false` does Swift allocate and copy a new buffer.
- **Reference Types (`class`, `actor`, closures)**: Heap-allocated and managed by ARC.

### 1.2 Method Dispatch (Key to Swift Performance)
1. **Static / Direct Dispatch** (Fastest, enables compiler inlining): Used for `struct`, `enum`, `final class`, `private`/`static` methods, and protocol extension methods not declared in the protocol requirements.
2. **Table Dispatch (V-Table / Witness Table)**:
   - Non-final `class`: Uses a **V-Table** for inheritance/overriding.
   - Existential protocol (`any P`): Uses a **Protocol Witness Table (PWT)** + Existential Container (boxing/indirection cost). Prefer Generics (`some P` / `<T: P>`) so the compiler can perform **Specialization** and turn calls into Static Dispatch.
3. **Message Dispatch (`objc_msgSend`)** (Most dynamic, slowest):
   - Used for `@objc dynamic` and Objective-C. Resolves selectors via the `isa` pointer -> method cache -> class method list -> superclass -> Dynamic Method Resolution -> Message Forwarding.
   - Powers **KVO** and **Method Swizzling**.

---

## 2. iOS SDK & App Internals

### 2.1 App Launch & Linking (Pre-main vs Post-main)
- **Pre-main time** (before `main()` / `@main`):
  1. **`dyld`** loads the Mach-O binary and all dynamic libraries (`.dylib` / dynamic frameworks).
  2. **Rebase & Bind** (pointer fixups due to ASLR).
  3. **Obj-C runtime setup**: Class/category registration and selector uniquing.
  4. **Initializers**: Executes Obj-C `+load` methods and C++ static initializers.
  - *Optimization*: Minimize dynamic frameworks (use static or Mergeable Libraries) and eliminate heavy work inside `+load`.
- **Post-main time**: From `didFinishLaunchingWithOptions` until the first frame is committed and displayed.

### 2.2 Rendering Pipeline (UIKit & Core Animation)
- **`UIView` vs `CALayer`**: `UIView` handles layout and touch events (`UIResponder`); `CALayer` owns the graphical backing store and communicates with the out-of-process **Render Server** (`backboardd`).
- **Frame Display Cycle (16.6ms @ 60Hz / 8.3ms @ 120Hz ProMotion)**:
  1. **Layout**: `layoutSubviews()`, Auto Layout constraint solving.
  2. **Display**: `draw(_:)`, Core Graphics / text rendering into backing stores.
  3. **Prepare**: Image decoding (**major Main-Thread hitch source if done lazily on Main!**).
  4. **Commit**: Packages the layer tree over IPC to the Render Server for GPU rasterization.
- **Off-screen Rendering**: Occurs when the GPU must allocate a temporary off-screen buffer before compositing (extra RAM + GPU context switch). Common triggers: `shadow` without an explicit `shadowPath`, `layer.mask`, misused `shouldRasterize = true`, or complex `cornerRadius` + `masksToBounds`.

### 2.3 RunLoop
- Every `Thread` can have at most one `RunLoop` (Main Thread's RunLoop runs automatically; background threads do not start one by default).
- RunLoop uses `mach_msg()` to sleep with zero CPU when idle until an Input Source or Timer Source fires.
- **Classic Pitfall (`RunLoop.Mode`)**: Scrolling a `UIScrollView` switches the Main RunLoop from `.default` to `.tracking`. A `Timer` scheduled on `.default` **pauses while scrolling**; add it to `.common` mode to keep it firing.

---

## 3. Memory Management (ARC)

### 3.1 ARC Mechanics & Side Tables
- ARC (Automatic Reference Counting) is **compile-time** memory management: the compiler inserts `retain`/`release` calls deterministically with no GC stop-the-world pauses.
- **`strong`**: Increments strong refcount.
- **`weak`**: Does not keep the object alive; zeroed to `nil` automatically on deallocation (Zeroing Weak Reference). Since Swift 4+, `weak` references point to a **Side Table**, allowing the object's main storage to be freed as soon as strong count hits 0, while the tiny side table is freed when weak count hits 0.
- **`unowned`**: Non-optional, does not increment strong count; **crashes immediately** if accessed after deallocation. Only use when the referenced object is guaranteed to outlive the holder.

### 3.2 Breaking Retain Cycles
1. **Closures**: Closures are reference types and capture variables **strongly** by default.
   - *Non-escaping closures* (`Array.map`, `UIView.animate`): Execute synchronously before returning -> no permanent retain cycle.
   - *Escaping closures* (network callbacks, stored properties): Use `[weak self]` to break `self -> closure -> self`.
2. **Delegates**: Always declare `weak var delegate: SomeDelegate?` (constrain protocol to `AnyObject`).
3. **`Timer` & `NotificationCenter`**: `Timer.scheduledTimer` strongly retains its `target` until `invalidate()` -> use block-based APIs with `[weak self]`.
4. **Structs Holding Classes**: A `struct` holding a reference to a `class` (or closure) can still participate in a retain cycle if that class retains the owner of the struct.

### 3.3 Memory Footprint & Jetsam
- iOS has no disk swap (only compressed memory). When **Dirty Memory** (heap allocations, decoded images, framework data) exceeds the device limit, **Jetsam** terminates the app immediately (**FOOM — Foreground Out Of Memory**).
- Wrap tight loops creating bridged Objective-C/Foundation objects (e.g., batch-processing `UIImage`s) in **`@autoreleasepool { }`** so temporary allocations are reclaimed per iteration instead of waiting for the RunLoop drain.

---

## 4. Multithreading & Concurrency

### 4.1 GCD & OperationQueue
- **Serial vs Concurrent Queues** + **Sync vs Async**:
  - **Classic Deadlock**: Calling `DispatchQueue.main.sync { }` from the Main Thread (or `serialQueue.sync` from within the same `serialQueue`).
- **Thread Explosion**: GCD's thread pool caps around ~64 threads. Dispatching many blocking operations (locks, sync I/O, `DispatchSemaphore.wait()`) onto concurrent queues spawns threads rapidly -> wastes RAM (~512KB stack per thread), causes heavy context switching, and risks watchdog hangs.
- **Priority Inversion**: A low-QoS thread holds a lock needed by a `.userInteractive` thread. OS priority inheritance works with owner-aware locks (`os_unfair_lock`, `NSLock`, `DispatchQueue.sync`), but **NOT with `DispatchSemaphore`** (semaphores have no thread owner).
- **Synchronization**: `DispatchBarrier` (reader-writer pattern on a custom concurrent queue), `NSLock`, `os_unfair_lock`, `OSAllocatedUnfairLock` (iOS 16+).
- **`OperationQueue`**: Built atop GCD; ideal when you need explicit **task dependencies**, **cancellation**, KVO state tracking, and `maxConcurrentOperationCount`.

### 4.2 Swift Concurrency (`async/await`, `Actor`, `Sendable`)
- **Cooperative Thread Pool**:
  - Limits worker threads to roughly the **number of CPU cores**, eliminating Thread Explosion and minimizing context switches.
  - **Golden Rule**: Never call blocking primitives (`sleep()`, `semaphore.wait()`, heavy synchronous file/network I/O) inside Swift Concurrency tasks — you will starve the cooperative pool!
- **Structured vs Unstructured Concurrency**:
  - Structured: `async let`, `withTaskGroup` — automatic lifetime scoping, cancellation propagation, and priority escalation.
  - Unstructured: `Task { }` (inherits actor context & priority), `Task.detached { }` (inherits nothing). Remember to store and `cancel()` unstructured tasks on teardown (or use SwiftUI's `.task` modifier).
- **Actor & Actor Reentrancy (Top Senior Interview Topic!)**:
  - `actor` prevents **Data Races** by serializing access to mutable state.
  - **Actor Reentrancy Trap**: Whenever code inside an `actor` hits `await`, the actor **suspends and yields**, allowing another caller to enter! Therefore, actor state **may have changed** after `await` resumes.
  - *Classic Example*: An `ImageCache` actor checks `if let img = cache[url] { return img }`, then calls `let img = await download(url)`. Two concurrent callers for the same URL both see a cache miss and download the image twice!
  - *Solution*: Store an **in-flight `Task`** in the dictionary (`enum CacheEntry { case inProgress(Task<UIImage, Error>), case ready(UIImage) }`) *before* awaiting.
- **`@MainActor` & `Sendable`**:
  - `@MainActor` guarantees execution on the Main Thread.
  - `Sendable` marks types safe to cross concurrency domains, enabling compile-time Data Race safety (Swift 6 strict concurrency).

---

## 5. Self-Check Questions (iOS)
1. Why is `DispatchSemaphore` more vulnerable to Priority Inversion than `NSLock` or `os_unfair_lock`?
2. Explain **Actor Reentrancy** and write pseudocode for deduplicating concurrent image downloads (or token refreshes) using a Swift `actor`.
3. Under what circumstances can a Swift `struct` still incur Heap allocation and ARC retain/release overhead?
