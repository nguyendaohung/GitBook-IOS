# Operators, String, Tuple và Control Flow

Bài [Swift căn bản](swift-basics.md) giới thiệu let, var, if và guard. Bài này bổ sung những cú pháp thường gặp khi xử lý dữ liệu và thuật toán trong một ứng dụng iOS.

## 1. Operator và Range

Operator (toán tử) biểu diễn thao tác tính toán hoặc so sánh. Các toán tử thường dùng:

| Nhóm | Ví dụ |
| --- | --- |
| Số học | +, -, *, /, % |
| Gán/cập nhật | =, +=, -= |
| So sánh | ==, !=, <, <=, >, >= |
| Logic | !, &&, \|\| |
| Range | 0..<3, 0...3 |
| Nil coalescing | value ?? fallback |
| Điều kiện | condition ? a : b |

&& và || short-circuit (đánh giá ngắn mạch): vế phải chỉ chạy nếu cần. Swift Int không tự ép thành Bool; if đòi điều kiện Bool. Chia Int lấy phần nguyên (7 / 2 là 3), muốn 3.5 cần Double. Int overflow thông thường trap; các wrapping operators như &+ cho phép tràn theo modulo của kiểu, chỉ dùng khi thuật toán thật sự cần. Không dùng chúng để che lỗi tính toán.

```swift
let total = 4
let selected = 2
let hasSelection = selected >= 0 && selected < total

let closed = Array(0...3) // [0, 1, 2, 3]
let halfOpen = Array(0..<3) // [0, 1, 2]
print(hasSelection)
```

Range (khoảng giá trị) nửa mở thường hợp với chỉ số từ 0 đến count không gồm count. Với collection không có index dạng Int, dùng indices thay vì giả định 0..<count là index hợp lệ.

## 2. Tuple và String

```swift
let faceInfo = (id: "f1", title: "Ocean", isPremium: true)
print(faceInfo.title)
let (id, title, _) = faceInfo
print(id, title)
```

Tuple hợp với dữ liệu nhóm tạm thời; khi cần identity, conformance hoặc invariant rõ ràng, tạo struct.

String trong Swift xử lý Unicode; Character có thể gồm nhiều Unicode scalar (đơn vị mã Unicode). Ví dụ một emoji kết hợp có thể là một Character nhưng nhiều UTF-8 bytes. Không dùng Int trực tiếp làm String.Index.

```swift
let name = "🌊Ocean"
print(name.count)        // 6 Character
print(name.utf8.count)   // 9 byte UTF-8
let second = name.index(after: name.startIndex)
print(name[second])      // O
let preview = String(name.prefix(3)) // "🌊Oc"
```

Việc index theo offset có thể tốn thời gian duyệt, không giả định O(1) cho String. Với string rỗng, không gọi index(after:) từ endIndex; prefix hoặc first là lựa chọn an toàn. Substring có thể giữ storage của String gốc; khi lưu một đoạn nhỏ lâu dài, chuyển sang String.

```swift
import Foundation

let query = " ocean "
let normalized = query.trimmingCharacters(in: .whitespacesAndNewlines)
print("Ocean Wave".localizedCaseInsensitiveContains(normalized)) // true
```

Với tìm kiếm hiển thị cho người dùng, cân nhắc locale và Unicode thay vì tự so sánh byte. Không dùng cách chuẩn hóa tùy ý cho token/mật khẩu/identifier.

## 3. Vòng lặp và pattern matching

```swift
let names = ["Ocean", "", "Night"]
for (index, name) in names.enumerated() {
    guard !name.isEmpty else { continue }
    print(index, name)
}
```

for-in duyệt Sequence; enumerated trả offset đếm từ 0, không luôn tương đương index thật của collection. while kiểm tra điều kiện trước mỗi vòng; repeat-while chạy ít nhất một lần. break thoát vòng lặp/switch; continue bỏ phần còn lại của vòng hiện tại. Không dùng vòng lặp đồng bộ chờ request (busy wait) vì sẽ chặn thread.

```swift
let status = 404
switch status {
case 200..<300:
    print("Success")
case 401, 403:
    print("Authentication/authorization")
case 404:
    print("Not found")
case let value where (500...599).contains(value):
    print("Server error \(value)")
default:
    print("Other")
}
```

Swift switch có pattern matching, range, where condition. Không tự fallthrough (rơi xuống case kế tiếp); mỗi case cần xử lý rõ ràng, switch exhaustive. fallthrough chủ động hiếm khi cần; không kiểm tra lại điều kiện case tiếp theo. Với enum tự định nghĩa, ưu tiên liệt kê các case thay cho default nếu có thể. Xem [Enum](enums.md).

## 4. Number, Date, Locale và dữ liệu hiển thị

Dùng Int cho số đếm, Double cho tọa độ hoặc phép tính xấp xỉ. Với tiền tệ thực tế, không cộng giá Float/Double để quyết định số tiền chính xác; dùng Decimal hay integer minor units theo quy ước backend/StoreKit, cùng quy tắc làm tròn.

```swift
import Foundation
let amount = Decimal(199) / Decimal(100)
let formatter = NumberFormatter()
formatter.numberStyle = .currency
formatter.locale = Locale(identifier: "en_US")
print(formatter.string(from: amount as NSDecimalNumber) ?? "—")
// $1.99
```

Date là một timestamp (mốc thời gian tuyệt đối); format hiển thị phụ thuộc timezone/locale. Không lưu Date dạng chuỗi hiển thị không có timezone để tính toán server. Với API dùng ISO 8601, chọn decoder date strategy đúng contract (xem [Codable](generics-codable.md)).

## Kiểm tra kiến thức

**Câu 1: 0...count và 0..<count khác nhau thế nào?**

0...count gồm cả count, nên nếu dùng để truy cập Array sẽ ra ngoài phạm vi ở phần tử cuối (Array rỗng cũng có thể tạo range 0...0 nhưng không có phần tử). 0..<count không gồm count. Dùng array.indices để diễn đạt mục đích an toàn hơn.

**Câu 2: Tại sao không thể dùng text[0] cho String?**

Unicode Character có độ dài mã hóa khác nhau. Swift dùng String.Index để biểu diễn vị trí hợp lệ. Nếu chỉ cần ký tự đầu, text.first trả Optional<Character> thay vì tự tính index.

**Câu 3: switch khác chuỗi if-else ra sao?**

switch phù hợp với tập trường hợp, pattern matching và kiểm tra exhaustive. if phù hợp với điều kiện phức tạp hoặc không xuất phát từ một giá trị chung. Swift không tự chạy case tiếp theo như switch của C; chỉ dùng fallthrough khi chủ đích.

**Câu 4: Tại sao Double không phù hợp cho mọi phép tính tiền?**

Double là số dấu chấm động nhị phân, nhiều số thập phân không biểu diễn chính xác. Sai số tích lũy có thể ảnh hưởng tổng tiền. Chọn Decimal hoặc minor units theo quy ước, vẫn phải có quy tắc làm tròn, tiền tệ và xác minh ở server/StoreKit khi phù hợp.

**Bài thực hành:** Tạo một danh sách title chứa tiếng Việt và emoji, lọc title rỗng, lấy preview bằng prefix, format price với locale. Dùng switch xử lý HTTP code mà không truy cập index sai.

[Tài liệu Swift – Basic Operators](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/basicoperators/), [Strings and Characters](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/stringsandcharacters/), [Control Flow](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/controlflow/)

**Bài trước:** [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md)

**Bài tiếp theo:** [Function và tham số](functions-parameters.md)
