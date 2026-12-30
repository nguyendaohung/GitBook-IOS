# Swift nâng cao: Memory Safety, Availability, Nested Types và Macro

Bài này dành cho người đã nắm các kiểu dữ liệu và hàm cơ bản. Không cần ghi nhớ hết ngay lần đầu; học từng khái niệm khi gặp ví dụ tương ứng.

## 1. Typealias và Nested Type

```swift
typealias Score = Int

let math: Score = 10
print(math + 2) // 12
```

typealias là bí danh kiểu, dùng tên mới để diễn đạt ý nghĩa dễ hiểu, nhưng không tạo kiểu dữ liệu mới. Score vẫn là Int.

```swift
struct Rectangle {
    enum Unit {
        case centimeter
        case meter
    }

    let width: Double
    let height: Double
    let unit: Unit
}

let rectangle = Rectangle(width: 2, height: 3, unit: .meter)
print(rectangle.width) // 2.0
```

Nested type (kiểu lồng) là type nằm trong type khác. Unit gắn với Rectangle và có thể gọi Rectangle.Unit. Dùng để nhóm khái niệm có liên quan.

## 2. Memory Safety và inout

```swift
func swapValues(_ a: inout Int, _ b: inout Int) {
    let temp = a
    a = b
    b = temp
}

var first = 1
var second = 2
swapValues(&first, &second)
print(first, second) // 2 1
```

Swift yêu cầu exclusive access (quyền truy cập độc quyền) với giá trị đang bị thay đổi bằng inout. Không gọi swapValues(&first, &first) vì hai tham số yêu cầu quyền truy cập ghi chồng lấn cùng một biến. Compiler có thể phát hiện lỗi trước khi chạy, một số trường hợp được kiểm tra lúc runtime.

Memory safety (an toàn truy cập bộ nhớ) khác thread safety (an toàn đa luồng) và ARC (quản lý vòng đời tham chiếu). Nếu nhiều task dùng chung state, vẫn cần isolation hoặc đồng bộ đúng cách. Xem [Structured Concurrency](../multi-thread/structured-concurrency.md).

Unsafe pointers (con trỏ không được bảo đảm an toàn) chỉ dùng khi cần tương tác C/SDK thấp cấp. Không giữ con trỏ từ Data.withUnsafeBytes ngoài closure, vì vùng nhớ chỉ được đảm bảo theo thời hạn trong contract.

## 3. OptionSet và bit flags

Enum thường biểu diễn một case trong nhiều case. OptionSet dùng khi nhiều tùy chọn có thể cùng tồn tại.

```swift
struct Permission: OptionSet {
    let rawValue: UInt8

    static let read = Permission(rawValue: 1 << 0)
    static let write = Permission(rawValue: 1 << 1)
    static let execute = Permission(rawValue: 1 << 2)
}

var permission: Permission = [.read, .write]
print(permission.contains(.read)) // true
print(permission.contains(.execute)) // false
permission.insert(.execute)
```

Mỗi tùy chọn dùng một bit riêng. 1 << 0 = 1, 1 << 1 = 2, 1 << 2 = 4. OptionSet giúp kết hợp nhiều flag. Nếu không cần bit flags, một Set chứa enum hoặc struct Bool cũng có thể phù hợp. Ví dụ permission ở đây chỉ minh họa toán tử bit, không triển khai hệ thống phân quyền thực tế.

Swift hỗ trợ custom operators (toán tử tự định nghĩa) nhưng tên hàm rõ ràng thường dễ học và bảo trì hơn; chỉ chọn toán tử khi hành vi thực sự có nghĩa tự nhiên.

## 4. Availability và conditional compilation

```swift
if #available(iOS 17, *) {
    print("iOS 17 trở lên")
} else {
    print("iOS cũ hơn")
}
```

Trong môi trường iOS, #available kiểm tra phiên bản hệ điều hành lúc chạy, giúp chọn nhánh sử dụng API tương thích. @available có thể đánh dấu một declaration chỉ khả dụng từ phiên bản nhất định. SDK của trình biên dịch cần biết API đó.

```swift
#if DEBUG
print("Debug build")
#else
print("Release hoặc không có DEBUG")
#endif
```

#if là conditional compilation (điều kiện biên dịch): compiler chỉ đưa nhánh phù hợp vào bản build. DEBUG chỉ có khi target khai báo condition đó. Không nhầm #if với if hoặc #available. Xem [Scheme, Target, Enviroment](scheme-target-enviroment.md).

## 5. Macro (Swift 5.9+)

Macro là cơ chế mở rộng mã trong lúc biên dịch. Ví dụ @Observable thuộc framework Observation:

```swift
import Observation

@available(iOS 17.0, *)
@Observable
final class Counter {
    var value = 0
}
```

@Observable tạo code hỗ trợ theo dõi thay đổi của property, không cần tự viết toàn bộ cơ chế thông báo. Ví dụ yêu cầu Swift 5.9+ và SDK hỗ trợ Observation (iOS 17+). Macro không thay thế ARC hoặc tự đảm bảo thread safety.

Property wrapper (lớp bọc thuộc tính) quản lý truy cập qua wrappedValue/projectedValue; macro mở rộng code tại compile time. Hai khái niệm không giống nhau. Xem [Property Wrapper](property-wrapper.md). Chỉ tự tạo macro khi thực sự cần, vì phải thêm compiler plugin và kiểm thử code được sinh ra.

## 6. Đọc thêm

Sau khi nắm value/reference type, generic và protocol, có thể đọc thêm:

* [Generics](generics-codable.md): generic constraints, associatedtype, any, some, type erasure.
* [Memory leaks](memory-leaks.md): strong, weak, unowned, ARC.
* [Structured Concurrency](../multi-thread/structured-concurrency.md): Actor, Sendable và data race.
* Copyable/noncopyable, borrowing/consuming, Objective-C interoperability (@objc, dynamic) là những chủ đề nâng cao cần tra Language Guide theo toolchain khi gặp yêu cầu thực tế.

## Kiểm tra kiến thức

**typealias có tạo kiểu mới không?**

Không. typealias Score = Int vẫn là Int. Nếu cần bắt lỗi truyền nhầm hai loại dữ liệu có cùng kiểu raw value, tạo struct riêng.

**OptionSet khác enum?**

Enum biểu diễn một case cụ thể; OptionSet kết hợp nhiều tùy chọn độc lập. Ví dụ bật read và write cùng lúc.

**#available khác #if?**

#available kiểm tra hệ điều hành lúc chạy. #if chọn mã được biên dịch, tùy cấu hình/platform/compiler. Không thể dùng một cơ chế thay thế mọi trường hợp của cơ chế còn lại.

**Bài tập:** Viết OptionSet gồm ba tùy chọn, tạo typealias và nested enum; thử bật hai option, rồi kiểm tra contains.

[Tài liệu Swift – Memory Safety](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/memorysafety/), [Nested Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/nestedtypes/), [Macros](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/macros/)

**Bài trước:** [Property Wrapper](property-wrapper.md)

**Bài tiếp theo:** [🧝‍♀️ Design Patterns/Architecture](../design-patterns-architecture/README.md)
