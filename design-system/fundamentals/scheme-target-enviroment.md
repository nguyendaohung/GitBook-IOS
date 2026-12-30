# Xcode: Target, Scheme, Configuration và Environment

Trong Xcode, Target (đơn vị sản phẩm build), Scheme (cấu hình hành động build/run/test của Xcode) và Build Configuration (tập tham số cấu hình) là ba khái niệm thường gặp khi tạo bản build. Ví dụ, ứng dụng Watch Faces có thể có một Target chính, một Target Widget và một Target kiểm thử. Chúng ta cần biết mỗi thành phần quyết định điều gì trước khi thiết lập staging, production hoặc CI/CD (tích hợp và chuyển giao/phát hành tự động).

## Bốn khái niệm, bốn câu hỏi

| Khái niệm | Câu hỏi cần trả lời | Ví dụ |
| --- | --- | --- |
| Target | Build ra sản phẩm nào? | iOS App, Widget Extension, Watch App |
| Scheme | Action build/test/run/archive chạy target nào? | WatchFaces Staging |
| Configuration | Build settings nào được áp dụng? | Debug, Release, StagingDebug |
| Environment | App nói chuyện với backend nào? | Dev, Staging, Production |

Trong cùng project có thể có nhiều target sử dụng chung mã nguồn nhưng bundle ID (định danh app/target), signing (ký mã hoặc dữ liệu), entitlements khác nhau. Không nhất thiết tạo target mới cho từng environment: thường chỉ cần configuration và scheme thích hợp, trừ khi sản phẩm thực sự khác nhau.

Vào Xcode Project → Info → Configurations để xác định cấu hình; lưu setting dùng chung trong xcconfig. Tại Manage Schemes, đánh dấu shared nếu CI cần sử dụng. Chọn destination simulator/device riêng, không nhầm destination là environment.

## Build configuration

Target định nghĩa sản phẩm/sources/resources/signing. Scheme chọn Build/Run/Test/Profile/Analyze/Archive (gói build phục vụ phân phối) action, target và configuration. Destination chọn device/simulator. Development/Staging/Production thường map vào configurations + xcconfig; launch arguments/environment variables khi Run không phải secret store, không tự tồn tại trong App Store build.

```text
// Staging.xcconfig
PRODUCT_BUNDLE_IDENTIFIER = com.example.app.staging
API_HOST = staging.example.com
SWIFT_ACTIVE_COMPILATION_CONDITIONS = $(inherited) STAGING
```

Info.plist có thể expand build settings. Không nhúng API (giao diện giao tiếp giữa các thành phần/hệ thống) secret/token vào binary. Extension/watch target có bundle ID/entitlements/signing riêng; target membership đúng. Shared scheme để CI dùng, version Xcode pinned.

## Theo dõi một bản build từ source tới môi trường

Target định nghĩa sản phẩm được build (app, widget, test); scheme định nghĩa hành động build/run/test/archive và các target liên quan; configuration là tập build settings. Staging và production là môi trường dịch vụ, có thể ánh xạ qua configurations và xcconfig. Ví dụ widget phải cùng App Group phù hợp app target của môi trường tương ứng, nếu không extension không đọc được data.

## Kiểm tra kiến thức

### 1. Scheme vs target?

Target là đơn vị build có source membership, bundle ID, settings và capabilities. Scheme chọn target nào tham gia Build, Run, Test hoặc Archive cùng configuration tương ứng. Một scheme có thể build main app và widget/test; thay scheme không tạo thêm app binary nếu vẫn cùng target và config.

### 2. API key trong xcconfig có an toàn?

xcconfig tốt để tách configuration và tránh ghi cố định trực tiếp. Nhưng giá trị được đưa vào app bundle hoặc Info.plist có thể bị đọc sau khi build; không phải nơi giữ secret lâu dài. Secret ký request hoặc private key nên nằm trên backend/CI secret store, client dùng credential (thông tin chứng thực) phát hành phù hợp.

### Câu hỏi ôn tập bổ sung

**Debug/Release vs staging/prod?**

Debug/Release là build configuration; staging/prod là environment nghiệp vụ, có thể tạo StagingDebug/StagingRelease hoặc xcconfig phù hợp.

**Tại sao CI không thấy scheme?**

Scheme chưa shared/commit hoặc sai workspace/project; kiểm tra xcodebuild -list.

## Bài thực hành

Tạo Staging scheme dùng xcconfig và kiểm tra bundle ID/host khi build, không nhúng secret vào binary.

**Bài trước:** [Swift Code Style và tổ chức mã nguồn](style-convention.md)

**Phần tiếp theo:** [Phần 2. UIKit và SwiftUI](../ui-+-autolayout/README.md)
