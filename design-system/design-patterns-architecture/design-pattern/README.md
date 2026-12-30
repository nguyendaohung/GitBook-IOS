# Design Pattern: phân loại và cách lựa chọn

Pattern đặt tên cho một giải pháp thiết kế lặp lại. Không học theo số lượng tên; hãy bắt đầu từ vấn đề tạo object, phối hợp cấu trúc hoặc thay đổi hành vi. Một app có thể dùng nhiều pattern cùng lúc.

Link tham khảo design pattern (mẫu giải quyết vấn đề thiết kế lặp lại): [https://www.kodeco.com/books/design-patterns-by-tutorials/v3.0](https://www.kodeco.com/books/design-patterns-by-tutorials/v3.0)

Có 3 nhóm Design Patterns chính:

1. Creational Pattern (nhóm khởi tạo): Singleton (mẫu quản lý một instance dùng chung), …. ⇒ Nhóm này sẽ giúp bạn trong việc khởi tạo đối tượng thông qua một số thủ thuật
   * [Singleton](singleton.md)
2. Structural Pattern (nhóm cấu trúc): Adapter (mẫu chuyển đổi giao diện tương thích), Facade (mẫu giao diện đơn giản cho hệ thống con), Decorator,… ⇒ Dùng để thiết lập, định nghĩa quan hệ giữa các đối tượng
3. Behavioral Pattern (nhóm hành vi): Observer (bên nhận sự kiện) … ⇒ Dùng trong thực hiện các hành vi của đối tượng
   * [Strategy](strategy-pattern.md)
   * [Observer](observer-pattern.md)

## Nhận biết pattern qua câu hỏi thiết kế

Đừng bắt đầu bằng tên pattern. Nếu cần nhiều listener, nghĩ Observer; nếu cần thay thuật toán mà bên gọi giữ quy ước, nghĩ Strategy (mẫu thay đổi thuật toán qua contract); nếu cần kiểm soát instance dùng chung, nghĩ ownership (quyền sở hữu và quản lý vòng đời) và dependency trước Singleton. Pattern là vocabulary để trao đổi thiết kế, không phải checklist bắt buộc trong CV.

## Kiểm tra kiến thức

### 1. Khi nào không nên áp dụng Design Pattern dù biết pattern phù hợp?

Khi vấn đề quá đơn giản hoặc thay đổi hiếm khiến abstraction (trừu tượng hóa) tạo thêm indirection không cần. Ví dụ formatter chỉ có hai branch (nhánh tham chiếu tới lịch sử commit) cố định có thể dùng switch rõ ràng. Dùng pattern khi giảm coupling, tăng khả năng kiểm thử hoặc làm biến động thực tế dễ quản lý; xem chi phí bảo trì.

### 2. Một feature có thể dùng nhiều pattern không?

Có. MVVM Gallery có thể dùng Observer cho state, Strategy cho image processing, DI cấp repository. Mỗi pattern giải quyết vấn đề riêng; không dùng một pattern để thay toàn bộ architecture. Tập trung dependency và quy ước rõ.

### Câu hỏi ôn tập bổ sung

**Ba nhóm GoF patterns?**

Creational (Factory/Singleton), Structural (Adapter/Facade/Decorator), Behavioral (Observer/Strategy/State); phân loại theo vấn đề giải quyết.

**Adapter vs Facade?**

Adapter đổi interface để tương thích; Facade đơn giản hóa một subsystem; có thể dùng để che SDK bên thứ ba.

**Singleton vs Dependency Injection?**

Singleton quản lý một instance/global access; DI cung cấp dependency explicit, có thể inject shared instance mà không global accessor.

**Observer vs Strategy?**

Observer phân phối event, Strategy chọn algorithm; khác use case, có thể cùng tồn tại.

## Bài thực hành

Chỉ ra một ví dụ tạo object, một ví dụ adapter SDK và một ví dụ event subscription.

**Bài trước:** [SOLID: năm nguyên tắc thiết kế](../solid.md)

**Bài tiếp theo:** [Singleton: một instance và vấn đề Global State](singleton.md)
