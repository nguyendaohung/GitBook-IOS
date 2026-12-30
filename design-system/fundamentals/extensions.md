# Extension

Extension (mở rộng kiểu) giúp bổ sung chức năng cho một kiểu dữ liệu đã tồn tại mà không cần sửa phần khai báo ban đầu. Ta có thể mở rộng struct, class, enum và protocol, kể cả một số kiểu thuộc thư viện Swift.

## 1. Ví dụ đơn giản

Giả sử ta cần kiểm tra một số nguyên có phải là số chẵn hay không. Thay vì viết một hàm riêng, có thể thêm thuộc tính vào Int:

```swift
extension Int {
    var isEven: Bool {
        self % 2 == 0
    }
}

print(4.isEven) // true
print(7.isEven) // false
```

self trong extension là giá trị đang được sử dụng. Với 4.isEven, self là 4; kết quả của 4 % 2 == 0 là true. Extension không tạo kiểu Int mới; nó thêm member (thành viên) vào kiểu đã có.

## 2. Extension có thể thêm những gì?

```swift
extension String {
    func repeated(_ count: Int) -> String {
        String(repeating: self, count: Swift.max(0, count))
    }
}

print("Hi".repeated(3)) // HiHiHi
```

| Có thể thêm | Không thể thêm trực tiếp |
| --- | --- |
| Method (phương thức) | Instance stored property (thuộc tính lưu trữ) |
| Computed property (thuộc tính tính toán) | Property observer vào property đã có |
| Subscript | Designated initializer hoặc deinit của class |
| Nested type, protocol conformance | Override thông thường member đã có |
| Initializer theo quy tắc của kiểu | Stored state mới cho mỗi instance |

Ví dụ sau không hợp lệ:

```swift
struct Person {
    let name: String
}

extension Person {
    // var age: Int = 0 // Lỗi: không thêm instance stored property
    var greeting: String {
        "Hello \(name)"
    }
}

print(Person(name: "An").greeting) // Hello An
```

Extension có thể tính greeting từ name nhưng không được thêm vùng nhớ age riêng cho mỗi Person. Nếu dữ liệu age thực sự cần lưu, khai báo nó trong struct Person. Type-level static stored property có quy tắc riêng và không tạo state riêng cho mỗi instance.

## 3. Thêm initializer vào struct

```swift
struct Size {
    let width: Double
    let height: Double
}

extension Size {
    init(square side: Double) {
        self.init(width: side, height: side)
    }
}

let rectangle = Size(width: 2, height: 3)
let square = Size(square: 4)
print(square.width, square.height) // 4.0 4.0
```

Initializer mới cung cấp cách tạo hình vuông ngắn hơn. Đặt custom initializer trong extension cùng module giúp giữ memberwise initializer (khởi tạo theo thuộc tính) nếu struct đủ điều kiện tổng hợp. Với class, extension có thể thêm convenience initializer, không thêm designated initializer. Xem [Initialization](initialization-inheritance.md).

## 4. Thêm protocol conformance

```swift
struct Book {
    let title: String
}

extension Book: CustomStringConvertible {
    var description: String {
        "Book: \(title)"
    }
}

print(Book(title: "Swift")) // Book: Swift
```

CustomStringConvertible là protocol của Swift để mô tả một giá trị dưới dạng String. Book được mở rộng để đáp ứng requirement description. Tách phần conformance ra extension giúp đọc code dễ hơn, đặc biệt khi một kiểu conform nhiều protocol.

Private member của kiểu có thể được truy cập bởi extension của chính kiểu đó nếu extension nằm cùng file. Khi tách sang file khác, private không cho phép truy cập như vậy. Xem [Access Levels](access-levels.md).

## 5. Protocol extension và conditional extension

Protocol extension cung cấp implementation dùng chung cho các kiểu conform:

```swift
protocol Greeting {
    var name: String { get }
}

extension Greeting {
    func sayHello() {
        print("Hello \(name)")
    }
}

struct Student: Greeting {
    let name: String
}

Student(name: "An").sayHello() // Hello An
```

Method sayHello sử dụng name do Student cung cấp. Nếu muốn method có đa hình qua protocol, khai báo nó thành requirement rồi bổ sung implementation mặc định. Xem [Protocol](protocols.md).

Conditional extension (mở rộng có điều kiện) giúp giới hạn kiểu được áp dụng:

```swift
extension Array where Element == Int {
    func sum() -> Int {
        reduce(0, +)
    }
}

print([1, 2, 3].sum()) // 6
```

Chỉ Array có phần tử Int mới dùng được sum ở trên; Array<String> không dùng được. where biểu diễn điều kiện kiểu. Không cần biết generic nâng cao để dùng ví dụ này; học thêm tại [Generics](generics-codable.md).

## Kiểm tra kiến thức

**Extension khác kế thừa (inheritance) như thế nào?**

Extension bổ sung chức năng cho kiểu hiện có, không tạo kiểu con. Kế thừa tạo subclass và cho phép override member hợp lệ của class cha. Struct và enum cũng dùng extension dù không kế thừa class.

**Vì sao không thêm được stored property vào extension?**

Stored property cần vùng lưu trữ riêng và phải được khởi tạo cùng instance. Extension không được thay đổi cấu trúc lưu trữ đó. Computed property không lưu giá trị riêng mà tính dựa trên những gì đã có, nên có thể thêm.

**Khi nào nên dùng extension?**

Khi cần bổ sung một hành vi nhỏ thuộc về kiểu, thêm conformance hoặc tổ chức các method cùng nhóm. Nếu một chức năng cần nhiều state riêng, hãy tạo kiểu phù hợp thay vì cố nhét vào extension.

**Extension có override method của class cha không?**

Extension không phải cơ chế override thông thường. Dùng khai báo subclass để override member được phép; protocol default implementation có quy tắc riêng, đã trình bày ở bài Protocol.

**Bài tập:** Viết extension Int thêm computed property isPositive; viết extension String có method thêm dấu chấm than; mở rộng struct Rectangle để thêm computed property area.

[Tài liệu Swift – Extensions](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/extensions/)

**Bài trước:** [Protocol](protocols.md)

**Bài tiếp theo:** [POP](pop.md)
