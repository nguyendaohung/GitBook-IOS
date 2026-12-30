# Operators, String, Tuple và Control Flow

Operator (toán tử) là ký hiệu dùng để tính toán, so sánh hoặc kết hợp giá trị. Control flow (luồng điều khiển) quy định chương trình chạy lệnh nào tiếp theo, ví dụ if, switch và vòng lặp.

## 1. Các toán tử thường dùng

```swift
let a = 7
let b = 2

print(a + b) // 9
print(a - b) // 5
print(a * b) // 14
print(a / b) // 3
print(a % b) // 1
```

a và b là Int nên phép chia cho kết quả nguyên. Muốn 3.5, dùng Double(a) / Double(b). % là phần dư của phép chia.

```swift
let age = 20
let hasTicket = true

print(age >= 18) // true
print(age >= 18 && hasTicket) // true
print(!hasTicket) // false
```

== so sánh bằng, != so sánh khác, && là AND (và), || là OR (hoặc), ! đảo giá trị Bool. && và || đánh giá vế phải chỉ khi cần (short-circuit). Khác một số ngôn ngữ, Swift không tự coi số 1 là true.

Toán tử ba ngôi condition ? value1 : value2 chọn một trong hai giá trị:

```swift
let score = 8
let grade = score >= 5 ? "Đạt" : "Chưa đạt"
print(grade) // Đạt
```

Int overflow thông thường trap (dừng do lỗi runtime). Wrapping operators như &+ cho phép tràn theo modulo; chỉ dùng khi thuật toán yêu cầu, không dùng để che lỗi tính toán.

## 2. Range và Tuple

Range (khoảng giá trị) có hai dạng thường dùng:

```swift
print(Array(1...3)) // [1, 2, 3]
print(Array(1..<3)) // [1, 2]
```

... có cả điểm cuối, ..< không có điểm cuối. Array có count phần tử thì index hợp lệ thường từ 0 đến count - 1; dùng array.indices khi cần duyệt index.

Tuple (bộ giá trị) nhóm nhiều giá trị lại:

```swift
let student = (name: "An", age: 20)
print(student.name) // An
let (name, age) = student
print(name, age) // An 20
```

Tuple phù hợp khi cần kết quả ngắn gọn. Nếu dữ liệu lớn hơn và dùng lặp lại ở nhiều nơi, khai báo struct để có kiểu rõ ràng.

## 3. String và Character

```swift
let greeting = "Hello"
let name = "An"
let message = "\(greeting), \(name)!"
print(message) // Hello, An!

let letters = "Swift"
print(letters.count) // 5
print(letters.first as Any) // Optional("S")
```

String là chuỗi ký tự, Character là một ký tự theo Unicode. String interpolation (nội suy chuỗi) dùng \(...) để đưa giá trị vào String.

Swift không dùng Int trực tiếp làm index của String vì Character có thể gồm nhiều mã Unicode. Ví dụ emoji được mã hóa bằng nhiều byte nhưng có thể chỉ là một Character.

```swift
let text = "🌟Hi"
print(text.count) // 3
print(text.utf8.count) // 6
print(String(text.prefix(2))) // 🌟H
```

Dùng first, prefix hoặc String.Index để thao tác an toàn. Nếu lưu một Substring nhỏ lâu dài, chuyển thành String để tránh giữ storage chuỗi lớn không cần thiết.

```swift
import Foundation

let text = "  Hello  "
let trimmed = text.trimmingCharacters(in: .whitespacesAndNewlines)
print(trimmed) // Hello
```

Foundation cung cấp nhiều API xử lý Unicode, locale và định dạng. Không tự đổi mã định danh, mật khẩu hoặc token theo cách normalize tùy ý.

## 4. if, else và guard

```swift
let score = 7

if score >= 8 {
    print("Giỏi")
} else if score >= 5 {
    print("Đạt")
} else {
    print("Chưa đạt")
}
```

if chọn nhánh với điều kiện Bool. guard kiểm tra điều kiện cần để tiếp tục hàm:

```swift
func checkAge(_ age: Int) {
    guard age >= 0 else {
        print("Tuổi không hợp lệ")
        return
    }
    print(age)
}
checkAge(-1) // Tuổi không hợp lệ
```

Dùng guard nếu điều kiện sai thì không thể làm tiếp. Dùng if nếu muốn thực hiện các nhánh khác nhau.

## 5. switch và vòng lặp

```swift
let score = 8

switch score {
case 8...10:
    print("Giỏi")
case 5..<8:
    print("Đạt")
default:
    print("Khác")
}
```

switch có thể so khớp range, enum và pattern. Swift không tự chạy tiếp case sau, không cần break để kết thúc mỗi case như một số ngôn ngữ; chỉ dùng fallthrough có chủ đích.

```swift
for number in 1...5 {
    if number == 3 { continue }
    print(number)
}
// 1, 2, 4, 5
```

for-in duyệt Sequence; continue bỏ vòng hiện tại, break thoát vòng lặp. while kiểm tra điều kiện trước mỗi vòng; repeat-while chạy ít nhất một lần.

```swift
var count = 0
while count < 3 {
    count += 1
}
print(count) // 3
```

enumerated() trả cặp offset và phần tử; offset không phải luôn là index của collection gốc. Không dùng vòng lặp bận chờ để đợi một tác vụ bất đồng bộ.

## 6. Đọc thêm: số thập phân, Date và Locale

Int thích hợp cho số nguyên, Double cho số thực xấp xỉ. Khi cần phép tính thập phân chính xác theo quy ước, có thể dùng Decimal từ Foundation. Date biểu diễn một thời điểm; cách hiển thị phụ thuộc múi giờ và locale (quy ước ngôn ngữ/khu vực), nên dùng DateFormatter hoặc API format phù hợp. Đây là phần nâng cao hơn so với toán tử cơ bản.

## Kiểm tra kiến thức

**0...3 và 0..<3 khác nhau?**

0...3 chứa 0, 1, 2, 3; 0..<3 chứa 0, 1, 2. Với Array 3 phần tử, index 3 không hợp lệ.

**7 / 2 tại sao ra 3?**

Cả hai là Int nên Swift chia số nguyên. Ép kiểu sang Double trước khi chia để có 3.5.

**Tại sao String không truy cập bằng text[0]?**

Một Character có thể gồm nhiều mã Unicode, Swift dùng String.Index để xác định vị trí. Dùng first nếu cần ký tự đầu tiên an toàn.

**guard khác if?**

guard dùng cho điều kiện bắt buộc để tiếp tục, nhánh else phải thoát scope. if dùng khi cần xử lý các nhánh thông thường.

**Bài tập:** In các số chẵn từ 1 đến 10, tạo tuple tên/tuổi, nối một String với Int, viết switch phân loại điểm từ 0 đến 10.

[Tài liệu Swift – Basic Operators](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/basicoperators/), [Strings and Characters](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/stringsandcharacters/), [Control Flow](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/controlflow/)

**Bài trước:** [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md)

**Bài tiếp theo:** [Function và tham số](functions-parameters.md)
