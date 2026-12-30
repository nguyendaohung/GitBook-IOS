# Protocol-Oriented Programming (POP)

POP (Protocol-Oriented Programming – lập trình hướng giao thức) tập trung vào việc mô tả một kiểu có thể làm gì thông qua protocol. Ví dụ, Struct, Class và Enum đều có thể tuân thủ một protocol xử lý dữ liệu. Cách này giúp chia sẻ hành vi mà không nhất thiết phải kế thừa cùng một Class cha.

## Từ bài toán kế thừa đến capability

Giả sử ta định nghĩa class Bird với method fly(). Parrot và Eagle có thể override (ghi đè phương thức kế thừa), nhưng Penguin cũng là một loài chim và không bay. Việc buộc Penguin implement fly() rỗng khiến quy ước dễ gây hiểu nhầm. Cách khác là tách đặc tính chung Bird khỏi khả năng Flyable.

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

Gallery không cần biết ảnh đến từ disk hay network nếu cả hai đáp ứng quy ước FaceImageLoading. Có thể triển khai bằng struct hoặc class. Protocol extension (phần mở rộng giao thức) cung cấp default behavior khi hợp lý; nếu cần đa hình phải khai báo method là requirement.

[Tham khảo: Protocol-Oriented Programming](https://viblo.asia/p/gioi-thieu-protocol-oriented-programming-trong-swift-phan-1-naQZR1vqKvx)

## POP chuyên sâu

Protocol requirement mô tả quy ước; extension cung cấp default phần triển khai. Method chỉ có trong extension (không phải requirement) được chọn theo static type trong nhiều tình huống, không có dynamic dispatch (lựa chọn triển khai hàm lúc chạy) như requirement. Composition (ghép các thành phần để tạo hành vi) nhiều protocol nhỏ giúp tránh ép subtype hỗ trợ hành vi không có.

```swift
protocol Drawable { func draw() }
extension Drawable { func draw() { print("Default") } }
struct Circle: Drawable { func draw() { print("Circle") } }
let item: any Drawable = Circle()
item.draw() // Circle
```

## Tách năng lực thành protocol nhỏ

Thay vì tạo BaseScreen chứa logging, networking, loading, analytics (thu thập và phân tích sự kiện sử dụng) và navigation để mọi màn hình kế thừa, hãy tách từng capability thành quy ước hoặc dependency. Ví dụ NetworkLoading và AnalyticsTracking có thể được dùng riêng. Protocol extension chia sẻ default behavior, nhưng khi method chỉ có trong extension mà không phải requirement, dispatch (cơ chế lựa chọn hoặc lên lịch thực thi) khi nhìn qua protocol có thể khác mong đợi; cần chú ý nơi khai báo method.

## Kiểm tra kiến thức

### 1. Protocol extension vs inheritance?

Protocol mô tả yêu cầu và cho phép struct/class/enum cùng conform. Extension cung cấp default behavior nhưng không tạo superclass storage. Inheritance (kế thừa từ lớp cha) chia sẻ implementation/state qua quan hệ is-a của các class. Nếu chỉ cần capability tải ảnh, protocol + dependency thích hợp; nếu cần thay đổi hành vi trong framework class UIViewController, inheritance có thể là cơ chế đúng.

### 2. Tại sao dùng associatedtype?

associatedtype (kiểu liên quan do implementation xác định) biểu diễn một kiểu liên quan tới phần triển khai của protocol, chẳng hạn Repository (ranh giới truy xuất dữ liệu).Item. Compiler giữ quan hệ giữa repository và kiểu item khi dùng generic constraints. Với existential `any Repository`, một số thao tác cần biết kiểu associated cụ thể; dùng generic, constrained existential hoặc type erasure khi cần. Không dùng Any chỉ để né lỗi type.

### Câu hỏi ôn tập bổ sung

**Struct + protocol có tránh mọi race/leak?**

Không. Protocol không quyết định storage/lifetime. Struct có thể chứa mutable class shared hoặc closure giữ class mạnh; nhiều bên gọi cùng mutation vẫn race. Sử dụng value semantics đúng, kiểm tra graph ownership và isolation thay vì đổi class thành struct rồi coi đã an toàn.

**POP có thay thế OOP hoàn toàn?**

Không; UIKit/identity/shared vòng đời vẫn dùng class, protocol composition giảm coupling.

## Bài thực hành

- Tạo Cache protocol với fake và disk phần triển khai, test service không phụ thuộc concrete cache.
- Tạo protocol FaceImageLoading và hai phần triển khai: memory cache và fake. Dùng chung một bên gọi, không ép hai phần triển khai kế thừa cùng class.

**Bài trước:** [OOP: bốn tính chất và cách dùng trong Swift](oop.md)

**Bài tiếp theo:** [Access Control: phạm vi truy cập và bảo vệ invariant](access-levels.md)
