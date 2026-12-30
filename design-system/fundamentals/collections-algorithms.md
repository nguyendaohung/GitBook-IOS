# Collections, Higher-order Functions và độ phức tạp

Collection (tập hợp dữ liệu) giúp chứa nhiều giá trị. Swift có ba kiểu thường dùng: Array, Set và Dictionary.

## 1. Array

```swift
var numbers = [10, 20, 30]
numbers.append(40)
print(numbers[0]) // 10
print(numbers.count) // 4
```

Array có thứ tự, có thể chứa phần tử trùng nhau. Index bắt đầu từ 0 với Array thông thường; numbers[0] là phần tử đầu. Truy cập index ngoài phạm vi sẽ trap. Có thể dùng numbers.first hoặc kiểm tra numbers.indices.contains(index).

## 2. Set

```swift
var numbers: Set<Int> = [1, 2, 2, 3]
print(numbers.count) // 3
print(numbers.contains(2)) // true
numbers.insert(4)
```

Set chỉ chứa giá trị duy nhất, không đảm bảo thứ tự hiển thị. Phù hợp khi cần kiểm tra có phần tử hoặc loại trùng, không cần thứ tự.

## 3. Dictionary

```swift
var scores = ["An": 8, "Bình": 9]
scores["An"] = 10
print(scores["An"] as Any) // Optional(10)
print(scores["Cường"] as Any) // nil
```

Dictionary lưu theo cặp key (khóa) và value (giá trị). Key duy nhất; gán lại key thì cập nhật value. Truy cập key chưa tồn tại trả nil.

| Collection | Thứ tự | Đặc điểm |
| --- | --- | --- |
| Array | Có | Cho phép trùng |
| Set | Không đảm bảo | Phần tử duy nhất |
| Dictionary | Không đảm bảo | Key duy nhất, tra cứu value theo key |

## 4. Equatable, Hashable, Comparable

Equatable là protocol cho phép so sánh bằng ==. Hashable hỗ trợ phép hash, được dùng cho Set.Element và Dictionary.Key. Nếu hai giá trị bằng nhau, hash phải nhất quán; hai giá trị có cùng hash chưa chắc bằng nhau.

```swift
struct Point: Hashable {
    let x: Int
    let y: Int
}

let points: Set<Point> = [
    Point(x: 1, y: 2),
    Point(x: 1, y: 2),
    Point(x: 2, y: 3)
]
print(points.count) // 2
```

Swift có thể tổng hợp equality và hashing khi các stored properties phù hợp. Không dùng hashValue làm ID lâu dài vì có thể thay đổi giữa những lần chạy. Identifiable cung cấp ID nhưng không tự định nghĩa lại equality; nếu cần loại trùng theo ID, phải kiểm tra ID hoặc thiết kế equality/hash phù hợp.

Comparable bổ sung thứ tự so sánh, dùng sorted() cho các kiểu như Int. Nếu thứ tự theo tiêu chí riêng, dùng sorted(by:).

## 5. map, filter, compactMap, flatMap và reduce

Higher-order function (hàm bậc cao) nhận closure như tham số. Các phép sau thường dùng khi xử lý Array.

```swift
let numbers = [1, 2, 3, 4]

let doubled = numbers.map { $0 * 2 }
print(doubled) // [2, 4, 6, 8]

let even = numbers.filter { $0 % 2 == 0 }
print(even) // [2, 4]

let total = numbers.reduce(0) { sum, number in
    sum + number
}
print(total) // 10
```

map biến đổi từng phần tử, số phần tử đầu ra bằng số phần tử đầu vào. filter giữ lại phần tử thỏa điều kiện. reduce đi qua các giá trị và tích lũy thành một kết quả; số 0 là giá trị khởi tạo.

```swift
let strings = ["1", "abc", "3"]
let numbers = strings.compactMap { Int($0) }
print(numbers) // [1, 3]

let nested = [[1, 2], [3, 4]]
let flat = nested.flatMap { $0 }
print(flat) // [1, 2, 3, 4]
```

compactMap biến đổi phần tử, đồng thời bỏ kết quả nil. flatMap ở đây làm phẳng một cấp các sequence con. Nếu cần biết phần tử nào chuyển đổi thất bại, không dùng compactMap làm mất thông tin lỗi.

```swift
var numbers = [3, 1, 2]
let sorted = numbers.sorted()
print(sorted) // [1, 2, 3]
print(numbers) // [3, 1, 2]

numbers.sort()
print(numbers) // [1, 2, 3]
```

sorted() trả Array mới, sort() sửa tại chỗ. first(where:) hoặc contains(where:) có thể dừng sớm; nếu chỉ cần phần tử đầu, không cần filter toàn bộ rồi first. reduce(into:) hữu ích khi tích lũy collection bằng mutation, xem thêm sau khi hiểu reduce thông thường.

## 6. Độ phức tạp Big-O và loại trùng

Big-O mô tả chi phí thuật toán tăng theo số lượng phần tử, không phải thời gian cụ thể.

| Thao tác | Độ phức tạp thường gặp |
| --- | --- |
| Array đọc index hợp lệ | O(1) |
| Array contains | O(n) trường hợp xấu |
| Array append | O(1) trung bình theo nhiều lần append (amortized) |
| Array insert/remove ở đầu hoặc giữa | O(n) |
| Set contains, Dictionary lookup | O(1) kỳ vọng với hash tốt, xấu nhất O(n) |
| Sắp xếp bằng sorted | O(n log n) |

Ví dụ loại trùng và giữ thứ tự:

```swift
let numbers = [3, 1, 3, 2, 1]
var seen = Set<Int>()
let unique = numbers.filter { seen.insert($0).inserted }
print(unique) // [3, 1, 2]
```

insert trả thông tin inserted: true nếu phần tử chưa có. Ta duyệt một lần và chỉ giữ lần xuất hiện đầu. Với hash tốt, thời gian kỳ vọng O(n), bộ nhớ thêm O(n). Array(Set(numbers)) loại trùng nhưng không giữ thứ tự xuất hiện.

## 7. Đọc thêm: lazy sequence

```swift
let firstThree = Array((1...100_000).lazy
    .filter { $0.isMultiple(of: 2) }.prefix(3))
print(firstThree) // [2, 4, 6]
```

lazy trì hoãn việc biến đổi đến khi duyệt. Ví dụ chỉ cần ba số chẵn đầu, không cần tạo danh sách mọi số chẵn. Không phải lúc nào lazy cũng nhanh hơn; nếu duyệt nhiều lần, một số phép tính có thể lặp lại. Collection chuẩn Swift có value semantics; tìm hiểu sâu về [Copy-on-Write](copy-on-write.md).

## Kiểm tra kiến thức

**Khi nào dùng Array, Set, Dictionary?**

Array cho danh sách có thứ tự. Set cho kiểm tra thành viên và uniqueness (tính duy nhất). Dictionary cho tra cứu theo key. Không chuyển Array thành Set nếu thứ tự là yêu cầu.

**map, filter, compactMap, flatMap khác nhau?**

map biến đổi, filter lọc, compactMap biến đổi rồi bỏ nil, flatMap ở Collection làm phẳng các sequence con. reduce tích lũy nhiều phần tử thành kết quả.

**Tại sao Set thường tìm phần tử nhanh hơn Array?**

Array phải duyệt lần lượt nếu không biết index. Set dùng hash để tìm vị trí dự kiến, nhưng cần thêm bộ nhớ và chi phí hash. Với Array nhỏ chỉ tìm một lần, chưa chắc xây Set có lợi.

**Hashable có đảm bảo hash là ID duy nhất không?**

Không. Có thể collision, và hashValue không ổn định giữa mọi lần chạy. Hashable yêu cầu hash nhất quán với equality; identity nghiệp vụ cần ID rõ ràng.

**Bài tập:** Cho mảng [1, 2, 3, 2, 4]. Tính tổng, lọc chẵn, nhân đôi, loại trùng giữ thứ tự và sắp xếp giảm dần.

[Tài liệu Swift – Collection Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/collectiontypes/)

**Bài trước:** [Function và tham số](functions-parameters.md)

**Bài tiếp theo:** [Enum (Enumeration)](enums.md)
