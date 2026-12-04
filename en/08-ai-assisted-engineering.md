# Lesson 08: Modern AI-Assisted Engineering for Mobile Developers

## Learning Objectives
- Use AI coding assistants/agents as a **high-leverage engineering multiplier** without eroding architectural integrity or code quality.
- Catch the **6 subtle failure modes** AI frequently introduces in mobile codebases (concurrency, memory leaks, hallucinated APIs, security flaws).
- Understand the fundamentals of **shipping AI-powered features inside Mobile Apps** (Cloud LLM streaming UX, On-Device ML, latency, cost, and privacy).

---

## 1. High-Leverage AI Coding Workflow

Average developers use AI to *"generate code fast and copy-paste."* Senior engineers run a disciplined **Spec -> Context -> Small Diff -> Strict Verification** loop:

### 1.1 Spec-First & Context Engineering
- **Avoid vague prompts** like *"Build a shopping cart screen."* AI will guess architecture, pull in unwanted libraries, or break team conventions.
- **Supply tight context & constraints**:
  1. **Behavior & Edge Cases**: Loading/empty/error states, offline behavior, race conditions to prevent.
  2. **Architecture & Local Conventions**: MVI vs MVVM, DI framework, state primitives, plus 1–2 existing reference files so the output matches repo style.
  3. **Guardrails**: `minSdk` / iOS deployment target, zero new dependencies, mandatory unit tests.

### 1.2 Plan First, Iterate in Small Diffs
- For any change touching >3–4 files, ask the AI for a **design/implementation plan first**. Correcting a flawed design takes 30 seconds; untangling 800 lines of bad generated code takes hours.
- Slice into verifiable milestones: `1. Domain contracts & models` -> `2. Core implementation` -> `3. Unit tests` -> `4. UI wiring`.

### 1.3 Where AI Excels (Maximize Leverage Here)
- Mechanical boilerplate (DTO <-> Domain mappers, test Fakes/fixtures, serialization boilerplate).
- Generating thorough edge-case Unit Tests (nulls, empty lists, timeouts, cancellation, concurrency races).
- Rapidly explaining unfamiliar legacy modules, complex stack traces, or crash logs.
- Comparing architectural trade-offs and drafting initial RFCs / PR descriptions.
- Large-scale mechanical migrations (XML -> Compose, completion handlers -> `async/await`, `LiveData` -> `StateFlow`).

---

## 2. The #1 Skill: Reviewing & Verifying AI-Generated Code

> **Ownership Mindset**: *"AI may draft the code, but **you** own 100% of what ships to millions of user devices."*

### 6 Classic Mobile Traps AI Frequently Produces
1. **Hallucinated or Deprecated APIs**: Inventing non-existent parameters or reaching for outdated patterns (`AsyncTask`, legacy `ObservableObject` when the codebase uses iOS 17 `@Observable`, deprecated Compose modifiers).
2. **Subtle Concurrency & Lifecycle Bugs**:
   - Using `GlobalScope` or swallowing `CancellationException` inside `catch (e: Exception)`.
   - Forgetting `[weak self]` in escaping closures or ignoring **Actor Reentrancy** in Swift `actor`s.
   - Running heavy work (JSON parsing, image decoding, DB queries) on the Main Thread.
3. **Memory Leaks & Performance Regressions**:
   - Instantiating `DateFormatter`/`SimpleDateFormat`/`Regex` inside scroll/bind loops.
   - Decoding full-res images without downsampling or forgetting to unregister observers.
4. **Over-Engineering & Duplication**: Introducing unnecessary abstraction layers or re-implementing helpers that already exist in `core/` modules.
5. **Security & Privacy Violations**:
   - Storing auth tokens in plain `SharedPreferences`/`UserDefaults` instead of Keystore/Keychain.
   - Logging tokens or PII to stdout/analytics.
   - **Data Hygiene**: Never paste production secrets, API keys, or customer PII into unapproved external AI tools.
6. **Tautological ("Fake Green") Tests**: Tests that mock everything and assert back the mocked return value — always passing while catching zero real bugs!

### 30-Second Pre-Commit Verification Checklist
- [ ] Do I understand **every single line** in this diff? (If not, do not merge.)
- [ ] Did I audit Threading (Main vs Background), Lifecycle, and Memory Leaks?
- [ ] Does it respect module boundaries and team conventions?
- [ ] Did I run build, lint, unit tests, and manually verify real edge cases on device/simulator?

---

## 3. Product Engineering: Integrating AI Features into Mobile Apps

When asked how to architect an AI-powered mobile feature (chat assistant, smart summary, document scanner):

### 3.1 Cloud LLM Integration
- **Never hardcode LLM API keys in the mobile client!** Always route through a **Backend Proxy** for key protection, rate limiting, cost tracking, prompt versioning, and safety guardrails.
- **Perceived Latency UX**: LLMs take 2–10s to complete -> use **Streaming (SSE — Server-Sent Events or WebSockets)** to render tokens incrementally, support clean cancellation (**Stop Generating**), and throttle/optimize Markdown re-rendering so scrolling stays at 60/120fps.
- **Structured Outputs & Fallbacks**: Always validate AI-generated JSON schemas defensively and render graceful fallback UI when outputs are malformed.

### 3.2 On-Device AI (Edge ML)
- **Frameworks**: Apple **Core ML / Foundation Models**, Google **LiteRT (TensorFlow Lite) / MediaPipe / ML Kit / Gemini Nano (AICore)**.
- **When to choose On-Device over Cloud**:
  - **Ultra-low latency** (real-time camera frames, OCR, instant voice transcription).
  - **Offline availability & strict privacy** (sensitive data never leaves the device).
  - **Zero per-request server inference cost** at massive scale.
- **Mobile Trade-offs**: Model weights bloat app binary size (download models **on-demand** instead of bundling inside APK/IPA), spike RAM/NPU/GPU usage, and trigger thermal throttling & battery drain.

---

## 4. Common Interview Questions About AI
1. *"How do you use AI in your daily engineering workflow? Share one case where it accelerated you significantly and one case where it introduced a bug you had to catch."*
2. *"How do you prevent codebase quality from degrading when a whole mobile team ships AI-generated code at high velocity?"*
   - *Key points*: Automated CI guardrails (strict linters, static analysis, architecture tests, Swift 6 strict concurrency, meaningful test review), small focused PRs, and a strict human-ownership code review culture.
