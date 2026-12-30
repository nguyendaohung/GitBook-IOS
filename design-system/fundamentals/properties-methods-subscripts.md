# Properties, Methods và Subscript

Property (thuộc tính) mô tả dữ liệu của một instance hoặc một kiểu. Method (phương thức) là hàm thuộc về instance hoặc kiểu. Subscript là cách truy cập giá trị bằng dấu ngoặc vuông.

## 1. Stored Property và Computed Property

```swift
struct Rectangle {
    var width: Double
    var height: Double

    var area: Double {
        width * height
    }
}

var rectangle = Rectangle(width: 3, height: 4)
print(rectangle.area) // 12.0
rectangle.width = 5
print(rectangle.area) // 20.0
```

width và height là stored properties (thuộc tính lưu trữ), tức giá trị được lưu lại. area là computed property (thuộc tính tính toán). Mỗi lần truy cập area, nó tính từ width và height hiện tại; không cần lưu area rồi cập nhật thủ công.

Computed property có thể chỉ đọc hoặc đọc/ghi thông qua getter (phần đọc) và setter (phần ghi).

```swift
struct Temperature {
    var celsius: Double

    var fahrenheit: Double {
        get {
            celsius * 9 / 5 + 32
        }
        set {
            celsius = (newValue - 32) * 5 / 9
        }
    }
}

var temperature = Temperature(celsius: 0)
print(temperature.fahrenheit) // 32.0
temperature.fahrenheit = 212
print(temperature.celsius) // 100.0
```

newValue là giá trị truyền khi gán fahrenheit. Giá trị được lưu thực tế vẫn chỉ là celsius. Nếu property chỉ có getter, có thể bỏ từ khóa get.

## 2. Property observer: willSet và didSet

```swift
struct Counter {
    var count = 0 {
        willSet {
            print("Sắp thay đổi thành \(newValue)")
        }
        didSet {
            print("Giá trị cũ là \(oldValue), mới là \(count)")
        }
    }
}

var counter = Counter()
counter.count = 5
// Sắp thay đổi thành 5
// Giá trị cũ là 0, mới là 5
```

willSet chạy trước khi gán, có newValue. didSet chạy sau khi gán, có oldValue. Khi gán giá trị giống giá trị cũ, observer vẫn có thể chạy; nếu chỉ muốn xử lý thay đổi thực sự, so sánh oldValue != count. Observer thông thường không chạy khi khởi tạo property lần đầu trong initializer của chính kiểu.

## 3. Lazy property

```swift
class Example {
    lazy var value: Int = {
        print("Khởi tạo value")
        return 10
    }()
}

let example = Example()
print("Đã tạo object")
print(example.value)
print(example.value)

// Đã tạo object
// Khởi tạo value
// 10
// 10
```

lazy (khởi tạo trì hoãn) nghĩa là giá trị chưa được tính khi tạo object mà đợi đến lần truy cập đầu tiên. Lần sau dùng giá trị đã có. lazy instance property phải là var; việc khởi tạo lần đầu không tự an toàn nếu nhiều thread truy cập đồng thời.

## 4. Instance property và type property

```swift
struct Student {
    static let schoolName = "ABC"
    var name: String
}

let a = Student(name: "An")
let b = Student(name: "Bình")

print(a.name, b.name) // An Bình
print(Student.schoolName) // ABC
```

name thuộc từng instance, mỗi học sinh có tên riêng. schoolName thuộc kiểu Student và được truy cập qua tên kiểu. static let giữ một giá trị ở cấp kiểu; nếu static var là state chung có thể sửa, cần chú ý đồng bộ trong đa luồng.

## 5. Method và mutating

```swift
struct Counter {
    var value = 0

    mutating func increment() {
        value += 1
    }
}

var counter = Counter()
counter.increment()
print(counter.value) // 1
```

Đây là ví dụ độc lập với Counter ở phần 2. Struct là value type, khi đổi property phải khai báo method mutating. Nếu counter là let, không thể gọi increment(). Class không cần mutating để sửa var của object. Xem [Struct vs Class](struct-vs-class.md).

Type method thuộc kiểu, dùng static; class method của class có thể được override nếu quy tắc cho phép. Xem [class func và static func](class-func-va-static-func-swift.md).

## 6. Subscript

```swift
struct TimesTable {
    let multiplier: Int

    subscript(index: Int) -> Int {
        multiplier * index
    }
}

let table = TimesTable(multiplier: 3)
print(table[4]) // 12
```

Subscript giúp sử dụng cú pháp table[4] thay cho một hàm riêng. Subscript có thể có getter và setter. Array cũng dùng cú pháp này, nhưng index ngoài phạm vi sẽ gây lỗi runtime; kiểm tra indices.contains(index) nếu index chưa chắc hợp lệ.

## Kiểm tra kiến thức

**Stored property và computed property khác nhau thế nào?**

Stored property giữ trạng thái thực trong instance. Computed property trả giá trị từ phép tính hoặc phần triển khai khác. Với hình chữ nhật, lưu width/height và tính area giúp tránh dữ liệu diện tích cũ không còn đúng.

**willSet khác didSet?**

willSet chạy trước phép gán, có giá trị mới newValue. didSet chạy sau khi gán, có giá trị cũ oldValue.

**lazy có tác dụng gì?**

Trì hoãn khởi tạo đến lần đầu cần dùng. Nó hữu ích khi tính giá trị tốn công và có thể không được sử dụng. lazy không đảm bảo thread safety.

**Tại sao struct cần mutating nhưng class không cần?**

Struct sửa thuộc tính tức là sửa giá trị của chính instance. Class được truy cập qua reference, khi sửa var của object không cần thay đổi binding tham chiếu. Class vẫn có quy tắc let/var đối với property.

**Bài tập:** Tạo struct Circle có radius, computed property area và method mutating resize. Thêm observer cho radius để in giá trị mới. Viết subscript cho bảng nhân.

[Tài liệu Swift – Properties](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/properties/), [Methods](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/methods/), [Subscripts](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/subscripts/)

**Bài trước:** [Struct vs Class](struct-vs-class.md)

**Bài tiếp theo:** [Initialization, Inheritance và Deinitialization](initialization-inheritance.md)
