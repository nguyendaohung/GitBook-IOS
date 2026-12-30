# Phần 5. Persistence và quản lý dữ liệu

Không phải dữ liệu nào cũng lưu cùng nơi. Ví dụ trạng thái onboarding, ảnh mặt đồng hồ, danh sách yêu thích và refresh token có yêu cầu rất khác nhau. Chúng ta chọn công cụ theo mục đích, độ nhạy cảm, khả năng query và lifetime, sau đó học migration và concurrency.

**Mục tiêu:** Chọn UserDefaults, FileManager, Keychain hoặc database; tạo nguồn dữ liệu local có thể kiểm thử và nâng cấp.

## Lộ trình trong phần này

1. [UserDefaults, FileManager, Cache và App Groups](file-cache.md) — Ví dụ ảnh preview có thể tái tải nên phù hợp cache; lựa chọn theme có thể lưu UserDefaults; dữ liệu extension cần chia sẻ qua App Groups.
2. [Keychain, LocalAuthentication và vòng đời credential](keychain-access.md) — Sau khi đăng nhập, app cần duy trì session mà không lưu password trong UserDefaults.
3. [Core Data: Object Graph, Context và Persistence](core-data.md) — Core Data không chỉ là cách gọi SQLite.
4. [SwiftData: Model, Container và Context](swift-data.md) — Nếu deployment target hỗ trợ iOS 17+, SwiftData mô tả model bằng Swift macro và quản lý persistence qua container/context.
5. [SwiftData: CRUD, SwiftUI, UIKit và Relationships](swift-data-crud.md) — Một danh sách yêu thích cần thêm, sửa, xóa, tìm kiếm và quan hệ với category.
6. [SwiftData nâng cao: Concurrency, Migration, CloudKit và Testing](swift-data-production.md) — App đã release phải giữ dữ liệu khi schema đổi, import lớn không làm lag UI và xử lý sync/offline.
7. [Realm: Object Database, Query và Migration](realm.md) — Realm là object database bên thứ ba, cung cấp live query và write transaction.

## Thực hành cuối phần

Lưu setting, cache preview và favorite model; dùng Keychain cho credential. Restart app và kiểm tra migration, App Group/extension isolation.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
