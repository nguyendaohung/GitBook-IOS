# Any Object

Trong Swift, `AnyObject` được sử dụng để đại diện cho bất kỳ đối tượng class nào. Nó cho phép ta lưu trữ và thao tác với các đối tượng class mà không cần biết chính xác loại đối tượng đó là gì.

\
Ví dụ, giả sử bạn có một hàm nhận đối tượng class làm tham số đầu vào:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-27 at 16.30.17.png" alt=""><figcaption></figcaption></figure>

Trong trường hợp này, hàm `processObject` chỉ chấp nhận đối tượng của lớp `MyClass` và sẽ bị lỗi nếu đối tượng khác lớp `MyClass` được truyền vào. Tuy nhiên, nếu bạn muốn truyền vào một đối tượng class bất kỳ, bạn có thể sử dụng `AnyObject` thay vì `MyClass`:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-27 at 16.31.00.png" alt=""><figcaption></figcaption></figure>

Trong trường hợp này, hàm `processObject` có thể chấp nhận bất kỳ đối tượng class nào và sẽ không bị lỗi khi đối tượng khác lớp `MyClass` được truyền vào.

Tương tự, nếu bạn muốn truyền một đối tượng class không biết trước kiểu dữ liệu của nó, bạn cũng có thể sử dụng `AnyObject`:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-27 at 16.32.15.png" alt=""><figcaption></figcaption></figure>

## Kiến thức bổ sung

### Any, AnyObject, any Protocol và some Protocol

Any chứa giá trị bất kỳ (struct, class, enum, function); AnyObject là class-bound existential (kiểu bao gói một giá trị tuân protocol), có Objective-C bridging khi tương tác Foundation (framework cung cấp dịch vụ hệ thống cơ bản). any Protocol chứa conforming value, có thể là struct/class nếu protocol không class-bound. some Protocol che một kiểu cụ thể cố định; generic giữ type relationship (quan hệ giữa các kiểu dữ liệu).

```swift
protocol EventHandler: AnyObject {
    func handle()
}

final class Owner {
    weak var delegate: (any EventHandler)?
}

let values: [Any] = [1, "Swift", true]
for value in values {
    if let number = value as? Int { print(number) }
}
```

## Kiểm tra kiến thức

**Câu 1: Tại sao delegate thường AnyObject?**

Class-bound protocol bằng AnyObject giới hạn implementation là reference type, nên property delegate có thể khai báo weak (weak cần tham chiếu đối tượng). Điều này phù hợp quan hệ màn hình gọi callback về owner mà không muốn giữ owner sống. Không phải mọi protocol đều cần AnyObject; nếu mô tả behavior thuần như Formatter, struct có thể conform.

Xem [Protocol](protocols.md) để phân biệt requirement, conformance và default implementation; [Optional và Type Casting](optionals-type-casting.md) giải thích kỹ `is`, `as`, `as?`, `as!` và ví dụ downcast trong UIKit.
