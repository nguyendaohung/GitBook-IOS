# Swift căn bản: kiểu dữ liệu, hàm và control flow

Để học Swift, trước tiên cần biết cách lưu một giá trị, thực hiện phép tính, kiểm tra điều kiện và viết một hàm. Các bài sau sẽ giải thích chi tiết hơn; phần này chỉ giúp làm quen với cú pháp.

## 1. let, var và kiểu dữ liệu

```swift
let name = "An"
var age = 20
age = 21
print(name, age) // An 21
```

let dùng khi không muốn biến được gán lại, var dùng khi cần thay đổi. Swift suy luận kiểu (type inference) từ giá trị khởi tạo: name là String, age là Int. Có thể ghi kiểu một cách rõ ràng:

```swift
let count: Int = 5
let height: Double = 1.7
let isAdult: Bool = true
let message: String = "Hello"
```

| Kiểu | Ý nghĩa |
| --- | --- |
| Int | Số nguyên |
| Double | Số thực |
| Bool | true hoặc false |
| String | Chuỗi ký tự |
| Character | Một ký tự Unicode |

Swift là ngôn ngữ type-safe (kiểm tra kiểu an toàn). Không thể gán String vào biến Int nếu chưa chuyển đổi hợp lệ. let không đồng nghĩa object class được tham chiếu trở thành bất biến; xem [Struct vs Class](struct-vs-class.md).

## 2. Collection: Array, Set và Dictionary

```swift
let names = ["An", "Bình", "Cường"]
let uniqueNumbers: Set<Int> = [1, 2, 2, 3]
let scores = ["An": 8, "Bình": 9]

print(names[0]) // An
print(uniqueNumbers.count) // 3
print(scores["An"] as Any) // Optional(8)
```

Array lưu nhiều phần tử có thứ tự. Set không giữ thứ tự cố định và không có phần tử trùng nhau. Dictionary lưu cặp key/value. Dictionary tra key không tồn tại trả nil. Học thêm tại [Collections](collections-algorithms.md).

## 3. Optional và control flow

```swift
let score: Int? = 8
if let score {
    if score >= 5 {
        print("Đạt")
    } else {
        print("Chưa đạt")
    }
} else {
    print("Chưa có điểm")
}
```

Optional (kiểu có hoặc không có giá trị) ghi bằng dấu ?. if let lấy giá trị nếu không nil. Dùng guard khi thiếu dữ liệu thì không thể tiếp tục hàm. Cú pháp if let score rút gọn từ Swift 5.7.

```swift
func showScore(_ score: Int?) {
    guard let score else {
        print("Chưa có điểm")
        return
    }
    print(score)
}
showScore(nil) // Chưa có điểm
```

if chọn nhánh điều kiện; guard kiểm tra điều kiện bắt buộc và thoát sớm nếu sai. for-in dùng để duyệt danh sách:

```swift
for number in 1...3 {
    print(number)
}
// 1
// 2
// 3
```

Đọc tiếp [Optional](optionals-type-casting.md) và [Operators, String, Control Flow](operators-string-control-flow.md).

## 4. Enum, struct và class

```swift
enum Direction {
    case north, south, east, west
}

struct Point {
    var x: Int
    var y: Int
}

let direction = Direction.north
let point = Point(x: 1, y: 2)
```

Enum biểu diễn một trong các lựa chọn xác định; struct biểu diễn dữ liệu với nhiều thuộc tính. Class cũng có property và method nhưng dùng reference semantics (ngữ nghĩa tham chiếu). Chi tiết tại [Enum](enums.md), [Struct vs Class](struct-vs-class.md).

## 5. Function

```swift
func add(_ a: Int, _ b: Int) -> Int {
    return a + b
}
print(add(2, 3)) // 5
```

func khai báo hàm, hai Int là tham số, -> Int là kiểu kết quả. Khi hàm có thể thất bại, Swift cho phép khai báo throws và báo lỗi bằng throw.

```swift
enum MathError: Error {
    case zeroDivisor
}

func divide(_ a: Double, by b: Double) throws -> Double {
    guard b != 0 else { throw MathError.zeroDivisor }
    return a / b
}

do {
    print(try divide(8, by: 0))
} catch {
    print("Không thể chia cho 0")
}
```

Error Handling giúp bên gọi biết thao tác có lỗi để xử lý. Đọc bài [Function](functions-parameters.md) và [Error Handling](error-handling.md) để hiểu từng từ khóa.

## Kiểm tra kiến thức

**let khác var như thế nào?**

let giữ binding không được gán lại; var cho phép thay đổi. Dùng let nếu không cần gán lại dữ liệu. Với class, let không ngăn thay đổi property var của object đang được tham chiếu.

**guard khác if?**

guard bắt buộc thoát scope khi điều kiện sai, giúp các câu lệnh phía sau chỉ chạy khi đã có dữ liệu hợp lệ. if dùng khi cần chọn nhánh xử lý.

**nil có giống 0 hay chuỗi rỗng không?**

Không. nil là không có giá trị; 0 và chuỗi rỗng đều là giá trị. Chỉ dùng ?? để thay thế khi quy tắc cho phép.

**Array, Set, Dictionary dùng khi nào?**

Array cho danh sách có thứ tự; Set cho phần tử duy nhất; Dictionary cho tra cứu theo key.

**Bài tập:** Khai báo tên, tuổi, điểm số. Tạo một mảng điểm, in từng điểm, tính tổng bằng hàm, và xử lý điểm nil bằng guard let.

[Tài liệu Swift – The Basics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics/)

**Bài trước:** [💻 Fundamentals](README.md)

**Bài tiếp theo:** [Operators, String, Tuple và Control Flow](operators-string-control-flow.md)
