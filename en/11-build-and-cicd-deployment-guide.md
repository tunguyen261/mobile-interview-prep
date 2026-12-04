# Lesson 11: Practical Mobile Build Pipeline & CI/CD Deployment Guide (Android & iOS)

## Learning Objectives
- Configure multi-environment builds (`dev`, `staging`, `prod`) cleanly and securely on both Android and iOS.
- Master **Automated Code Signing on CI/CD** (Upload Keystores, Play App Signing, Fastlane Match, App Store Connect API Key `.p8`) — the #1 failure point in Mobile DevOps.
- Architect an end-to-end **PR -> QA/Beta -> Production Store pipeline** with real **GitHub Actions + Fastlane** templates.
- Optimize CI speed, runner costs, reproducibility, and release security at a Senior / Platform level.

---

## 1. Multi-Environment Build Configuration

A production mobile app must allow `Dev`, `Staging`, and `Prod` builds to coexist side-by-side on the same test device without overwriting each other — while **never committing production secrets to Git**.

### 1.1 Android: `buildTypes` + `productFlavors`
- **`buildTypes`**: Control *how* the binary is built (`debug`: debuggable, R8 disabled for fast iteration; `release`: R8 minification, resource shrinking, release signing).
- **`productFlavors`**: Control *which environment/variant* (`dev`, `staging`, `prod`).

```kotlin
// app/build.gradle.kts
android {
    flavorDimensions += "env"
    productFlavors {
        create("dev") {
            dimension = "env"
            applicationIdSuffix = ".dev"
            versionNameSuffix = "-dev"
            buildConfigField("String", "API_BASE_URL", "\"https://api.dev.example.com\"")
        }
        create("staging") {
            dimension = "env"
            applicationIdSuffix = ".staging"
            versionNameSuffix = "-stg"
            buildConfigField("String", "API_BASE_URL", "\"https://api.staging.example.com\"")
        }
        create("prod") {
            dimension = "env"
            buildConfigField("String", "API_BASE_URL", "\"https://api.example.com\"")
        }
    }
    buildTypes {
        getByName("release") {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```
> **Security Note**: `buildConfigField` is strictly for non-secret configuration (base URLs, public keys). **Never** store private API secrets here — they can be decompiled in seconds.

### 1.2 iOS: `Schemes`, `Build Configurations` & `.xcconfig`
Avoid editing Xcode Build Settings by hand across targets (a major source of `.pbxproj` merge conflicts). Externalize settings into **`.xcconfig`** files:
```text
Config/
├── Base.xcconfig          # Shared defaults
├── Dev.xcconfig           # PRODUCT_BUNDLE_IDENTIFIER = com.app.example.dev, API_BASE_URL = ...
├── Staging.xcconfig       # PRODUCT_BUNDLE_IDENTIFIER = com.app.example.staging
└── Prod.xcconfig          # PRODUCT_BUNDLE_IDENTIFIER = com.app.example
```
- Map each Build Configuration (`Debug-Dev`, `Release-Dev`, `Release-Staging`, `Release-Prod`) to its Scheme and reference values in `Info.plist` via `$(API_BASE_URL)`.
- Escape `//` in `.xcconfig` URLs as `https:/$()/api.example.com` so Xcode does not treat `//` as a comment!

---

## 2. Automated Code Signing on CI/CD

### 2.1 Android Signing
- **Upload Key vs Play App Signing**:
  - Always opt into **Play App Signing** in Google Play Console: Google safeguards the true *App Signing Key*, while your CI signs `.aab` bundles with a rotatable **Upload Key** (`.jks` / `.keystore`). If the Upload Key is ever lost or compromised, Google can reset it without losing your app!
- **Handling Keystores Securely on CI**:
  1. Never commit `.jks` files to your repository.
  2. Base64-encode the keystore: `base64 -i release-upload.jks | pbcopy`.
  3. Store in CI Secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
  4. Decode transiently to `/tmp/upload.jks` during the build, pass credentials via environment variables, and wipe the file in an `if: always()` cleanup step.

### 2.2 iOS Signing (Industry Standard: Fastlane Match + App Store Connect API Key)
- **Never use personal Apple IDs + 2FA on CI** (sessions expire constantly). Generate an **App Store Connect API Key** (`.p8` + `Key ID` + `Issuer ID`) for headless, non-expiring authentication.
- **Sync Certificates & Provisioning Profiles via `fastlane match`**:
  - Stores AES-encrypted certificates and profiles in a dedicated private Git repo (or S3/GCS bucket).
  - Every engineer and CI runner shares one deterministic Distribution Certificate & Profile — eliminating the classic *"someone clicked Automatically Manage Signing and revoked everyone's cert"* failure.
  - On CI, always run in **`readonly: true`** mode (`match(type: "appstore", readonly: true)`) and invoke `setup_ci` (creates an unlocked **temporary keychain** on the macOS runner so `codesign` never hangs waiting for a GUI Keychain password prompt!).

---

## 3. Versioning & Release Branching Strategy

### 3.1 Semantic Versioning & Monotonic Build Numbers
- **Version Name (`1.14.2`)**: User-facing `MAJOR.MINOR.PATCH`.
- **Build Number (`versionCode` on Android / `CFBundleVersion` on iOS)**: Must be a **strictly increasing integer** on every Play Console / TestFlight upload.
  - *Best Practice*: Never bump build numbers manually in PRs (creates merge conflicts). Derive them automatically on CI from `GITHUB_RUN_NUMBER` (plus a historical offset if needed) or `latest_testflight_build_number + 1`.

### 3.2 Proven Mobile Release Branching
- **Trunk-Based Development + Release Trains**:
  - All PRs merge into `main`, with unfinished work gated behind **Feature Flags**.
  - On a predictable cadence (e.g., weekly/bi-weekly), cut `release/v1.14.0` -> run QA regression -> cherry-pick bugfixes only -> release to stores -> cherry-pick/merge fixes back to `main` and tag `v1.14.0`.

---

## 4. End-to-End CI/CD Pipeline Architecture

```text
[Pull Request] ──> Lint / Static Analysis ──> Compile ──> Unit & Snapshot Tests ──> PR Status Report
                                                                                        │
[Merge main / dev] ──> Build Staging (APK/IPA) ──> Firebase App Distribution / TestFlight (QA)
                                                                                        │
[Tag v*.*.* / Manual Dispatch + Approval Gate]
   ├── Android (Linux Runner): Build Signed AAB ──> Upload mapping.txt ──> Play Store (Internal/Staged Rollout)
   └── iOS (macOS Runner):     match + Build IPA ──> Upload .dSYM      ──> TestFlight / App Store Connect
```

### 4.1 Reference `Fastfile` Templates (Fastlane)

#### Android (`android/fastlane/Fastfile`)
```ruby
default_platform(:android)

platform :android do
  desc "Build Staging APK and distribute to QA via Firebase"
  lane :beta do
    gradle(task: "assembleStagingRelease")
    firebase_app_distribution(
      app: ENV["FIREBASE_ANDROID_APP_ID"],
      groups: "qa-team",
      release_notes: last_git_commit[:message]
    )
  end

  desc "Build signed Production AAB and upload to Google Play (Staged Rollout)"
  lane :release do
    gradle(
      task: "bundleProdRelease",
      properties: {
        "android.injected.signing.store.file" => ENV["KEYSTORE_PATH"],
        "android.injected.signing.store.password" => ENV["ANDROID_KEYSTORE_PASSWORD"],
        "android.injected.signing.key.alias" => ENV["ANDROID_KEY_ALIAS"],
        "android.injected.signing.key.password" => ENV["ANDROID_KEY_PASSWORD"],
        "versionCode" => ENV["CI_BUILD_NUMBER"]
      }
    )
    upload_to_play_store(
      track: "production",
      rollout: "0.05", # Start with 5% staged rollout
      aab: "app/build/outputs/bundle/prodRelease/app-prod-release.aab",
      mapping: "app/build/outputs/mapping/prodRelease/mapping.txt",
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end
end
```

#### iOS (`ios/fastlane/Fastfile`)
```ruby
default_platform(:ios)

platform :ios do
  desc "Build and upload Production IPA to TestFlight / App Store Connect"
  lane :release do
    setup_ci # Creates temporary unlocked keychain on CI runner

    api_key = app_store_connect_api_key(
      key_id: ENV["ASC_KEY_ID"],
      issuer_id: ENV["ASC_ISSUER_ID"],
      key_content: ENV["ASC_PRIVATE_KEY_P8"],
      is_key_content_base64: true
    )

    match(type: "appstore", readonly: true, api_key: api_key)

    increment_build_number(build_number: ENV["CI_BUILD_NUMBER"])

    build_app(
      scheme: "MyApp-Prod",
      export_method: "app-store",
      clean: true,
      output_directory: "./build"
    )

    upload_to_testflight(
      api_key: api_key,
      skip_waiting_for_build_processing: true
    )

    # Always archive & upload dSYMs for crash symbolication
    upload_symbols_to_crashlytics(dsym_path: "./build/MyApp.app.dSYM.zip")
  end
end
```

### 4.2 Reference GitHub Actions Workflow (`.github/workflows/release.yml`)
```yaml
name: Mobile Production Release

on:
  workflow_dispatch:
    inputs:
      platform:
        description: "Target platform"
        type: choice
        options: [both, android, ios]
        default: both

jobs:
  release-android:
    if: inputs.platform == 'both' || inputs.platform == 'android'
    runs-on: ubuntu-latest # Run Android on Linux (~10x cheaper than macOS!)
    environment: production # Enforce Required Reviewers approval gate
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Setup Gradle Caching
        uses: gradle/actions/setup-gradle@v4

      - name: Decode Upload Keystore
        run: echo "$ANDROID_KEYSTORE_BASE64" | base64 --decode > /tmp/upload.jks
        env:
          ANDROID_KEYSTORE_BASE64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}

      - name: Setup Ruby & Fastlane
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
          bundler-cache: true
          working-directory: android

      - name: Build & Upload AAB to Google Play
        working-directory: android
        env:
          KEYSTORE_PATH: /tmp/upload.jks
          ANDROID_KEYSTORE_PASSWORD: ${{ secrets.ANDROID_KEYSTORE_PASSWORD }}
          ANDROID_KEY_ALIAS: ${{ secrets.ANDROID_KEY_ALIAS }}
          ANDROID_KEY_PASSWORD: ${{ secrets.ANDROID_KEY_PASSWORD }}
          SUPPLY_JSON_KEY_DATA: ${{ secrets.GOOGLE_PLAY_SERVICE_ACCOUNT_JSON }}
          CI_BUILD_NUMBER: ${{ github.run_number }}
        run: bundle exec fastlane android release

      - name: Cleanup Keystore
        if: always()
        run: rm -f /tmp/upload.jks

  release-ios:
    if: inputs.platform == 'both' || inputs.platform == 'ios'
    runs-on: macos-15 # Reserve macOS runners strictly for iOS builds
    environment: production
    steps:
      - uses: actions/checkout@v4

      - name: Select Xcode Version
        run: sudo xcode-select -s /Applications/Xcode_16.2.app/Contents/Developer

      - name: Cache SwiftPM / CocoaPods
        uses: actions/cache@v4
        with:
          path: |
            ios/Pods
            ~/Library/Developer/Xcode/DerivedData/SourcePackages
          key: ios-deps-${{ hashFiles('ios/Podfile.lock', 'ios/*.xcodeproj/project.xcworkspace/xcshareddata/swiftpm/Package.resolved') }}

      - name: Setup Ruby & Fastlane
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: "3.3"
          bundler-cache: true
          working-directory: ios

      - name: Build & Upload IPA to TestFlight
        working-directory: ios
        env:
          ASC_KEY_ID: ${{ secrets.ASC_KEY_ID }}
          ASC_ISSUER_ID: ${{ secrets.ASC_ISSUER_ID }}
          ASC_PRIVATE_KEY_P8: ${{ secrets.ASC_PRIVATE_KEY_P8 }}
          MATCH_PASSWORD: ${{ secrets.MATCH_PASSWORD }}
          MATCH_GIT_BASIC_AUTHORIZATION: ${{ secrets.MATCH_GIT_BASIC_AUTHORIZATION }}
          CI_BUILD_NUMBER: ${{ github.run_number }}
        run: bundle exec fastlane ios release
```

---

## 5. Optimizing CI Speed, Cost & Security

### 5.1 Speed & Cost Optimization
- **Right-Size Runners by OS**: macOS CI minutes typically cost **~10x Linux minutes**. Run Android builds, linters, and shared scripts on `ubuntu-latest`; reserve macOS strictly for Xcode builds and iOS Simulator tests.
- **Pin Every Toolchain Version**: Lock JDK, Gradle Wrapper, Xcode version, Ruby (`Gemfile.lock`), and CocoaPods/SPM lockfiles for **Reproducible Builds** (checking out a 6-month-old release tag must still compile deterministically).
- **Aggressive Caching**:
  - Android: `gradle/actions/setup-gradle` (caches `~/.gradle/caches`, Build Cache, and Configuration Cache).
  - iOS: Cache `Pods/`, SwiftPM `SourcePackages`, and adopt Remote Build Caching (Tuist / Bazel) at larger team scales.
- **Fail Fast & Cancel Redundant Runs**: Configure `concurrency: { group: ..., cancel-in-progress: true }` on PR workflows so pushing a new commit cancels stale runs immediately; run fast Lint/Unit Tests before slow binary builds.

### 5.2 Pipeline Security Best Practices
- **Environment Protection Rules**: Require **Manual Approval** from a Tech Lead / Release Manager and restrict Production secrets strictly to protected branches (`main`, `release/*`) — never expose release secrets to forked PRs!
- **Least Privilege Credentials**: Scope Google Play Service Accounts to upload/release tracks only; scope App Store Connect API keys to `App Manager` / `Developer` rather than full `Admin`.
- **Release Traceability**: Archive signed binaries (`.aab`/`.ipa`), R8 `mapping.txt`, `.dSYM` bundles, and immutable Git tags for every shipped version.

---

## 6. Interview Questions & Self-Study Exercises
1. **Why do iOS CI builds frequently hang indefinitely during `codesign`?** *(Hint: The default macOS login keychain is locked and prompts a GUI dialog — solved via `setup_ci` creating a temporary unlocked keychain).*
2. **What happens in production if a release ships without uploading R8 `mapping.txt` or `.dSYM` files, and how do you make it impossible to forget?**
3. **Design a CI/CD pipeline for a 12-person mobile team (6 Android, 6 iOS)** targeting <10-minute PR feedback loops and safe, one-click weekly store releases.
