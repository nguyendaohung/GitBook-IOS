# Phần 6. Thiết kế phần mềm và Architecture

Một màn hình chạy được chưa chắc đã dễ bảo trì. Khi có nhiều màn hình, nguồn dữ liệu và SDK, ta cần phân chia trách nhiệm, kiểm soát dependency và giữ business rule độc lập với UI. Các pattern chỉ là công cụ, không phải mục tiêu.

**Mục tiêu:** Thiết kế module có ranh giới rõ, chọn pattern phù hợp, inject dependency và kiểm thử từng lớp.

## Lộ trình trong phần này

1. [Architecture, Design Pattern và Programming Paradigm](architecture-vs-design-pattern.md) — Khi thiết kế Gallery, ta phải trả lời hai câu hỏi: các module phụ thuộc nhau thế nào và giải quyết từng vấn đề lặp lại bằng kỹ thuật nào.
2. [SOLID: năm nguyên tắc thiết kế](solid.md) — Giả sử một ViewController vừa tải danh sách, parse JSON, cache ảnh, xử lý quảng cáo và render UI.
3. [Design Pattern: phân loại và cách lựa chọn](design-pattern/README.md) — Pattern đặt tên cho một giải pháp thiết kế lặp lại.
4. [Singleton: một instance và vấn đề Global State](design-pattern/singleton.md) — Một cache có thể được chia sẻ toàn app; nhưng việc mọi màn hình lấy global object khiến dependency ẩn và khó reset giữa test.
5. [Observer Pattern: đăng ký và nhận sự kiện](design-pattern/observer-pattern.md) — Khi session thay đổi, nhiều màn hình cần cập nhật mà service session không nên biết từng controller.
6. [Strategy Pattern: thay đổi thuật toán qua contract](design-pattern/strategy-pattern.md) — Gallery có cách resize thumbnail cho list, detail hay watch.
7. [Architecture cho màn hình: MVC, MVP, MVVM, VIP và VIPER](architectures/README.md) — Các architecture khác nhau chủ yếu ở việc ai nhận input, xử lý logic, giữ state và cập nhật view.
8. [MVC: Model, View và Controller](architectures/mvc.md) — Với UIKit, controller là đầu mối nối model với view và nhận event.
9. [MVP: Model, View và Presenter](architectures/mvp.md) — Nếu muốn kiểm thử logic hiển thị không cần UIViewController, Presenter có thể nhận event và gọi một View protocol.
10. [MVVM: Model, View và ViewModel](architectures/mvvm.md) — Thay vì ViewModel điều khiển từng UILabel, ta để nó cung cấp state cho View.
11. [VIP (Clean Swift): ViewController, Interactor và Presenter](architectures/vip.md) — Một screen có thể gửi Request vào Interactor, nhận Response qua Presenter rồi render ViewModel.
12. [VIPER: View, Interactor, Presenter, Entity và Router](architectures/viper.md) — Với module nhiều nghiệp vụ, VIPER tách presentation, business và routing thành các vai trò rõ ràng.
13. [Dependency Injection và Clean Architecture](dependency-injection.md) — Khi ViewModel tự khởi tạo URLSession client, unit test bị gắn với mạng thật.

## Thực hành cuối phần

Tách Gallery thành View, ViewModel, UseCase và Repository; dùng fake repository test state. So sánh với MVC/MVP và chọn cách ít phức tạp nhất đáp ứng yêu cầu.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
