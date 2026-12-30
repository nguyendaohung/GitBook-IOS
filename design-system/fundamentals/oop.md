# OOP: bốn tính chất và cách dùng trong Swift

Trong ứng dụng, một model vừa cần bảo vệ dữ liệu vừa phải cho các module khác sử dụng hành vi hợp lệ. OOP cung cấp abstraction, encapsulation, inheritance và polymorphism để diễn đạt những quan hệ đó. Hãy học chúng qua một đối tượng có invariant, thay vì chỉ nhớ bốn định nghĩa.

## Bốn tính chất được áp dụng như thế nào?

**Encapsulation (đóng gói):** Object tự bảo vệ dữ liệu bên trong. Ví dụ thông tin tổng số lượt yêu thích không cho caller sửa trực tiếp; caller phải dùng add/remove để invariant luôn đúng. Access control chỉ là công cụ để đạt mục đích này.

**Abstraction (trừu tượng):** Caller chỉ cần biết contract của một hành vi, chẳng hạn load favorites, không nhất thiết biết dữ liệu nằm trong Realm hay Core Data. Protocol là cách diễn đạt contract phổ biến trong Swift.

**Inheritance (kế thừa):** Một subclass có thể tái sử dụng hoặc mở rộng hành vi từ superclass khi đúng quan hệ is-a. Swift chỉ cho một superclass trực tiếp. Nếu mục đích chỉ là dùng chung hành vi, composition thường dễ thay đổi hơn.

**Polymorphism (đa hình):** Một lời gọi trên base type/protocol có thể thực thi implementation khác nhau tùy concrete type. Ví dụ cùng gọi resize nhưng thumbnail và ảnh gốc chọn thuật toán khác nhau.

## Cách nhìn khi thiết kế

Không cần biến mọi dữ liệu thành class. Struct vẫn có property, method và protocol conformance. Nếu nghiệp vụ phụ thuộc reference identity hoặc UIKit lifecycle thì class phù hợp; nếu cần snapshot độc lập, struct có thể tốt hơn.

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

Abstraction: protocol PaymentService mô tả contract, caller không biết implementation. Inheritance chia sẻ behavior theo is-a; composition dùng has-a, linh hoạt hơn khi ghép services. Encapsulation bảo vệ invariant, không chỉ private mọi property. Swift class single inheritance, nhiều protocol conformances; struct/enum có thể conform protocol và value semantics.

## Kiểm tra kiến thức

**OOP vs POP?**

OOP dùng object/inheritance/polymorphism; POP dùng protocol/composition/default implementation, áp dụng cả value types. Có thể kết hợp.

**Overload vs override?**

Overload nhiều signature cùng tên; override thay implementation inherited theo dynamic dispatch.

**Composition vs inheritance?**

Composition ghép behavior, giảm coupling; inheritance khi is-a và substitutability đúng.

**Encapsulation khác abstraction?**

Encapsulation giới hạn truy cập/invariant; abstraction mô tả contract, che implementation.

## Bài thực hành

Thiết kế FavoritesStore chỉ cho thêm/xóa qua method; tạo một protocol cho hai cách lưu dữ liệu và một caller dùng chung.

**Bài trước:** [Copy-on-Write và tối ưu chi phí sao chép](copy-on-write.md)

**Bài tiếp theo:** [Protocol-Oriented Programming (POP)](pop.md)
