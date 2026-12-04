# Bộ Bài Giảng Ôn Tập: Senior / Mid-Senior Mobile Engineer (3+ Năm Kinh Nghiệm)

> **Chuyển ngôn ngữ:** [English](../en/README.md) | [Trang chủ](../README.md)

Thư mục này chứa trọn bộ **11 bài giảng tự học** được biên soạn toàn diện theo yêu cầu tuyển dụng **Mobile Engineer (3+ năm kinh nghiệm)** — phủ đầy đủ từ nền tảng cốt lõi (**Architecture, DSA/OOP, State Management, Memory & Concurrency**) tới năng lực **Platform-level, Performance, Tooling, Testing/Security, Build & CI/CD Deployment, AI-assisted Engineering và Kỹ năng mềm**.

---

## Mục Lục Bài Giảng (11 Bài)

| # | Bài giảng | Nội dung trọng tâm |
| :---: | :--- | :--- |
| 01 | [01-system-architecture-and-platform-thinking.md](./01-system-architecture-and-platform-thinking.md) | App Architecture (MVVM/MVI/Clean), Modularization (`api`/`impl`), DI, Mobile System Design (Offline-first, Sync, Token Refresh, SDK Design) |
| 02 | [02-algorithms-data-structures-and-oop.md](./02-algorithms-data-structures-and-oop.md) | DSA trọng tâm, bài toán Mobile (LRU Cache, Rate Limiter, Diffing), OOP, SOLID, Design Patterns, **Low-Level Design (LLD/OOD) & Code Smells** |
| 03 | [03-android-internals-memory-concurrency.md](./03-android-internals-memory-concurrency.md) | Chuyên sâu Android: Kotlin/JVM internals, Binder IPC, Rendering/Compose, JVM/ART Memory & Leaks, Looper/Handler, Java Concurrency, Coroutines & Flow |
| 04 | [04-ios-internals-memory-concurrency.md](./04-ios-internals-memory-concurrency.md) | Chuyên sâu iOS: Swift/Obj-C Runtime & Dispatch, dyld, Core Animation, RunLoop, ARC & Retain Cycles, GCD, OperationQueue & Swift Concurrency/Actors |
| 05 | [05-performance-optimization.md](./05-performance-optimization.md) | Quy trình Profiling & Tracing, tối ưu 5 trụ cột: App Startup, CPU/UI Jank, Memory/OOM, Battery, Network + Case study xử lý sự cố |
| 06 | [06-behavioral-and-mock-interview.md](./06-behavioral-and-mock-interview.md) | **Kỹ năng mềm thực chiến (RFC, Code Review, Cross-functional, Mentoring)**, khung STAR & bộ câu hỏi Mock Interview chuẩn Senior |
| 07 | [07-state-management-deep-dive.md](./07-state-management-deep-dive.md) | Quản lý State chuyên sâu: UDF, Make Illegal States Unrepresentable, One-time Events (Side Effects), Process Death & State Restoration, bẫy Compose & SwiftUI |
| 08 | [08-ai-assisted-engineering.md](./08-ai-assisted-engineering.md) | Cách sử dụng AI hiện đại cho Mobile Engineer: Spec-first workflow, kỹ năng review/chặn 6 bẫy ẩn của AI, và tư duy tích hợp AI (Streaming SSE, On-device ML) |
| 09 | [09-testing-security-and-release.md](./09-testing-security-and-release.md) | Test Pyramid, Fake vs Mock, Async/Snapshot Test; Mobile Security (Keystore/Keychain, SSL Pinning, Obfuscation); CI/CD, Feature Flags & Staged Rollout |
| 10 | [10-tooling-persistence-navigation-and-debugging.md](./10-tooling-persistence-navigation-and-debugging.md) | Build Tooling (Gradle/R8 vs Xcode/Linking/dSYM), Production Debugging (ANR `traces.txt`, `0x8badf00d`, Jetsam), SQLite WAL/Migration & Deep Link Architecture |
| 11 | [11-build-and-cicd-deployment-guide.md](./11-build-and-cicd-deployment-guide.md) | Hướng dẫn thực chiến Build App & CI/CD Deployment: Flavors/`.xcconfig`, Code Signing tự động (Play App Signing, Fastlane Match, ASC API Key), mẫu GitHub Actions + Fastlane |

---

## Lộ Trình Tự Học Gợi Ý (5 Tuần)

- **Tuần 1 — Platform Internals & Memory**: Đọc kỹ **Bài 03 (Android)** hoặc **Bài 04 (iOS)** + thực hành mở Profiler/Instruments trên app thật.
- **Tuần 2 — Concurrency, State & DSA/OOD**: Ôn lại phần Concurrency + **Bài 07 (State Management)** + **Bài 02 (DSA, OOP & LLD)**, code lại 15–20 bài DSA và `LRUCache`.
- **Tuần 3 — Architecture & Platform Tooling**: Học **Bài 01 (System Design)** + **Bài 10 (Build Tooling, SQLite, Deep Linking, Crash/ANR Debugging)**. Tự vẽ 3 hệ thống (News Feed, Image Loader, Offline-first Sync).
- **Tuần 4 — Performance, Quality, Security, CI/CD & AI**: Học **Bài 05 (Performance)** + **Bài 09 (Testing, Security, Release)** + **Bài 11 (Build & CI/CD Deployment)** + **Bài 08 (AI-Assisted Engineering)**.
- **Tuần 5 — Soft Skills & Mock Interview**: Học **Bài 06**, viết ra 5 câu chuyện STAR có số liệu thực tế và luyện trả lời to thành tiếng theo thời gian giới hạn.
