# Function và tham số

Một function (hàm) gom các bước xử lý thành một đơn vị có input và output rõ ràng. Method là function được gắn với kiểu hoặc instance. Khi thiết kế hàm, trước tiên hãy nghĩ caller cần truyền gì, nhận gì và trường hợp nào có thể thất bại.

## 1. Parameter và argument label

```swift
func displayTitle(for name: String, isPremium: Bool = false) -> String {
    isPremium ? "\(name) (Premium)" : name
}
print(displayTitle(for: "Ocean")) // Ocean
print(displayTitle(for: "Ocean", isPremium: true)) // Ocean (Premium)
```

for là argument label (nhãn khi gọi), name là parameter name (tên dùng trong thân hàm), isPremium có default argument (giá trị tham số mặc định). Dùng dấu _ để không cần label. Lựa chọn tên giúp lời gọi tự diễn đạt ý định.

```swift
func total(_ counts: Int...) -> Int {
    counts.reduce(0, +)
}
print(total(1, 2, 3)) // 6
```

Variadic parameter (tham số nhận số lượng đối số linh hoạt) viết bằng ..., bên trong được xem như Array. Default/variadic dùng khi call site thật sự rõ ràng, không tạo quá nhiều cách gọi mơ hồ.

## 2. Return, tuple, Void và Never

```swift
func splitCounts(_ ids: [String], favorites: Set<String>)
    -> (total: Int, favorite: Int) {
    (ids.count, ids.filter { favorites.contains($0) }.count)
}
let result = splitCounts(["f1", "f2"], favorites: ["f2"])
print(result.total, result.favorite) // 2 1
```

Tuple (bộ giá trị gồm nhiều phần tử) có thể dùng để trả nhiều giá trị trong một hàm nhỏ. Nếu kết quả đi qua nhiều tầng hoặc cần thêm hành vi, tạo struct có tên rõ ràng. Void là kiểu (), biểu diễn không có giá trị hữu ích trả về; Never biểu diễn hàm không bao giờ trả về bình thường, ví dụ fatalError. Không dùng fatalError để báo lỗi người dùng có thể phục hồi.

## 3. inout và value semantics

```swift
func increment(_ count: inout Int) {
    count += 1
}

var favoriteCount = 1
increment(&favoriteCount)
print(favoriteCount) // 2
```

Mặc định parameter là binding không thể gán lại. Với value type, việc truyền vào hàm có ngữ nghĩa giá trị; compiler có thể tối ưu copying. inout cho phép đọc/sửa giá trị truyền vào và ghi kết quả trở lại. Dấu & cho caller thấy giá trị có thể đổi. Swift yêu cầu exclusive access (quyền truy cập độc quyền) trong thời gian sửa, không truyền cùng biến vào hai tham số inout của một lời gọi. Không so sánh inout đơn giản với truyền pointer C; nó có ngữ nghĩa copy-in/copy-out, compiler có thể tối ưu dùng vùng nhớ trực tiếp.

Nhiều trường hợp trả giá trị mới dễ test hơn thay đổi tham số tại chỗ:

```swift
func toggled(ids: Set<String>, id: String) -> Set<String> {
    var copy = ids
    if copy.contains(id) { copy.remove(id) } else { copy.insert(id) }
    return copy
}

let original: Set<String> = ["f1"]
let updated = toggled(ids: original, id: "f2")
print(original.contains("f2"), updated.contains("f2")) // false true
```

## 4. Function type, closure và higher-order function

```swift
import Foundation

func uppercase(_ text: String) -> String {
    text.uppercased()
}
let transform: (String) -> String = uppercase
print(transform("ocean")) // OCEAN

func format(_ name: String, using transform: (String) -> String) -> String {
    transform(name)
}
print(format("night") { $0.capitalized }) // Night (Foundation)
```

Function type mô tả input và output, do đó có thể truyền một hàm hoặc closure (khối code bắt giữ ngữ cảnh) như giá trị. Higher-order function (hàm bậc cao) nhận hoặc trả hàm, giúp tái sử dụng thao tác. Xem [Closure: Escaping và Non-escaping](clousure-escaping-va-non-escaping.md), [Collection và Algorithms](collections-algorithms.md).

## 5. Function overload, generic và throws

```swift
func formatID(_ id: Int) -> String { String(id) }
func formatID(_ id: String) -> String { id }
print(formatID(12), formatID("f1")) // 12 f1
```

Overload (nạp chồng hàm) dùng cùng tên nhưng signature khác nhau. Compiler chọn dựa trên kiểu đối số và ngữ cảnh. Override khác overload: override là subclass ghi đè hành vi inherited member. Khi behavior giống nhau trên nhiều kiểu, dùng generic thay cho hàng loạt overload (xem [Generics](generics-codable.md)). Nếu hàm có thể thất bại, khai báo throws; nếu đợi tác vụ bất đồng bộ, async, có thể kết hợp async throws. Chi tiết ở [Error Handling](error-handling.md) và [Async/Await](../multi-thread/async-await.md).

## Kiểm tra kiến thức

**Câu 1: Tại sao Swift dùng argument label?**

Để lời gọi dễ hiểu, chẳng hạn loadFace(withID: id) chỉ ra vai trò của tham số mà không phải đọc định nghĩa. Parameter name sử dụng nội bộ; dùng _ nếu label không thêm ý nghĩa (ví dụ print, toán học).

**Câu 2: inout có giống truyền class vào hàm không?**

Không. inout cho phép hàm sửa binding của caller theo quy tắc truy cập độc quyền, kể cả với struct. Truyền class thường sao chép reference; hàm có thể mutate object thông qua reference nhưng không gán lại biến của caller nếu không có inout.

**Câu 3: Khi nào trả tuple, khi nào tạo struct?**

Tuple hợp với kết quả cục bộ nhỏ, ví dụ (count, isEmpty). Struct hợp khi kết quả thể hiện model nghiệp vụ, cần init validation, conform protocol hoặc dùng chung giữa các tầng. Tránh tuple lớn không có nhãn vì khó bảo trì.

**Câu 4: Method overload khác override?**

Overload chọn chữ ký hàm khác nhau. Override thay implementation được kế thừa cho cùng member, ví dụ override viewDidLoad() ở subclass UIViewController. Không nhầm cách compiler phân giải overload với đa hình của class.

**Bài thực hành:** Viết hàm lọc mặt đồng hồ nhận tên và tùy chọn isPremium, thêm default argument. Viết hàm trả tuple count/favoriteCount và một hàm inout chỉnh biến đếm; thử truyền closure để format title.

[Tài liệu Swift – Functions](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/functions/)

**Bài trước:** [Operators, String, Tuple và Control Flow](operators-string-control-flow.md)

**Bài tiếp theo:** [Collections, Higher-order Functions và độ phức tạp](collections-algorithms.md)
