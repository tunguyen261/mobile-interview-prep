# Lesson 06: Soft Skills, Behavioral Mindset (STAR) & Mock Interview Q&A

## Learning Objectives
- Develop day-to-day **Senior Engineering Soft Skills** (RFCs, Code Reviews, Cross-Functional Collaboration, Tech Debt Negotiation, Mentoring).
- Prepare sharp, quantified **STAR stories** addressing *"Proactive, open-minded, strong sense of ownership, and eager to learn and grow"*.
- Practice answering cross-cutting Senior Mobile interview questions with clear root-cause analysis and trade-offs.

---

## 1. Day-to-Day Soft Skills of a Senior Mobile Engineer (3+ YoE)

At the Mid-Senior / Senior level, coding skill is table stakes. Your impact multiplies through communication, technical writing, and lifting the engineers around you.

### 1.1 Technical Writing: Concise RFCs & Design Docs
Before starting a large feature or architectural refactor, write a crisp 1–2 page document covering:
1. **Context & Problem**: What real user or developer pain are we solving? Include baseline metrics where possible.
2. **Goals & Non-Goals**: Explicitly define what is *out of scope* to prevent scope creep.
3. **Proposed Solution & Alternatives**: Present at least 2 options with a clear **Trade-off matrix** (Effort, Performance, Risk, Maintainability).
4. **Rollout, Testing & Monitoring Plan**: Feature flag strategy, success metrics, and rollback path.

### 1.2 Effective & Constructive Code Reviews
- **Signal severity explicitly**:
  - `Blocker / Must-fix`: Logic bugs, memory leaks, race conditions, security flaws, broken module boundaries.
  - `Suggestion`: Cleaner design or readability improvements.
  - `Nit`: Minor naming/style tweaks (never block a PR over nits).
- **Critique the code, never the person**: Say *"This escaping closure can capture `self` strongly and leak the ViewModel — suggest `[weak self]`"* rather than *"Why did you forget `weak self`?"*. Always explain **why** and propose a concrete alternative.

### 1.3 Cross-Functional Collaboration (PM, Design, Backend, QA)
- **Resolving Ambiguity**: Proactively surface edge cases PMs and Designers often miss: Empty, Loading, Error, Offline, small screens, dynamic font sizes, orientation changes, and rapid double-taps.
- **Negotiating Tech Debt with PMs**: Never say *"This code is ugly and needs a 2-week refactor."* Translate into **business impact**: *"Our tightly coupled checkout module currently takes 5 days per new payment provider and causes frequent regressions. Investing 3 days to extract a clean interface drops future integrations to 1 day and cuts production risk."*
- **Partnering with Backend**: Advocate for mobile-friendly APIs (cursor pagination, batched endpoints to prevent N+1, backward-compatible JSON evolution).

### 1.4 Estimation, Ownership & Mentoring
- **Responsible Estimation**: Factor in edge cases, unit tests, code review, analytics, and unknowns. If a deadline is at risk, **raise the flag early** with options/trade-offs rather than going silent until launch week.
- **Mentoring Juniors**: Avoid taking over the keyboard; guide them through debugging hypotheses, pair on tricky sections, and explain the *why* behind architectural choices.

---

## 2. Behavioral Interview — Senior STAR Framework

Interviewers look for **Ownership** and **Measurable Impact**, not *"I just completed tickets assigned to me."*

### Elevated STAR Structure
- **S (Situation)**: Brief context (1–2 sentences).
- **T (Task)**: The core technical or business challenge.
- **A (Action)** *(60% of your answer)*: What **you** initiated, alternatives you evaluated, and trade-offs you made.
- **R (Result + Reflection)**: **Concrete before/after numbers** (e.g., crash-free rate 98.2% -> 99.7%, cold start 2.4s -> 1.1s, build time -40%) + **systemic safeguards** you added so the issue never recurs.

### 5 Must-Have Stories to Prepare
1. **Proactive Performance / Architecture Impact**: Spotting an unassigned bottleneck (slow startup, memory leak, flaky builds, recurring tech debt), measuring it, driving the fix, and sharing before/after metrics.
2. **Strong Ownership During a Production Incident**: Triaging a major outage/crash spike, executing a fast mitigation (rollback/kill switch/hotfix), writing a blameless post-mortem, and hardening monitoring/tests.
3. **Open-Minded Technical Disagreement**: Disagreeing with a teammate or lead on architecture, listening genuinely, using objective criteria or a quick PoC to align — including times you changed your mind when shown better evidence.
4. **Fast Learning & Growth**: Jumping into an unfamiliar domain/internals layer (e.g., Perfetto/Instruments, native runtime, core platform SDK) and multiplying knowledge across the team.
5. **Mistake & Recovery**: A real engineering mistake you owned openly, how you mitigated the blast radius, and what engineering habit changed permanently afterward.

---

## 3. Mock Interview Q&A (Senior Answer Blueprints)

### Part A: System Architecture & Platform Thinking

**Q1: Your app has 50 screens and 15 mobile engineers. Builds take 8 minutes and PR conflicts happen daily. How do you evolve the architecture?**
- *Answer Blueprint*:
  - Adopt **Multi-module architecture**: `core/*` and `feature/*`, splitting each feature into lightweight `api` (interfaces, routes, public models) and encapsulated `impl` (UI, ViewModels, internal repos) to unlock incremental builds and build caching.
  - Standardize **Unidirectional Data Flow (MVI/MVVM)** and a shared Design System to eliminate duplicated UI logic.
  - Enforce module ownership (`CODEOWNERS`) and CI guardrails (lint, dependency graph rules, build-time tracking).

**Q2: Design Token Refresh when 5 concurrent API calls receive HTTP 401 simultaneously.**
- *Answer Blueprint*:
  - Without synchronization, all 5 calls hit `/refresh-token` in parallel -> race condition and potential server-side token revocation.
  - *Fix*: Synchronize via a `Mutex`/`synchronized` OkHttp `Authenticator` (Android) or a Swift `actor` storing an in-flight refresh `Task` (iOS).
  - Request #1 locks, checks if the stored token has already changed; if not, refreshes, persists the new token, and retries.
  - Requests #2–#5 enter the lock, see the stored token is now newer than their failed request's token, skip refreshing, attach the fresh token, and retry immediately.
  - If refresh itself fails (401/403), cleanly wipe session state and route to Login exactly once.

### Part B: Concurrency & Memory

**Q3 (Android): Why is `GlobalScope.launch` an anti-pattern? When do you legitimately need a scope outliving a ViewModel?**
- *Answer Blueprint*:
  - `GlobalScope` breaks **Structured Concurrency**: untied to any lifecycle, hard to test, prone to leaks and unhandled exceptions.
  - For work that must survive screen exit (e.g., finishing a save/telemetry flush), inject a controlled **`ApplicationScope`** (`CoroutineScope(SupervisorJob() + Dispatchers.Default)`) via DI — or use **WorkManager** if the work must survive process death.

**Q4 (iOS): Compare `weak` vs `unowned`. Is `[unowned self]` safe inside a network completion closure?**
- *Answer Blueprint*:
  - `weak` is optional and auto-zeroes to `nil` on deallocation (safe). `unowned` is non-optional and **crashes immediately** if accessed after deallocation.
  - Inside a network callback, `[unowned self]` is **unsafe** because the user may dismiss the screen before the response arrives -> `self` deallocates -> crash when the closure executes. Use `[weak self]` with `guard let self else { return }`.

**Q5 (General): Differentiate Concurrency vs Parallelism. When does adding more threads make an app slower?**
- *Answer Blueprint*:
  - **Concurrency** is structuring multiple tasks to make interleaved progress (even on 1 core). **Parallelism** is physically executing multiple tasks simultaneously across multiple CPU cores.
  - Too many threads degrade performance due to **Context Switching** (register save/restore, CPU L1/L2 cache thrashing), **Lock Contention**, and **Memory overhead** (~512KB–1MB stack per thread).

### Part C: Performance Debugging

**Q6: P90 Cold Startup Time regressed from 1.5s to 3.2s in the latest release. How do you investigate?**
- *Answer Blueprint*:
  1. Audit the git diff between releases (new SDKs in `Application.onCreate`/`AppDelegate`, DI graph growth, new `ContentProvider`s or dynamic frameworks).
  2. Capture **Perfetto / Instruments App Launch** traces on a physical Release build to isolate Pre-main/Process init vs App init vs First Frame.
  3. Determine whether Main Thread is **CPU-bound** (JSON parsing, reflection, DI) or **Blocked/Sleeping** (synchronous disk I/O, lock wait).
  4. Apply lazy initialization / off-main offloading / Baseline Profiles, re-measure P50/P90, and add CI startup regression checks.

---

## 4. Pre-Interview Final Checklist
- [ ] Code `LRUCache` + 2–3 Tree/Graph/Sliding Window problems cleanly without hints.
- [ ] Fluently explain your primary platform's memory & concurrency internals with real production bugs you fixed.
- [ ] Whiteboard an Offline-First Mobile System Design covering Caching, Sync, Pagination, and Token Refresh.
- [ ] Name and explain at least 3 profiling/tracing tools on your primary platform.
- [ ] Rehearse 5 quantified STAR stories out loud (2–3 minutes each).
