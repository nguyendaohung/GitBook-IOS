# Function và tham số

Function (hàm) là một khối lệnh có tên, có thể nhận dữ liệu đầu vào và trả kết quả. Hàm giúp tránh phải viết lặp lại cùng một phép xử lý.

## 1. Khai báo một hàm

```swift
func add(a: Int, b: Int) -> Int {
    return a + b
}

let result = add(a: 2, b: 3)
print(result) // 5
```

func khai báo hàm; a và b là parameter (tham số), giá trị 2 và 3 khi gọi là argument (đối số); -> Int là kiểu trả về. Hàm chỉ có một biểu thức có thể bỏ return nếu Swift cho phép.

Hàm không trả kết quả có kiểu Void (()). Never biểu thị hàm không bao giờ quay về bình thường, ví dụ fatalError. Không dùng fatalError để xử lý lỗi có thể phục hồi.

## 2. Argument label và tham số mặc định

```swift
func greet(to name: String = "Guest") {
    print("Hello \(name)")
}

greet(to: "An") // Hello An
greet() // Hello Guest
```

to là argument label (nhãn tại nơi gọi), name là tên tham số dùng trong thân hàm. Dùng dấu _ nếu không muốn viết nhãn:

```swift
func multiply(_ a: Int, _ b: Int) -> Int {
    a * b
}
print(multiply(2, 3)) // 6
```

Variadic parameter (tham số nhận số lượng đối số thay đổi) dùng dấu ...:

```swift
func sum(_ numbers: Int...) -> Int {
    numbers.reduce(0, +)
}
print(sum(1, 2, 3)) // 6
```

Trong thân hàm numbers là Array<Int>.

## 3. Trả nhiều giá trị bằng tuple

```swift
func minMax(_ a: Int, _ b: Int) -> (minimum: Int, maximum: Int) {
    (min(a, b), max(a, b))
}

let result = minMax(3, 7)
print(result.minimum, result.maximum) // 3 7
```

Tuple (bộ giá trị) nhóm một số giá trị, có thể đặt tên từng phần tử. Nếu kiểu kết quả sẽ dùng ở nhiều nơi và có quy tắc riêng, dùng struct để dễ đọc hơn.

## 4. inout (tham số cho phép sửa giá trị bên gọi)

```swift
func increment(_ number: inout Int) {
    number += 1
}

var count = 5
increment(&count)
print(count) // 6
```

Parameter bình thường không thể được gán lại trong hàm. inout cho phép sửa giá trị biến của caller, nơi gọi phải có dấu & để thể hiện việc sửa đó. Không dùng let cho đối số inout.

Swift yêu cầu truy cập độc quyền trong suốt thời gian inout được sử dụng; không truyền cùng biến vào hai tham số inout của một lời gọi. inout có ngữ nghĩa copy-in/copy-out và compiler có thể tối ưu vùng lưu trữ. Nó không đơn giản là con trỏ C.

## 5. Function type và closure

```swift
func double(_ value: Int) -> Int {
    value * 2
}

let operation: (Int) -> Int = double
print(operation(4)) // 8
```

Kiểu (Int) -> Int mô tả một hàm nhận Int và trả Int. Hàm có thể được truyền như một giá trị.

```swift
func calculate(_ number: Int, using operation: (Int) -> Int) -> Int {
    operation(number)
}

let result = calculate(3) { value in
    value * value
}
print(result) // 9
```

Khối trong dấu {} là closure (khối code được sử dụng như một giá trị). Hàm nhận closure như tham số gọi là higher-order function (hàm bậc cao). Xem [Closure](clousure-escaping-va-non-escaping.md).

## 6. Overload, generic và throws

```swift
func describe(_ value: Int) -> String { "Số: \(value)" }
func describe(_ value: String) -> String { "Chữ: \(value)" }

print(describe(5)) // Số: 5
print(describe("Swift")) // Chữ: Swift
```

Overload (nạp chồng hàm) dùng cùng tên với chữ ký hàm khác nhau, compiler chọn dựa trên kiểu và ngữ cảnh. Override là lớp con ghi đè member được kế thừa. Nếu phép xử lý giống nhau với nhiều kiểu, generic thường phù hợp. Xem [Generics](generics-codable.md). Hàm có thể ném lỗi khai báo throws; hàm bất đồng bộ khai báo async. Hai khái niệm học riêng ở [Error Handling](error-handling.md) và [Async/Await](../multi-thread/async-await.md).

## Kiểm tra kiến thức

**Parameter khác argument thế nào?**

Parameter nằm trong định nghĩa hàm; argument là giá trị truyền lúc gọi. Trong add(a:b:) có hai parameter a, b; khi gọi add(a: 2, b: 3), argument là 2 và 3.

**inout khác truyền class vào hàm?**

inout có thể sửa giá trị biến của caller theo quy tắc truy cập độc quyền. Truyền class bình thường sao chép tham chiếu; sửa property var của object thì bên ngoài có thể nhìn thấy nhưng không thể gán lại biến của caller nếu không dùng inout.

**Overload và override khác nhau?**

Overload là nhiều hàm cùng tên với chữ ký khác. Override là subclass thay phần triển khai của member đã có trong superclass.

**Bài tập:** Viết hàm tính diện tích hình chữ nhật, một hàm có tham số mặc định, một hàm nhận inout Int để tăng giá trị và một hàm nhận closure để tính bình phương.

[Tài liệu Swift – Functions](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/functions/)

**Bài trước:** [Operators, String, Tuple và Control Flow](operators-string-control-flow.md)

**Bài tiếp theo:** [Collections, Higher-order Functions và độ phức tạp](collections-algorithms.md)
