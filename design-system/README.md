# Giáo trình lập trình iOS với Swift

Cuốn sách được tổ chức để học và ôn tập iOS theo một lộ trình có thứ tự: từ cách Swift biểu diễn dữ liệu đến việc xây dựng, quản lý, kiểm thử và phát hành ứng dụng. Mỗi chủ đề trả lời một vấn đề thực tế, giải thích cơ chế, minh họa bằng ví dụ rồi đặt câu hỏi kiểm tra hiểu biết.

## Cách học hiệu quả

Nếu đã từng làm app iOS, bạn có thể đi thẳng đến phần đang thiếu, nhưng hãy ôn lại kiến thức tiên quyết ở bài trước. Với người mới, học theo thứ tự trong mục lục.

1. Hiểu tình huống và dự đoán kết quả trước khi đọc code.
2. Đọc cơ chế hoạt động, xác định thành phần sở hữu và vòng đời và đầu vào và đầu ra.
3. Chạy ví dụ nhỏ bằng Playground hoặc target (đơn vị sản phẩm build) phù hợp. Mỗi đoạn code tập trung vào một cơ chế; không ghép tất cả các đoạn vào cùng file. Các đoạn có model/dependency ở bài trước cần khai báo tương ứng, ví dụ có @main cần target riêng. Mặc định đọc ví dụ theo Swift 5.9+ (Swift 5 language mode), đối chiếu availability từng API (giao diện giao tiếp giữa các thành phần/hệ thống); nếu bật Swift 6 strict concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian), kiểm tra actor isolation (cô lập truy cập state theo actor), Sendable (contract kiểu dữ liệu truyền an toàn qua miền concurrency) và SDK (bộ công cụ và thư viện phát triển) annotations. Những bài về extension, StoreKit (framework cung cấp giao dịch In-App Purchase), networking cần capability, backend/fixture và thiết bị phù hợp. Ví dụ dùng địa chỉ/product ID/App Group mẫu, không phải thông tin production.
4. Thử thay đổi điều kiện (lỗi mạng, nil, permission denied, cancellation, app background) và tự giải thích.
5. Làm bài tập và trả lời câu hỏi ôn tập sau từng chủ đề, chỉ học thuộc định nghĩa là chưa đủ.

Cách trình bày của cuốn sách đi từ khái niệm đến ví dụ, rồi giải thích kết quả và tình huống thực tế. Các từ chuyên ngành giữ tiếng Anh và được chú thích tiếng Việt khi cần; không dịch riêng từng chữ của tên API. Khi gặp từ khó, xem [Tra cứu thuật ngữ iOS và Swift](glossary.md). Phần kiểm tra kiến thức có câu hỏi phân tích và câu hỏi củng cố để tự luyện giải thích bằng lời của mình.

## Dự án xuyên suốt để áp dụng

Dùng **Watch Faces Gallery** làm ví dụ minh họa: hiển thị danh sách mặt đồng hồ, ảnh preview, favorites, detail/edit, tìm kiếm, dữ liệu local, WatchConnectivity (framework trao đổi dữ liệu iPhone và Watch) và premium subscription. Các ví dụ Call Directory, VPN (mạng riêng ảo), Map và QR được giữ để giải thích framework đặc thù. Đây là các minh họa học tập; không phải khẳng định source code của dự án thực tế.

```text
               User
                 ↓
      UIKit hoặc SwiftUI View
                 ↓
         ViewModel / Controller
                 ↓
        UseCase (khi cần)
                 ↓
       Repository / Service
            ↙         ↘
  Local storage       Backend/API
                 ↓
      State cập nhật lại UI
```

Sơ đồ là một phương án tổ chức khi feature cần các ranh giới này, không phải kiến trúc bắt buộc cho mọi ứng dụng.

## Lộ trình học 12 phần

- [Phần 1. Nền tảng Swift](fundamentals/README.md) — Tự viết model, lựa chọn value/reference type (kiểu tham chiếu), dùng Optional (kiểu có thể chứa giá trị hoặc nil) và protocol đúng mục đích, xác định owner của một đối tượng.
- [Phần 2. UIKit và SwiftUI](ui-+-autolayout/README.md) — Xây màn hình danh sách và chi tiết, quản lý layout và lifecycle (vòng đời), biết chọn UIKit, SwiftUI hoặc kết hợp.
- [Phần 3. Concurrency và quản lý tác vụ](multi-thread/README.md) — Mô tả được bên gọi có chờ hay không, task chạy chồng nhau ra sao, giới hạn concurrency, hủy task và tránh data race/deadlock.
- [Phần 4. Networking và giao tiếp backend](networking/README.md) — Thiết kế request/response, xử lý error, cancellation, retry và pagination; phân biệt HTTP, tầng kết nối và VPN.
- [Phần 5. Persistence và quản lý dữ liệu](data-stroage/README.md) — Chọn UserDefaults, FileManager, Keychain hoặc database; tạo nguồn dữ liệu local có thể kiểm thử và nâng cấp.
- [Phần 6. Thiết kế phần mềm và Architecture](design-patterns-architecture/README.md) — Thiết kế module có ranh giới rõ, chọn pattern phù hợp, inject dependency và kiểm thử từng lớp.
- [Phần 7. Reactive Programming với RxSwift và Combine](rxswift-+-mvvm-+-clean-architure/README.md) — Tạo pipeline có ownership, phân biệt cold/hot, state/event, scheduler, operator và tự kiểm tra timeline.
- [Phần 8. Tính năng hệ thống iOS](ios-system-frameworks/README.md) — Lập flow thực tế cho notification, deep link, location, lọc cuộc gọi/SMS, Authentication, thanh toán và WidgetKit; xử lý quyền và trạng thái lỗi.
- [Phần 9. Apple Watch và CarPlay](apple-watch/README.md) — Chọn cơ chế đồng bộ theo vòng đời, tách watch face khỏi complication và hiểu giới hạn entitlement CarPlay.
- [Phần 10. Monetization, In-App Purchase và Analytics](monetization/README.md) — Thiết kế subscription flow, entitlement, ads và event tracking có khả năng đối soát, kiểm thử.
- [Phần 11. Testing, Performance và Release](production/README.md) — Tạo test đúng phạm vi, profile lỗi, quản lý Git/CI, signing và checklist phát hành bảo mật.
- [Phần 12. Mở rộng: Cross-platform](cross-platform/README.md) — Hiểu component, runtime, data source, giới hạn native integration và cách chọn công nghệ theo dự án.

## Ôn tập và phỏng vấn

- [Câu hỏi kỹ thuật và bài tập vận dụng](question-interview.md)
- [Luyện trả lời phỏng vấn bằng tiếng Anh](english-interview.md)

Khi ôn cho vị trí Middle/Senior, hãy tập trung vòng đời và ownership, UI state, concurrency, quy ước API, architecture, security, performance và khả năng test. Framework và SDK thay đổi theo phiên bản; kiểm tra tài liệu Apple và deployment target trước khi triển khai production.

## Tài liệu nền tảng

- [The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)
- [Apple Developer Documentation](https://developer.apple.com/documentation/)
- [FxStudio — SwiftUI](https://fxstudio.dev/category/code/swiftui/)

Bản biên tập tổ chức lại mục lục và lộ trình; các đường dẫn trang cũ được giữ hoặc dẫn sang bài tương ứng để tránh mất liên kết.
