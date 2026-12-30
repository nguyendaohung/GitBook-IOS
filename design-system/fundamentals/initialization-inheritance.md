# Initialization, Inheritance và Deinitialization

Initializer (hàm khởi tạo) dùng để tạo instance có dữ liệu ban đầu hợp lệ. Khi khởi tạo xong, mọi stored property bắt buộc phải có giá trị.

## 1. Default initializer và memberwise initializer

```swift
struct Preferences {
    var darkMode = false
}

let preferences = Preferences()
print(preferences.darkMode) // false

struct Student {
    let name: String
    var age: Int
}

let student = Student(name: "An", age: 20)
print(student.name) // An
```

Preferences() là default initializer (khởi tạo mặc định): mọi thuộc tính đã có giá trị ban đầu. Student(name:age:) là memberwise initializer (khởi tạo theo thuộc tính) được Swift tạo cho struct khi đủ điều kiện. Class không được tổng hợp memberwise initializer như struct.

## 2. Custom initializer và init?

```swift
struct Student {
    let name: String
    let age: Int

    init?(name: String, age: Int) {
        guard !name.isEmpty, age >= 0 else {
            return nil
        }
        self.name = name
        self.age = age
    }
}

let valid = Student(name: "An", age: 20)
let invalid = Student(name: "", age: -1)
print(valid?.name ?? "Không hợp lệ") // An
print(invalid == nil) // true
```

Ví dụ này độc lập với Student ở phần 1. init? là failable initializer (khởi tạo có thể thất bại). Nếu dữ liệu không hợp lệ, initializer trả nil; biến nhận có kiểu Optional<Student>. Nếu cần biết chính xác nguyên nhân thất bại, dùng initializer có `throws` và Error (cú pháp `init(name: String) throws`). Xem [Error Handling](error-handling.md).

## 3. Designated initializer và convenience initializer

```swift
class Person {
    let name: String
    let age: Int

    init(name: String, age: Int) {
        self.name = name
        self.age = age
    }

    convenience init(name: String) {
        self.init(name: name, age: 18)
    }
}

let person = Person(name: "An")
print(person.age) // 18
```

Designated initializer (khởi tạo chính) chịu trách nhiệm gán các stored property của class. Convenience initializer (khởi tạo tiện ích) cung cấp cách khởi tạo ngắn hơn nhưng phải gọi initializer khác trong cùng class bằng self.init. Cuối cùng, một designated initializer phải được gọi.

```text
Person(name: "An")
       |
       v
convenience init(name:)
       | self.init(name:age:)
       v
designated init(name:age:)
       |
       v
Person có name và age
```

## 4. Inheritance, super.init và override

```swift
class Animal {
    let name: String

    init(name: String) {
        self.name = name
    }

    func speak() {
        print("Animal sound")
    }
}

final class Dog: Animal {
    let breed: String

    init(name: String, breed: String) {
        self.breed = breed
        super.init(name: name)
    }

    override func speak() {
        print("Woof")
    }
}

let dog = Dog(name: "Milo", breed: "Poodle")
print(dog.name) // Milo
dog.speak() // Woof
```

Dog kế thừa Animal. Subclass khởi tạo property do mình khai báo (breed) trước, rồi gọi super.init để superclass khởi tạo name. Swift có two-phase initialization (khởi tạo hai giai đoạn): khởi tạo storage của toàn bộ hệ thống lớp trước, sau đó mới cho phép sử dụng self bình thường và tùy chỉnh object. Không gọi instance method hoặc để self thoát ra trước khi object hợp lệ.

override thay cách triển khai method được kế thừa. final ngăn subclass hoặc override member. Subclass có thể tự thừa kế initializer trong một số điều kiện; không mặc định rằng mọi init của superclass đều dùng được. Với các subclass không thêm designated initializer và mọi property mới có default, designated initializer của superclass có thể được thừa kế. Nếu đáp ứng tất cả designated initializer của superclass, convenience initializer cũng có thể được thừa kế theo quy tắc Swift.

## 5. required initializer

```swift
class Animal {
    let name: String

    required init(name: String) {
        self.name = name
    }
}

class Cat: Animal {
    required init(name: String) {
        super.init(name: name)
    }
}

let cat = Cat(name: "Kitty")
print(cat.name) // Kitty
```

required có nghĩa các subclass phải đáp ứng initializer tương ứng, bằng cách triển khai hoặc thừa kế hợp lệ. Khi subclass triển khai required initializer từ superclass, dùng required, không cần ghi override. Với protocol có initializer requirement, class không final cũng thường cần required.

## 6. Deinit

```swift
class Person {
    let name: String

    init(name: String) {
        self.name = name
        print("Init \(name)")
    }

    deinit {
        print("Deinit \(name)")
    }
}

var person: Person? = Person(name: "An")
person = nil
// Init An
// Deinit An (khi không còn strong reference khác)
```

deinit (hàm hủy) chạy khi instance class được ARC giải phóng. Không gọi trực tiếp deinit. Nếu class vẫn còn được giữ bằng strong reference, deinit chưa chạy. Tìm hiểu thêm tại [Memory leaks](memory-leaks.md).

Struct và enum Copyable thông thường không có deinit; các kiểu noncopyable trong Swift hiện đại có quy tắc riêng. Không chờ deinit để đảm bảo lưu dữ liệu quan trọng vì hệ thống có thể kết thúc process.

## Kiểm tra kiến thức

**Struct có memberwise initializer còn class thì không, tại sao?**

Swift cung cấp initializer theo thuộc tính cho struct khi đủ điều kiện. Class có quy tắc kế thừa và khởi tạo riêng; nếu không có default initializer phù hợp thì cần tự định nghĩa init.

**init? khác init throws?**

init? báo khởi tạo thất bại bằng nil. init throws cung cấp Error giúp caller biết nguyên nhân, chẳng hạn tuổi âm hoặc tên rỗng.

**Designated và convenience init khác nhau thế nào?**

Designated init là đường khởi tạo chính, gán property và gọi designated init của superclass nếu có. Convenience init chỉ hỗ trợ cách gọi khác và phải dẫn đến designated init của cùng class.

**required và override khác nhau?**

required yêu cầu các subclass tiếp tục có initializer tương ứng. override báo member đang ghi đè member được kế thừa. Khi triển khai required initializer đã được đánh dấu ở superclass, dùng required mà không cần override.

**Bài tập:** Tạo struct Product có price không âm bằng init?. Tạo class Animal và subclass Bird, log init/deinit để quan sát thứ tự.

[Tài liệu Swift – Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/), [Inheritance](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/inheritance/), [Deinitialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/deinitialization/)

**Bài trước:** [Properties, Methods và Subscript](properties-methods-subscripts.md)

**Bài tiếp theo:** [Performance của Struct và Class](struct-performance.md)
