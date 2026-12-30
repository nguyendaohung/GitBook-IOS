# Protocol-Oriented Programming (POP)

Khi mọi model đều kế thừa cùng base class, một loại mới có thể bị buộc triển khai hành vi mà nó không có. Protocol mô tả capability, còn conformance và composition cho phép từng type chọn phần cần thiết. POP bổ sung cho OOP, không loại bỏ class.

## Từ bài toán kế thừa đến capability

Giả sử ta định nghĩa class Bird với method fly(). Parrot và Eagle có thể override, nhưng Penguin cũng là một loài chim và không bay. Việc buộc Penguin implement fly() rỗng khiến contract dễ gây hiểu nhầm. Cách khác là tách đặc tính chung Bird khỏi khả năng Flyable.

```swift
protocol Bird {
    var name: String { get }
}

protocol Flyable {
    func fly()
}

extension Flyable {
    func fly() { print("Đang bay") }
}

struct Parrot: Bird, Flyable { let name: String }
struct Eagle: Bird, Flyable { let name: String }
struct Penguin: Bird { let name: String }

let parrot = Parrot(name: "Parrot")
parrot.fly()
let penguin = Penguin(name: "Penguin")
// penguin.fly() không tồn tại: compiler bảo vệ contract.
```

Chim cánh cụt vẫn có lông và là chim; nó chỉ không có capability Flyable. Nếu có yêu cầu xử lý lông vũ chung, định nghĩa protocol phù hợp hoặc property chung ở Bird, tránh tạo setter mặc định bỏ qua dữ liệu.

## Từ concept đến iOS

Gallery không cần biết ảnh đến từ disk hay network nếu cả hai đáp ứng contract FaceImageLoading. Có thể triển khai bằng struct hoặc class. Protocol extension cung cấp default behavior khi hợp lý; nếu cần đa hình phải khai báo method là requirement.

[Tham khảo: Protocol-Oriented Programming](https://viblo.asia/p/gioi-thieu-protocol-oriented-programming-trong-swift-phan-1-naQZR1vqKvx)

## POP chuyên sâu

Protocol requirement mô tả contract; extension cung cấp default implementation. Method chỉ có trong extension (không phải requirement) được chọn theo static type trong nhiều tình huống, không có dynamic dispatch như requirement. Composition nhiều protocol nhỏ giúp tránh ép subtype hỗ trợ hành vi không có.

```swift
protocol Drawable { func draw() }
extension Drawable { func draw() { print("Default") } }
struct Circle: Drawable { func draw() { print("Circle") } }
let item: any Drawable = Circle()
item.draw() // Circle
```

## Bài tập trong bài

- Tạo Cache protocol với fake và disk implementation, test service không phụ thuộc concrete cache.

## Kiểm tra kiến thức

**Protocol extension vs inheritance?**

Extension chia sẻ default behavior giữa conforming types; inheritance chia sẻ class identity/state, single superclass.

**Struct + protocol có tránh mọi race/leak?**

Không. Struct chứa reference có thể share mutable state, closure giữ class, concurrent mutation vẫn race.

**Tại sao dùng associatedtype?**

Biểu diễn quan hệ type trong contract; generic constraint giữ type relationship, existential có giới hạn.

**POP có thay thế OOP hoàn toàn?**

Không; UIKit/identity/shared lifetime vẫn dùng class, protocol composition giảm coupling.

## Bài thực hành

Tạo protocol FaceImageLoading và hai implementation: memory cache và fake. Dùng chung một caller, không ép hai implementation kế thừa cùng class.

**Bài trước:** [OOP: bốn tính chất và cách dùng trong Swift](oop.md)

**Bài tiếp theo:** [Access Control: phạm vi truy cập và bảo vệ invariant](access-levels.md)
