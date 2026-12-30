# OOP: bốn tính chất và cách dùng trong Swift

OOP (Object-Oriented Programming – lập trình hướng đối tượng) là cách tổ chức chương trình thông qua các đối tượng và hành vi của chúng. Bốn tính chất quan trọng thường được học là đóng gói, trừu tượng, kế thừa và đa hình. Thay vì chỉ ghi nhớ định nghĩa, chúng ta sẽ xem cách áp dụng từng tính chất khi thiết kế một chức năng.

## Bốn tính chất được áp dụng như thế nào?

**Encapsulation (đóng gói):** Object tự bảo vệ dữ liệu bên trong. Ví dụ thông tin tổng số lượt yêu thích không cho bên gọi sửa trực tiếp; bên gọi phải dùng add/remove để invariant (điều kiện phải luôn được bảo toàn) luôn đúng. Access control (kiểm soát phạm vi truy cập) chỉ là công cụ để đạt mục đích này.

**Abstraction (trừu tượng):** Caller chỉ cần biết quy ước của một hành vi, chẳng hạn load favorites, không nhất thiết biết dữ liệu nằm trong Realm (cơ sở dữ liệu đối tượng) hay Core Data (framework quản lý object graph và persistence). Protocol là cách diễn đạt quy ước phổ biến trong Swift.

**Inheritance (kế thừa):** Một subclass có thể tái sử dụng hoặc mở rộng hành vi từ superclass khi đúng quan hệ is-a. Swift chỉ cho một superclass trực tiếp. Nếu mục đích chỉ là dùng chung hành vi, composition (ghép các thành phần để tạo hành vi) thường dễ thay đổi hơn.

**Polymorphism (đa hình):** Một lời gọi trên base type/protocol có thể thực thi phần triển khai khác nhau tùy kiểu cụ thể. Ví dụ cùng gọi resize nhưng thumbnail và ảnh gốc chọn thuật toán khác nhau.

## Cách nhìn khi thiết kế

Không cần biến mọi dữ liệu thành class. Struct vẫn có property, method và protocol conformance (sự tuân thủ giao thức). Nếu nghiệp vụ phụ thuộc reference identity (định danh để nhận biết cùng một thực thể) hoặc UIKit (framework giao diện truyền thống của iOS) lifecycle (vòng đời) thì class phù hợp; nếu cần snapshot độc lập, struct có thể tốt hơn.

[Đọc thêm: OOP với Swift – FxStudio](https://fxstudio.dev/lap-trinh-huong-doi-tuong-oop-voi-swift/)

## Ví dụ 4 tính chất OOP trong Swift

```swift
class PaymentMethod {
    private(set) var total = 0 // encapsulation
    func pay(amount: Int) {
        guard amount > 0 else { return }
        total += amount
    }
}
final class CardPayment: PaymentMethod {
    override func pay(amount: Int) {
        // Illustrative: real payment belongs to verified backend flow.
        super.pay(amount: amount)
    }
}
let method: PaymentMethod = CardPayment()
method.pay(amount: 100) // polymorphism
```

Abstraction: protocol PaymentService mô tả quy ước, bên gọi không biết phần triển khai. Inheritance chia sẻ behavior theo is-a; composition dùng has-a, linh hoạt hơn khi ghép services. Encapsulation bảo vệ invariant, không chỉ private mọi property. Swift class single inheritance, nhiều protocol conformances; struct/enum có thể conform protocol và value semantics.

## Thiết kế bằng hành vi và trách nhiệm

Bốn tính chất OOP không buộc toàn bộ hệ thống thành class hierarchy. Chẳng hạn một repository có thể encapsulate (đóng gói) việc gọi API và cache; protocol chỉ công bố getFavorites, không buộc UI biết URLSession. Polymorphism giúp fake repository và live repository cùng đáp ứng quy ước. Hãy dùng inheritance khi subtype thực sự là một loại của superclass và thay thế được; còn ghép behavior bằng composition thường dễ thay đổi và test hơn.

## Kiểm tra kiến thức

### 1. Encapsulation khác abstraction?

Encapsulation giới hạn truy cập state/implementation để bảo vệ invariant, ví dụ private token và hàm refresh() chịu trách nhiệm đổi token. Abstraction biểu diễn quy ước cần dùng mà bỏ chi tiết không liên quan, ví dụ SessionRepository protocol. Hai khái niệm phối hợp: ViewModel gọi quy ước đơn giản, phần triển khai bảo vệ state bên trong.

### 2. Overload vs override?

Overload là nhiều declaration cùng tên nhưng signature khác nhau, compiler chọn theo tham số và type context. Override là subclass thay phần triển khai của một method thừa kế theo quy ước; gọi qua superclass reference vẫn có thể chọn phần triển khai subclass. Dùng overload cho API tiện dụng; override khi thiết kế kế thừa có điểm tùy biến rõ.

### Câu hỏi ôn tập bổ sung

**OOP vs POP?**

OOP dùng object/inheritance/polymorphism; POP dùng protocol/composition/default phần triển khai, áp dụng cả value types. Có thể kết hợp.

**Composition vs inheritance?**

Composition ghép behavior, giảm coupling; inheritance khi is-a và substitutability đúng.

## Bài thực hành

Thiết kế FavoritesStore chỉ cho thêm/xóa qua method; tạo một protocol cho hai cách lưu dữ liệu và một bên gọi dùng chung.

**Bài trước:** [Copy-on-Write và tối ưu chi phí sao chép](copy-on-write.md)

**Bài tiếp theo:** [Protocol-Oriented Programming (POP)](pop.md)
