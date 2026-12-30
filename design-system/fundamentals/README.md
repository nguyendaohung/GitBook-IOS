# Phần 1. Nền tảng Swift

Trước khi xây giao diện hoặc gọi API (giao diện giao tiếp giữa các thành phần/hệ thống), chúng ta cần hiểu Swift lưu trữ dữ liệu, giới hạn quyền truy cập và quản lý vòng đời đối tượng như thế nào. Những kiến thức này giúp bạn tự giải thích lỗi thay vì chỉ áp dụng một công thức như dùng struct hay thêm weak self.

**Mục tiêu:** Tự viết model, lựa chọn value/reference type (kiểu tham chiếu), dùng Optional (kiểu có thể chứa giá trị hoặc nil) và protocol đúng mục đích, xác định owner của một đối tượng.

## Lộ trình trong phần này

1. [Swift Standard Library, Foundation và UIKit](uikit-vs-foundation.md) — Khi tạo một project iOS, chúng ta thường thấy import UIKit (framework giao diện truyền thống của iOS) hoặc Foundation (framework cung cấp dịch vụ hệ thống cơ bản).
2. [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md) — Trước khi thiết kế model, chúng ta cần đọc được code Swift, hiểu vì sao compiler yêu cầu kiểu dữ liệu rõ ràng và cách điều khiển chương trình khi dữ liệu thiếu.
3. [Struct và Class: Value Type hay Reference Type?](struct-vs-class.md) — Giả sử màn hình Gallery giữ một mặt đồng hồ đang hiển thị, còn màn hình Edit tạo bản chỉnh sửa.
4. [Performance của Struct và Class](struct-performance.md) — Sau khi xác định đúng semantics, hãy đặt câu hỏi tiếp theo: khối lượng công việc đang tốn allocation (cấp phát bộ nhớ), ARC (cơ chế đếm tham chiếu tự động), copy hay cache (bộ nhớ đệm) miss?
5. [Copy-on-Write và tối ưu chi phí sao chép](copy-on-write.md) — Value semantics (ngữ nghĩa giá trị) không bắt buộc phải sao chép toàn bộ bộ nhớ mỗi lần gán.
6. [OOP: bốn tính chất và cách dùng trong Swift](oop.md) — Trong ứng dụng, một model vừa cần bảo vệ dữ liệu vừa phải cho các module khác sử dụng hành vi hợp lệ.
7. [Protocol-Oriented Programming (POP)](pop.md) — Khi mọi model đều kế thừa cùng base class, một loại mới có thể bị buộc triển khai hành vi mà nó không có.
8. [Access Control: phạm vi truy cập và bảo vệ invariant](access-levels.md) — Khi tách app thành framework hoặc Swift Package, cần quyết định API nào là public, chi tiết nào chỉ được phép thay đổi bên trong.
9. [Type Method: class func và static func](class-func-va-static-func-swift.md) — Có những hành vi thuộc về kiểu, chẳng hạn mô tả tên formatter, chứ không thuộc riêng một instance.
10. [Any, AnyObject, any Protocol và some Protocol](any-object.md) — Ta thường gặp Any khi đọc JSON hoặc AnyObject khi khai báo delegate.
11. [Generics, Optional và Codable](generics-codable.md) — API catalog trả nhiều dạng danh sách với envelope chung, nhưng mỗi phần tử có kiểu khác nhau và một số trường có thể vắng mặt.
12. [Closure: capture, escaping và non-escaping](clousure-escaping-va-non-escaping.md) — Khi truyền hàm vào API, điều quan trọng không chỉ là cú pháp mà là thời điểm closure được thực thi và object nào được giữ sống.
13. [ARC, Memory Leak và Retain Cycle](memory-leaks.md) — Khi pop màn hình Detail, kỳ vọng controller và model không còn cần thiết được giải phóng.
14. [Property Wrapper và cách quản lý thuộc tính](property-wrapper.md) — Nhiều field có quy tắc giống nhau: giới hạn volume hoặc chuẩn hóa tên hiển thị.
15. [Swift Code Style và tổ chức mã nguồn](style-convention.md) — Code dễ đọc giúp đồng đội tìm đúng trách nhiệm, nhất là khi một controller có lifecycle, action và nhiều protocol.
16. [Xcode: Target, Scheme, Configuration và Environment](scheme-target-enviroment.md) — Một app Watch Faces có main app, widget và có thể có Watch app.

## Thực hành cuối phần

Làm model Face và FavoritesStore nhỏ, chỉ dùng Swift/Foundation. Test copy value, Optional thiếu trường, protocol fake và deinit. Hãy hiểu các từ khóa trước khi dùng UI framework.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
