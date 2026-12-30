# Protocol

Protocol (giao thức) quy định một kiểu phải có những thuộc tính hoặc phương thức nào. Nó chỉ quy định yêu cầu, còn cách thực hiện do kiểu tuân theo protocol quyết định.

Ví dụ, cả hình vuông và hình tròn đều có thể tính diện tích, nhưng công thức khác nhau. Ta có thể dùng protocol để mô tả khả năng tính diện tích.

## 1. Khai báo protocol và conformance

```swift
protocol Shape {
    func area() -> Double
}

struct Square: Shape {
    var side: Double

    func area() -> Double {
        side * side
    }
}

struct Circle: Shape {
    var radius: Double

    func area() -> Double {
        Double.pi * radius * radius
    }
}

let square = Square(side: 4)
print(square.area()) // 16.0
```

Shape yêu cầu hàm area() trả Double; nó không quy định công thức. Dấu : Shape có nghĩa Square và Circle tuân theo protocol Shape (conformance). Compiler sẽ báo lỗi nếu một kiểu khai báo tuân theo Shape nhưng không có area() phù hợp.

Struct, class và enum đều có thể conform protocol. Protocol không phải là class cha và không tự tạo một object.

## 2. Property requirement: get và get set

```swift
protocol Named {
    var name: String { get }
}

protocol EditableName {
    var name: String { get set }
}

struct Student: Named {
    let name: String
}

struct Employee: EditableName {
    var name: String
}
```

get là yêu cầu có thể đọc thuộc tính. Kiểu triển khai có thể dùng let, var hoặc computed property có getter. get set là yêu cầu có thể đọc và ghi; let không đáp ứng được yêu cầu này.

Protocol không lưu thuộc tính name thực tế. Student và Employee tự quyết định dữ liệu đó được lưu hay được tính ra như thế nào.

## 3. Method, mutating và initializer requirement

```swift
protocol Resettable {
    mutating func reset()
}

struct Counter: Resettable {
    var value = 5

    mutating func reset() {
        value = 0
    }
}

var counter = Counter()
counter.reset()
print(counter.value) // 0
```

mutating cho phép value type (kiểu giá trị) sửa chính mình. Nếu protocol yêu cầu một method mutating, struct hoặc enum triển khai có thể sửa state. Class triển khai method tương ứng không cần từ khóa mutating.

Protocol cũng có thể yêu cầu initializer:

```swift
protocol Identified {
    init(id: Int)
}

struct Item: Identified {
    let id: Int
}

class ReferenceItem: Identified {
    let id: Int

    required init(id: Int) {
        self.id = id
    }
}
```

Struct Item có memberwise initializer phù hợp. Class không final cần required để subclass tiếp tục đáp ứng yêu cầu. Xem [Initialization](initialization-inheritance.md).

## 4. Default implementation (triển khai mặc định)

Nếu nhiều kiểu có cùng hành vi, có thể viết phần mặc định trong protocol extension (mở rộng giao thức).

```swift
protocol Greeting {
    func greet()
}

extension Greeting {
    func greet() {
        print("Hello")
    }
}

struct Person: Greeting {}

struct Teacher: Greeting {
    func greet() {
        print("Hello, students")
    }
}

Person().greet() // Hello
Teacher().greet() // Hello, students
```

Person không phải viết greet vì đã có phần mặc định. Teacher cung cấp implementation riêng. Đây là một cách tái sử dụng hành vi không cần kế thừa class.

Lưu ý nâng cao: nếu một method chỉ có trong extension, không phải requirement, hành vi khi gọi qua protocol khác với method requirement.

```swift
protocol Speaker {
    func speak()
}

extension Speaker {
    func speak() { print("Default speak") }
    func detail() { print("Default detail") }
}

struct User: Speaker {
    func speak() { print("User speak") }
    func detail() { print("User detail") }
}

let user = User()
let speaker: any Speaker = user
user.detail()    // User detail
speaker.speak()  // User speak
speaker.detail() // Default detail
```

speak được khai báo trong protocol nên Swift gọi implementation đã dùng để đáp ứng requirement. detail chỉ được khai báo trong extension, khi gọi qua any Speaker Swift chọn implementation của extension. Muốn detail có hành vi đa hình qua protocol thì khai báo detail trong protocol. Đọc phần này sau khi hiểu ví dụ đầu tiên.

## 5. Tuân nhiều protocol và giới hạn AnyObject

```swift
protocol Drawable { func draw() }
protocol Movable { func move() }

struct Point: Drawable, Movable {
    func draw() { print("Draw") }
    func move() { print("Move") }
}

func show(_ object: any Drawable & Movable) {
    object.draw()
    object.move()
}

show(Point())
```

Một kiểu có thể tuân nhiều protocol. Protocol composition (kết hợp giao thức) yêu cầu một giá trị đáp ứng nhiều khả năng. Một protocol cũng có thể kế thừa protocol khác.

Khi muốn giới hạn kiểu tham chiếu (không cho struct/enum thông thường conform), dùng AnyObject:

```swift
protocol Listener: AnyObject {
    func didChange()
}

final class TimerOwner {
    weak var listener: (any Listener)?
}
```

AnyObject là ràng buộc kiểu tham chiếu, giúp weak giữ listener mà không giữ đối tượng sống. Không thêm AnyObject vào mọi protocol; nếu không cần reference semantics, struct vẫn có thể conform.

## 6. Khi nào dùng protocol?

Protocol hữu ích khi nhiều kiểu khác nhau có cùng hành vi hoặc khi muốn một hàm không phụ thuộc vào một kiểu cụ thể.

```swift
protocol Printable {
    func printInfo()
}

struct Book: Printable {
    func printInfo() { print("Book") }
}

struct Newspaper: Printable {
    func printInfo() { print("Newspaper") }
}

func printAll(_ items: [any Printable]) {
    for item in items {
        item.printInfo()
    }
}

printAll([Book(), Newspaper()])
// Book
// Newspaper
```

Hàm printAll chỉ cần biết mỗi phần tử có printInfo(), không cần biết chính xác kiểu. Đây là abstraction (trừu tượng hóa hành vi). Nếu cần giữ quan hệ kiểu cụ thể, dùng generic constraint T: Protocol; any Protocol cho phép chứa nhiều conforming type; some Protocol ẩn một kiểu cụ thể. Xem [Generics, Optional và Codable](generics-codable.md) và [Any Object](any-object.md). Cú pháp any dùng từ Swift 5.6, các khả năng existential được mở rộng từ Swift 5.7.

## Kiểm tra kiến thức

**Protocol khác class inheritance?**

Kế thừa class tạo quan hệ giữa class cha và class con, có thể chia sẻ state và implementation. Protocol chỉ quy định các khả năng cần có, có thể được struct, enum hoặc class đáp ứng. Một class chỉ có một superclass nhưng có thể conform nhiều protocol.

**get và get set khác nhau thế nào?**

get chỉ yêu cầu đọc, nên let có thể đáp ứng. get set yêu cầu có setter, nên implementation phải cho phép ghi. Một property var cũng có thể đáp ứng get-only requirement.

**Protocol có chứa code xử lý không?**

Phần khai báo protocol mô tả requirement. Default implementation viết trong extension. Kiểu conform vẫn có thể cung cấp implementation riêng cho requirement.

**Vì sao khai báo delegate với AnyObject?**

Để giới hạn các conforming type có tham chiếu class, cho phép khai báo weak delegate. Weak giúp tránh giữ object không cần thiết. Nếu protocol chỉ mô tả phép tính hay dữ liệu, không nên giới hạn vô cớ.

**Method chỉ định nghĩa trong extension khác requirement như thế nào?**

Nếu gọi qua kiểu protocol, method chỉ thuộc extension được chọn theo static type (kiểu mà compiler biết tại nơi gọi). Method requirement cho phép chọn implementation đáp ứng của conforming type. Nếu cần đa hình, hãy khai báo requirement trước.

**Bài tập:** Viết protocol Animal có method makeSound(), tạo Dog và Cat, mỗi kiểu in một âm thanh. Viết hàm nhận danh sách any Animal và gọi makeSound().

[Tài liệu Swift – Protocols](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/)

**Bài trước:** [OOP](oop.md)

**Bài tiếp theo:** [Extension](extensions.md)
