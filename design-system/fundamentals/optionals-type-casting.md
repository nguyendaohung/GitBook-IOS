# Optional và Type Casting

Optional (kiểu có thể có hoặc không có giá trị) dùng khi dữ liệu chưa chắc tồn tại. Ví dụ biến age có thể chứa một số nguyên hoặc chưa có giá trị nào.

## 1. Khai báo Optional

```swift
var age: Int? = nil
age = 20
print(age as Any) // Optional(20)
```

Int? tương đương Optional<Int>. Nó khác Int thông thường vì có thể là nil. Nil không phải 0, false hay chuỗi rỗng.

Optional là một enum có hai case: .some(value) chứa giá trị và .none không có giá trị. Muốn tính toán với age như Int, cần mở Optional (unwrap).

## 2. if let và guard let

```swift
let name: String? = "An"

if let value = name {
    print("Tên:", value)
} else {
    print("Chưa có tên")
}
// Tên: An
```

if let chỉ thực hiện nhánh if khi name có giá trị, biến value có kiểu String. Nếu name nil, chạy else. value chỉ tồn tại trong khối if.

```swift
func greet(_ name: String?) {
    guard let name else {
        print("Chưa có tên")
        return
    }
    print("Hello \(name)")
}

greet(nil) // Chưa có tên
greet("An") // Hello An
```

guard let kiểm tra một điều kiện cần để tiếp tục. Nếu nil thì phải thoát phạm vi bằng return, throw, break... Nếu có giá trị thì biến name đã unwrap có thể dùng trong phần còn lại của hàm. Cú pháp guard let name rút gọn dùng từ Swift 5.7; phiên bản đầy đủ là guard let name = name.

## 3. Nil-coalescing và Optional Chaining

```swift
let name: String? = nil
let displayName = name ?? "Unknown"
print(displayName) // Unknown
```

?? trả giá trị bên trái nếu có, nếu nil mới tính và lấy vế bên phải.

```swift
struct Person {
    var name: String
}
let person: Person? = nil
print(person?.name as Any) // nil
```

?. (Optional chaining, chuỗi truy cập an toàn) chỉ truy cập property nếu object có giá trị. Kết quả vẫn là Optional. Nếu gặp nil thì không chạy phần truy cập tiếp theo.

## 4. Force unwrap và IUO

```swift
let name: String? = "An"
print(name!) // An

// let empty: String? = nil
// print(empty!) // Crash nếu chạy
```

! gọi là force unwrap (ép mở Optional), nghĩa là lập trình viên khẳng định có giá trị. Nếu thực tế là nil thì chương trình trap. Nếu chưa chắc chắn, dùng if let, guard let hoặc ??.

Implicitly unwrapped optional (Optional tự ép mở) như String! thường gặp ở IBOutlet của UIKit. Nó vẫn có thể nil, và khi sử dụng như String lúc nil sẽ crash. Không dùng ! để né việc xử lý dữ liệu thiếu.

## 5. Optional map và flatMap

```swift
let text: String? = "42"
let count = text.map { $0.count } // Int?, Optional(2)
let number = text.flatMap { Int($0) } // Int?, Optional(42)
print(count as Any)
print(number as Any)
```

map biến đổi giá trị khi Optional có .some. flatMap phù hợp khi phép biến đổi đã trả Optional, để tránh Optional lồng nhau. Nếu text nil thì cả hai không gọi closure và trả nil.

## 6. Type Casting: is, as, as?, as!

Type Casting (Kiểm tra hoặc ép kiểu) dùng để kiểm tra một giá trị có tương thích với kiểu mong muốn hay không.

```swift
class Animal {}
class Dog: Animal {
    func bark() { print("Woof") }
}

let animal: Animal = Dog()

print(animal is Dog) // true
if let dog = animal as? Dog {
    dog.bark() // Woof
}
```

animal được khai báo kiểu Animal nhưng instance thực là Dog. as? kiểm tra và trả Optional<Dog>; nếu không phải Dog, kết quả nil.

| Cú pháp | Công dụng |
| --- | --- |
| is | Kiểm tra kiểu, trả Bool |
| as | Chuyển kiểu hợp lệ, ví dụ Dog sang Animal |
| as? | Ép kiểu có kiểm tra, thất bại trả nil |
| as! | Ép kiểu bắt buộc, thất bại trap |

```swift
let values: [Any] = [1, "Hello", 3]

for value in values {
    if let number = value as? Int {
        print(number)
    }
}
// 1
// 3
```

Any có thể chứa giá trị nhiều kiểu. as? giúp lấy những phần tử Int mà không crash khi gặp String. Không nhầm casting với chuyển đổi dữ liệu: muốn biến "123" thành Int, dùng Int("123"), không dùng as? Int.

## Kiểm tra kiến thức

**Vì sao không thể cộng Int? trực tiếp với Int?**

Optional có thể nil, compiler cần biết cách xử lý trường hợp thiếu. Mở Optional bằng if let/guard let hoặc dùng fallback có ý nghĩa. Ví dụ (age ?? 0) + 1 chỉ hợp lệ về nghiệp vụ nếu nil thực sự được coi là 0.

**guard let khác if let?**

guard let hữu ích khi điều kiện bắt buộc để tiếp tục hàm, nil thì thoát sớm. if let phù hợp khi xử lý một nhánh có dữ liệu, có thể có else. Biến guard let dùng được sau guard trong cùng scope.

**as? khác as! như thế nào?**

as? kiểm tra và trả Optional nếu kiểu phù hợp. as! khẳng định cast thành công; nếu thực tế không phù hợp sẽ trap.

**Khi nào sử dụng Optional, khi nào dùng throws?**

Optional khi tình huống thiếu dữ liệu là điều bình thường. throws khi thao tác thất bại và bên gọi cần hiểu lý do để xử lý. Xem [Error Handling](error-handling.md).

**Bài tập:** Khai báo String? là điểm số dạng chuỗi; dùng flatMap để chuyển sang Int?. Thử nil, "10" và "abc". Viết hàm nhận Any rồi kiểm tra là String hay Int.

[Tài liệu Swift – Optional Chaining](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/optionalchaining/), [Type Casting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/typecasting/)

**Bài trước:** [Enum (Enumeration)](enums.md)

**Bài tiếp theo:** [Error Handling: throws, do-catch, try, try? và try!](error-handling.md)
