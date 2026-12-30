# Design Pattern

Link tham khảo design pattern: [https://www.kodeco.com/books/design-patterns-by-tutorials/v3.0](https://www.kodeco.com/books/design-patterns-by-tutorials/v3.0)

Có 3 nhóm Design Patterns chính:

1. Creational Pattern (nhóm khởi tạo): Singleton, …. ⇒ Nhóm này sẽ giúp bạn trong việc khởi tạo đối tượng thông qua một số thủ thuật
   * [Singleton](singleton.md)
2. Structural Pattern (nhóm cấu trúc): Adapter, Facade, Decorator,… ⇒ Dùng để thiết lập, định nghĩa quan hệ giữa các đối tượng
3. Behavioral Pattern (nhóm hành vi): Observer … ⇒ Dùng trong thực hiện các hành vi của đối tượng
   * [Strategy](strategy-pattern.md)
   * [Observer](observer-pattern.md)

## Kiểm tra kiến thức

**Câu 1: Khi nào không nên áp dụng Design Pattern dù biết pattern phù hợp?**

Khi vấn đề quá đơn giản hoặc thay đổi hiếm khiến abstraction tạo thêm indirection không cần. Ví dụ formatter chỉ có hai branch cố định có thể dùng switch rõ ràng. Dùng pattern khi giảm coupling, tăng testability hoặc làm biến động thực tế dễ quản lý; xem chi phí bảo trì.

**Câu 2: Một feature có thể dùng nhiều pattern không?**

Có. MVVM Gallery có thể dùng Observer cho state, Strategy cho image processing, DI cấp repository. Mỗi pattern giải quyết vấn đề riêng; không dùng một pattern để thay toàn bộ architecture. Tập trung dependency và contract rõ.
