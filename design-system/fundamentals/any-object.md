# Any, AnyObject, any Protocol và some Protocol

Ta thường gặp Any khi đọc JSON hoặc AnyObject khi khai báo delegate. Tuy nhiên, dùng kiểu quá rộng làm mất thông tin mà compiler có thể kiểm tra. Generic, existential và opaque type là những cách khác nhau để cân bằng tính linh hoạt với type safety.

## Chọn đúng mức độ trừu tượng

| Kiểu | Ý nghĩa | Khi nào dùng |
| --- | --- | --- |
| Any | Giá trị thuộc mọi type | Boundary JSON động, bridging, dữ liệu heterogenous |
| AnyObject | Class reference hoặc giá trị qua Objective-C bridging phù hợp | Protocol delegate class-bound |
| any P | Một giá trị conform P, concrete type có thể khác nhau | Lưu nhiều implementation |
| some P | Một concrete type ẩn nhưng nhất quán | Return type SwiftUI, factory che implementation |
| T: P | Generic giữ type relationship | Thuật toán type-safe |

Ví dụ delegate được đánh dấu AnyObject để có thể giữ weak reference. Đừng dùng Any cho mọi model chỉ vì linh hoạt; caller sẽ phải cast runtime và có thể sai kiểu.

## Any, AnyObject, any Protocol và some Protocol

Any chứa giá trị bất kỳ (struct, class, enum, function); AnyObject là class-bound existential, có Objective-C bridging khi tương tác Foundation. any Protocol chứa conforming value, có thể là struct/class nếu protocol không class-bound. some Protocol che một concrete type cố định; generic giữ type relationship.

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

**Tại sao delegate thường AnyObject?**

Cho phép weak reference để tránh retain cycle, chỉ class instance conform.

**as? vs as!?**

as? trả optional khi cast fail; as! trap nếu type sai. Ưu tiên type-safe generic/protocol.

**AnyObject có phải mọi Swift type?**

Không, chỉ class reference trong type system; một số value có thể bridge sang Foundation object.

**Any vs any Protocol?**

Any không đảm bảo method; existential protocol giữ contract có thể gọi, tùy associated type constraints.

## Bài thực hành

Viết một delegate class-bound và một protocol không class-bound, thử conform bằng struct; so sánh with generic T.

**Bài trước:** [Type Method: class func và static func](class-func-va-static-func-swift.md)

**Bài tiếp theo:** [Generics, Optional và Codable](generics-codable.md)
