# Bài 11: Hướng Dẫn Thực Chiến Build App & CI/CD Deployment (Android & iOS)

## Mục tiêu bài học
- Thiết lập chuẩn **môi trường build (dev / staging / prod)** và quản lý cấu hình an toàn cho cả Android và iOS.
- Làm chủ **Code Signing trên CI/CD** (Keystore, Play App Signing, Fastlane Match, App Store Connect API Key `.p8`) — phần dễ gây lỗi nhất của Mobile DevOps.
- Thiết kế trọn bộ **Pipeline CI/CD từ PR -> QA/Beta -> Production Store** kèm cấu hình mẫu **GitHub Actions + Fastlane**.
- Nắm kỹ thuật tối ưu tốc độ, chi phí runner và bảo mật quy trình phát hành ở quy mô Senior / Platform Engineer.

---

## 1. Quản Lý Môi Trường & Cấu Hình Build (Environments & Variants)

Một ứng dụng production cần cài đặt song song được nhiều môi trường (`Dev`, `Staging`, `Prod`) trên cùng một thiết bị mà không ghi đè nhau, đồng thời **tuyệt đối không để lộ cấu hình Production hoặc Secret vào Git**.

### 1.1 Android: `buildTypes` + `productFlavors`
- **`buildTypes`**: Kiểm soát *cách đóng gói* (`debug`: bật debuggable, tắt R8 để build nhanh; `release`: bật R8/minify, shrinkResources, ký release key).
- **`productFlavors`**: Kiểm soát *môi trường/biến thể* (`dev`, `staging`, `prod`).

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
> **Lưu ý bảo mật**: `buildConfigField` chỉ dùng cho cấu hình công khai (Base URL, feature endpoint). **Không bao giờ** đặt Private API Secret ở đây vì có thể decompile dễ dàng.

### 1.2 iOS: `Schemes`, `Build Configurations` & `.xcconfig`
Thay vì chỉnh tay hàng chục dòng trong Xcode Build Settings (rất dễ conflict file `.pbxproj`), hãy tách ra các file **`.xcconfig`**:
```text
Config/
├── Base.xcconfig          # Cấu hình dùng chung
├── Dev.xcconfig           # PRODUCT_BUNDLE_IDENTIFIER = com.app.example.dev, API_BASE_URL = ...
├── Staging.xcconfig       # PRODUCT_BUNDLE_IDENTIFIER = com.app.example.staging
└── Prod.xcconfig          # PRODUCT_BUNDLE_IDENTIFIER = com.app.example
```
- Map từng cặp Configuration (`Debug-Dev`, `Release-Dev`, `Release-Staging`, `Release-Prod`) với Scheme tương ứng và tham chiếu biến từ `Info.plist` qua `$(API_BASE_URL)`.
- Với dấu `//` trong URL ở `.xcconfig`, viết `https:/$()/api.example.com` để Xcode không hiểu nhầm là comment!

---

## 2. Code Signing Trên CI/CD (Phần "Đau Đầu" Nhất Của Mobile)

### 2.1 Android Signing
- **Upload Key vs Play App Signing**:
  - Bắt buộc bật **Play App Signing** trên Google Play Console: Google giữ *App Signing Key* gốc an toàn trên hạ tầng của họ; bạn chỉ ký file `.aab` bằng **Upload Key** (`.jks` / `.keystore`). Nếu Upload Key bị lộ hoặc mất, bạn có thể yêu cầu Google reset mà không mất app!
- **Đưa Keystore lên CI an toàn**:
  1. Không bao giờ commit file `.jks` vào repo.
  2. Mã hóa file keystore sang chuỗi Base64: `base64 -i release-upload.jks | pbcopy`.
  3. Lưu vào CI Secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`.
  4. Trong bước CI build: giải mã tạm ra `/tmp/upload.jks`, truyền thông số qua biến môi trường cho Gradle, và tự động xóa khi job kết thúc.

### 2.2 iOS Signing (Chuẩn Thực Chiến: Fastlane Match + App Store Connect API Key)
- **Tránh dùng tài khoản Apple ID cá nhân + 2FA trên CI** (session hết hạn liên tục). Hãy tạo **App Store Connect API Key** (`.p8`, kèm `Key ID` và `Issuer ID`) để xác thực hoàn toàn tự động không cần 2FA.
- **Quản lý Certificate & Provisioning Profile bằng `fastlane match`**:
  - Lưu tất cả certificates & profiles **đã mã hóa AES** trong một private Git repo riêng (hoặc S3/GCS bucket).
  - Mọi thành viên trong team và CI runner đều dùng chung đúng 1 bộ Distribution Certificate & Profile -> chấm dứt cảnh *"mỗi dev tự bấm Automatically manage signing rồi làm revoke cert của người khác"*.
  - Trên CI luôn chạy ở chế độ **`readonly: true`** (`match(type: "appstore", readonly: true)`) và dùng `setup_ci` (Fastlane tự tạo một **temporary keychain** trên macOS runner để tránh lỗi treo UI popup hỏi mật khẩu Keychain!).

---

## 3. Chiến Lược Versioning & Branching Cho Release

### 3.1 Semantic Versioning & Build Number
- **Version Name (`1.14.2`)**: Theo chuẩn `MAJOR.MINOR.PATCH` dành cho người dùng.
- **Build Number (`versionCode` trên Android / `CFBundleVersion` trên iOS)**: Phải là số nguyên **tăng dần nghiêm ngặt (strictly monotonic)** cho mỗi lần upload lên Play Console / TestFlight.
  - *Best Practice*: Không sửa tay build number trong từng PR (gây merge conflict). Hãy sinh tự động trên CI từ `GITHUB_RUN_NUMBER` (cộng thêm một offset nếu dự án đã có lịch sử cũ) hoặc lấy `latest_testflight_build_number + 1`.

### 3.2 Mô Hình Branching Phổ Biến Cho Mobile
- **Trunk-Based Development + Release Train** (được đa số công ty sản phẩm lớn dùng):
  - Mọi PR merge vào `main` kèm **Feature Flags** cho tính năng chưa xong.
  - Theo lịch cố định (ví dụ thứ 2 hàng tuần hoặc 2 tuần/lần), cắt nhánh `release/v1.14.0` -> chạy regression QA -> chỉ cherry-pick bugfix vào nhánh release -> phát hành Store -> merge ngược bugfix về `main` và gắn tag `v1.14.0`.

---

## 4. Thiết Kế Trọn Bộ Pipeline CI/CD

```text
[Pull Request] ──> Lint / Static Analysis ──> Compile ──> Unit & Snapshot Tests ──> Báo cáo lên PR
                                                                                       │
[Merge main / dev] ──> Build Staging (APK/IPA) ──> Firebase App Distribution / TestFlight (QA)
                                                                                       │
[Tag v*.*.* / Manual Dispatch + Approval Gate]
   ├── Android (Linux Runner): Build Signed AAB ──> Upload mapping.txt ──> Play Store (Internal/Staged Rollout)
   └── iOS (macOS Runner):     match + Build IPA ──> Upload .dSYM      ──> TestFlight / App Store Connect
```

### 4.1 Cấu Trúc `Fastfile` Mẫu (Fastlane)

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
      rollout: "0.05", # Mở trước 5% người dùng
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
    setup_ci # Tạo temporary keychain trên CI runner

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

    # Upload dSYM lên Crashlytics / Sentry để giải mã stack trace
    upload_symbols_to_crashlytics(dsym_path: "./build/MyApp.app.dSYM.zip")
  end
end
```

### 4.2 GitHub Actions Workflow Mẫu (`.github/workflows/release.yml`)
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
    runs-on: ubuntu-latest # Chạy Android trên Linux để tiết kiệm chi phí gấp ~10 lần macOS!
    environment: production # Bật Required Reviewers (Approval Gate) trên GitHub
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
    runs-on: macos-15 # Chỉ dùng macOS runner cho iOS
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

## 5. Tối Ưu Tốc Độ, Chi Phí & Bảo Mật CI/CD

### 5.1 Tối ưu thời gian build & chi phí Runner
- **Tách Runner theo OS**: GitHub Actions tính phút chạy **macOS đắt gấp ~10 lần Linux**. Luôn chạy Android build, lint, unit test và các script chung trên `ubuntu-latest`.
- **Pin chính xác version toolchain**: Cố định version JDK, Gradle Wrapper, Xcode, Ruby (`Gemfile.lock`), CocoaPods/SPM (`Package.resolved`) để đảm bảo **Reproducible Builds** ("build được hôm nay thì 6 tháng sau checkout lại vẫn build được").
- **Caching thông minh**:
  - Android: `gradle/actions/setup-gradle` (tự cache `~/.gradle/caches`, Gradle build cache và configuration cache).
  - iOS: Cache `Pods/`, SPM `SourcePackages`, và dùng Remote Build Cache (Tuist / Bazel) cho dự án lớn.
- **Fail Fast & Cancel In-Progress**: Dùng `concurrency: { group: ..., cancel-in-progress: true }` cho PR workflow để khi dev push commit mới, job cũ của cùng PR tự hủy ngay lập tức; chạy Lint & Unit Test trước rồi mới build release nặng.

### 5.2 Bảo mật Pipeline CI/CD
- **Environment Protection Rules**: Bắt buộc có bước **Manual Approval** từ Tech Lead / Release Manager và chỉ cho phép deploy Production từ nhánh `main` hoặc `release/*` (không bao giờ cho PR từ fork đọc được Production Secrets!).
- **Least Privilege cho Service Account**: Google Play Service Account chỉ cấp quyền upload vào track cần thiết; App Store Connect API Key chỉ cấp quyền `App Manager` / `Developer` thay vì `Admin`.
- **Audit & Artifact Retention**: Lưu trữ bản build (`.aab`/`.ipa`), `mapping.txt`, `.dSYM` và git tag gắn liền với mỗi bản phát hành để dễ dàng truy vết sự cố sau này.

---

## 6. Câu Hỏi Phỏng Vấn & Bài Tập Tự Luyện
1. **Tại sao trên CI iOS lại hay bị treo ở bước `codesign`?** *(Gợi ý: Keychain mặc định bị lock và macOS cố bật hộp thoại hỏi quyền truy cập — giải quyết bằng `setup_ci` tạo temporary keychain không cần tương tác UI).*
2. **Nếu upload bản release lên Google Play nhưng quên bật/upload file `mapping.txt` (hoặc `.dSYM` trên iOS) thì hậu quả gì xảy ra, và bạn đảm bảo không bao giờ quên bằng cách nào?**
3. **Thiết kế pipeline CI/CD cho một team 12 Mobile Engineer (6 Android, 6 iOS)** để thời gian feedback của PR dưới 10 phút và việc release hàng tuần diễn ra chỉ với 1 nút bấm an toàn.
