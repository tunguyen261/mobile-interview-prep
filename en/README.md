# Senior / Mid-Senior Mobile Engineer (3+ YoE) — Study Curriculum (English)

> **Switch language:** [Tiếng Việt](../vi/README.md) | [Repository Home](../README.md)

This folder contains the complete **11-lesson English self-study curriculum** tailored for **3+ YoE Mobile Engineers** aiming for Senior / Platform-minded roles — covering **System Architecture, DSA & OOP/LLD, Android & iOS Internals, Memory & Concurrency, State Management, Performance Optimization, AI-Assisted Engineering, Testing/Security/CI-CD, Build & Deployment Pipelines, Tooling, and Soft Skills**.

---

## Curriculum Index (11 Lessons)

| # | Lesson | Core Focus |
| :---: | :--- | :--- |
| 01 | [01-system-architecture-and-platform-thinking.md](./01-system-architecture-and-platform-thinking.md) | App Architecture (MVVM/MVI/Clean), Modularization (`api`/`impl`), DI, Mobile System Design (Offline-first, Sync, Token Refresh, SDK Design) |
| 02 | [02-algorithms-data-structures-and-oop.md](./02-algorithms-data-structures-and-oop.md) | Core DSA patterns, Mobile classics (LRU Cache, Rate Limiter, Diffing), OOP, SOLID, Design Patterns, **Low-Level Design (LLD/OOD) & Code Smells** |
| 03 | [03-android-internals-memory-concurrency.md](./03-android-internals-memory-concurrency.md) | Android Deep Dive: Kotlin/JVM internals, Binder IPC, Rendering/Compose, JVM/ART Memory & Leaks, Looper/Handler, Java Concurrency, Coroutines & Flow |
| 04 | [04-ios-internals-memory-concurrency.md](./04-ios-internals-memory-concurrency.md) | iOS Deep Dive: Swift/Obj-C Runtime & Dispatch, `dyld`, Core Animation, RunLoop, ARC & Retain Cycles, GCD, OperationQueue & Swift Concurrency/Actors |
| 05 | [05-performance-optimization.md](./05-performance-optimization.md) | Profiling & Tracing workflow, tuning the 5 pillars (Startup, CPU/UI Jank, Memory/OOM, Battery, Network) + real-world case study |
| 06 | [06-behavioral-and-mock-interview.md](./06-behavioral-and-mock-interview.md) | **Senior Soft Skills (RFCs, Code Reviews, Cross-Functional Collaboration, Mentoring)**, STAR stories & Mock Interview Q&A |
| 07 | [07-state-management-deep-dive.md](./07-state-management-deep-dive.md) | State Management Deep Dive: UDF, Make Illegal States Unrepresentable, One-Time Events, Process Death & State Restoration, Compose & SwiftUI pitfalls |
| 08 | [08-ai-assisted-engineering.md](./08-ai-assisted-engineering.md) | Modern AI-Assisted Engineering: Spec-first workflow, catching 6 subtle AI mobile traps, and architecting AI features (Streaming SSE, On-Device ML) |
| 09 | [09-testing-security-and-release.md](./09-testing-security-and-release.md) | Test Pyramid, Fakes vs Mocks, Async/Snapshot tests; Mobile Security (Keystore/Keychain, SSL Pinning, Obfuscation); CI/CD, Feature Flags & Staged Rollout |
| 10 | [10-tooling-persistence-navigation-and-debugging.md](./10-tooling-persistence-navigation-and-debugging.md) | Build Tooling (Gradle/R8 vs Xcode/Linking/dSYM), Production Debugging (ANR `traces.txt`, `0x8badf00d`, Jetsam), SQLite WAL/Migrations & Deep Link Architecture |
| 11 | [11-build-and-cicd-deployment-guide.md](./11-build-and-cicd-deployment-guide.md) | Practical Build & CI/CD Deployment Guide: Flavors/`.xcconfig`, Automated Code Signing (Play App Signing, Fastlane Match, ASC API Key), GitHub Actions + Fastlane templates |

---

## Suggested 5-Week Study Roadmap

- **Week 1 — Platform Internals & Memory**: Study **Lesson 03 (Android)** or **Lesson 04 (iOS)** while actively profiling a real app with Android Studio Profiler / Perfetto or Xcode Instruments.
- **Week 2 — Concurrency, State & DSA/OOD**: Revisit Concurrency + **Lesson 07 (State Management)** + **Lesson 02 (DSA, OOP & LLD)**; code 15–20 DSA problems and `LRUCache` from scratch.
- **Week 3 — System Design & Platform Tooling**: Study **Lesson 01 (System Design)** + **Lesson 10 (Tooling, SQLite, Deep Linking, Crash/ANR Debugging)**. Whiteboard 3 systems (News Feed, Image Loader, Offline-first Sync).
- **Week 4 — Performance, Quality, Security, CI/CD & AI**: Study **Lesson 05 (Performance)** + **Lesson 09 (Testing, Security, Release)** + **Lesson 11 (Build & CI/CD Deployment)** + **Lesson 08 (AI-Assisted Engineering)**.
- **Week 5 — Soft Skills & Mock Interviews**: Study **Lesson 06**, write 5 quantified STAR stories, and practice explaining them out loud within 2–3 minutes each.
