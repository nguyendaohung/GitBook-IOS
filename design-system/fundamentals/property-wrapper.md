# Property Wrapper

* **Property Wrappers** là một tính năng mới được giới thiệu từ Swift 5.1. Nó cung cấp cách để quản lý các thuộc tính trong các lớp và cấu trúc của chúng ta một cách dễ dàng và linh hoạt hơn. Property Wrappers cho phép chúng ta đóng gói logic quản lý thuộc tính vào một đối tượng riêng biệt, được gọi là "Wrapper", mà có thể được sử dụng bên trong các thuộc tính để cung cấp các tính năng bổ sung.

\
Dưới đây là một ví dụ đơn giản về cách sử dụng Property Wrappers trong Swift:

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-22 at 13.01.38.png" alt=""><figcaption></figcaption></figure>

Ở đây, chúng ta định nghĩa một Property Wrapper mới được gọi là `Trimmed`, nó sẽ loại bỏ các khoảng trắng và dấu xuống dòng không cần thiết của chuỗi được gán cho thuộc tính đó. Sau đó, chúng ta sử dụng Property Wrapper này trong một cấu trúc `User` để đảm bảo rằng các trường `name`, `email`, và `password` được làm sạch trước khi được lưu trữ.

## Kiến thức bổ sung

### wrappedValue, projectedValue và storage

```swift
@propertyWrapper
struct Clamped {
    private var value: Int
    private let range: ClosedRange<Int>

    init(wrappedValue: Int, _ range: ClosedRange<Int>) {
        self.range = range
        value = min(max(wrappedValue, range.lowerBound), range.upperBound)
    }

    var wrappedValue: Int {
        get { value }
        set { value = min(max(newValue, range.lowerBound), range.upperBound) }
    }
}

struct Settings {
    @Clamped(0...100) var volume = 50
}
var settings = Settings()
settings.volume = 150 // 100
```

Compiler sinh backing storage _volume; wrappedValue là property interface; projectedValue nếu khai báo tạo $volume. SwiftUI (framework mô tả giao diện theo state) @State (nguồn state cục bộ do SwiftUI quản lý) có projected Binding, @Published có projected Publisher (nguồn phát giá trị trong Combine), @AppStorage liên kết UserDefaults (kho thiết lập nhỏ dạng key-value). Wrapper không tự thread-safe, không dùng trim password vì có thể thay credential người dùng nhập. SwiftData (framework lưu trữ dùng model Swift) @Model (macro khai báo model lưu trữ SwiftData) và Observation (cơ chế quan sát thay đổi) @Observable (macro tổng hợp cơ chế quan sát) là macro, không phải property wrapper.

## Kiểm tra kiến thức

**Câu 1: Property wrapper vs macro?**

Wrapper tạo cơ chế storage/access thông qua wrappedValue và projectedValue. Macro tạo hoặc biến đổi source declaration theo quy tắc compiler, ví dụ @Observable tổng hợp logic quan sát. Cùng dùng ký hiệu @ nhưng không đồng nghĩa. Đừng đoán lifetime hoặc data flow chỉ từ syntax, hãy đọc semantics của tính năng.

Xem [Properties, Methods và Subscript](properties-methods-subscripts.md) để nắm stored/computed property, getter/setter và observer trước khi học wrapper; [Swift nâng cao](advanced-swift.md) phân biệt property wrapper với Macro.
