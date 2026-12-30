# Xcode: Target, Scheme, Configuration và Environment

Một app Watch Faces có main app, widget và có thể có Watch app. Mỗi sản phẩm build có target riêng, trong khi scheme điều phối Run/Test/Archive. Staging và Production là môi trường backend; không đồng nghĩa Debug và Release.

## Bốn khái niệm, bốn câu hỏi

| Khái niệm | Câu hỏi cần trả lời | Ví dụ |
| --- | --- | --- |
| Target | Build ra sản phẩm nào? | iOS App, Widget Extension, Watch App |
| Scheme | Action build/test/run/archive chạy target nào? | WatchFaces Staging |
| Configuration | Build settings nào được áp dụng? | Debug, Release, StagingDebug |
| Environment | App nói chuyện với backend nào? | Dev, Staging, Production |

Trong cùng project có thể có nhiều target sử dụng chung mã nguồn nhưng bundle ID, signing, entitlements khác nhau. Không nhất thiết tạo target mới cho từng environment: thường chỉ cần configuration và scheme thích hợp, trừ khi sản phẩm thực sự khác nhau.

Vào Xcode Project → Info → Configurations để xác định cấu hình; lưu setting dùng chung trong xcconfig. Tại Manage Schemes, đánh dấu shared nếu CI cần sử dụng. Chọn destination simulator/device riêng, không nhầm destination là environment.

## Build configuration

Target định nghĩa sản phẩm/sources/resources/signing. Scheme chọn Build/Run/Test/Profile/Analyze/Archive action, target và configuration. Destination chọn device/simulator. Development/Staging/Production thường map vào configurations + xcconfig; launch arguments/environment variables khi Run không phải secret store, không tự tồn tại trong App Store build.

```text
// Staging.xcconfig
PRODUCT_BUNDLE_IDENTIFIER = com.example.app.staging
API_HOST = staging.example.com
SWIFT_ACTIVE_COMPILATION_CONDITIONS = $(inherited) STAGING
```

Info.plist có thể expand build settings. Không nhúng API secret/token vào binary. Extension/watch target có bundle ID/entitlements/signing riêng; target membership đúng. Shared scheme để CI dùng, version Xcode pinned.

## Kiểm tra kiến thức

**Scheme vs target?**

Target sản phẩm cần build; scheme điều phối actions/target/configuration.

**Debug/Release vs staging/prod?**

Debug/Release là build configuration; staging/prod là environment nghiệp vụ, có thể tạo StagingDebug/StagingRelease hoặc xcconfig phù hợp.

**Tại sao CI không thấy scheme?**

Scheme chưa shared/commit hoặc sai workspace/project; kiểm tra xcodebuild -list.

**API key trong xcconfig có an toàn?**

Không nếu nhúng binary; secret backend/CI, client dùng public config và short-lived credential.

## Bài thực hành

Tạo Staging scheme dùng xcconfig và kiểm tra bundle ID/host khi build, không nhúng secret vào binary.

**Bài trước:** [Swift Code Style và tổ chức mã nguồn](style-convention.md)

**Phần tiếp theo:** [Phần 2. UIKit và SwiftUI](../ui-+-autolayout/README.md)
