# Collections, Higher-order Functions và độ phức tạp

Nếu app có 10.000 mặt đồng hồ, thường phải tìm sản phẩm theo ID, loại những phần tử trùng, lọc nhóm premium và sắp xếp danh sách. Chọn đúng collection (tập hợp dữ liệu) và thuật toán giúp giảm thời gian xử lý.

## 1. Array, Set, Dictionary

| Collection | Đặc điểm | Tình huống |
| --- | --- | --- |
| Array | Có thứ tự, phần tử cho phép trùng | Danh sách mặt đồng hồ |
| Set | Phần tử duy nhất, không có thứ tự hiển thị cố định | ID yêu thích |
| Dictionary | Key duy nhất và ánh xạ tới value | Sản phẩm theo ID, cache |

```swift
let orderedIDs = ["f1", "f2", "f1"]
let favoriteIDs: Set<String> = ["f1", "f3"]
var titles: [String: String] = ["f1": "Ocean"]
titles["f2"] = "Night"

print(orderedIDs.count) // 3
print(favoriteIDs.contains("f1")) // true
print(titles["f2"] as Any) // Optional("Night")
```

Array index ngoài phạm vi gây trap. Khi dữ liệu đến từ UI, không giả định indexPath cũ vẫn hợp lệ sau khi danh sách đổi; ổn định theo ID. Set và Dictionary dùng Hashable để tìm giá trị/key, không dựa vào thứ tự iteration để render UI.

## 2. Equatable, Hashable, Comparable và Identifiable

Equatable (giao thức so sánh bằng nhau) hỗ trợ ==. Hashable bổ sung quy tắc hash để làm key của Dictionary hoặc phần tử Set. Nếu a == b thì hash của a và b phải nhất quán trong cùng một lần thực thi; hash trùng không có nghĩa hai giá trị bằng nhau. Không dùng hashValue làm persistent ID vì kết quả có thể thay đổi giữa các process.

```swift
struct Face: Identifiable, Hashable {
    let id: String
    let title: String
}

let faces = [
    Face(id: "f1", title: "Ocean"),
    Face(id: "f1", title: "Ocean updated")
]

print(Set(faces).count) // 2: equality tổng hợp xét cả id và title
```

Identifiable cung cấp ID để nhận biết cùng một thực thể theo nghiệp vụ. Nó không tự thay đổi equality của Hashable; hai snapshot cùng id nhưng title khác vẫn có thể không bằng nhau. Muốn loại trùng theo id, kiểm tra key id hoặc xác định riêng quy tắc equality/hash nhất quán. Không mutate class key làm thay đổi hash khi còn nằm trong Set/Dictionary.

Comparable bổ sung thứ tự với toán tử <. Dùng sorted(by:) nếu thứ tự hiển thị theo quy ước riêng, chẳng hạn tên theo locale, không ép mọi model có một thứ tự tự nhiên.

## 3. map, compactMap, flatMap, filter, reduce, sorted

Dùng nhóm higher-order functions (hàm nhận closure) để diễn tả thao tác biến đổi dữ liệu.

```swift
struct Product {
    let id: String
    let title: String
    let isPremium: Bool
}
let products = [
    Product(id: "f1", title: "Ocean", isPremium: false),
    Product(id: "f2", title: "Night", isPremium: true),
    Product(id: "f3", title: "Sport", isPremium: true)
]

// map: mỗi input thành một output
let titles = products.map { $0.title } // Ocean, Night, Sport

// filter: chỉ giữ phần tử đạt điều kiện
let premium = products.filter { $0.isPremium }

// compactMap: biến đổi và bỏ kết quả nil
let rawIDs = ["1", "x", "3"]
let numericIDs = rawIDs.compactMap { Int($0) } // [1, 3]

// flatMap: làm phẳng một cấp các collection con
let grouped = [["f1", "f2"], ["f3"]]
let allIDs = grouped.flatMap { $0 } // ["f1", "f2", "f3"]

// reduce: tích lũy kết quả
let premiumCount = products.reduce(0) { count, product in
    count + (product.isPremium ? 1 : 0)
}

// sorted: tạo Array đã sắp xếp
let byTitle = products.sorted { $0.title < $1.title }
```

sorted không sửa Array gốc; sort() sửa tại chỗ với var. reduce(into:) tiện khi tích lũy collection bằng mutation để tránh các bản sao trung gian không cần thiết. map không phải để thực hiện side effect (tác động phụ) như lưu DB; dùng vòng for khi cần kiểm soát break/continue hay error rõ ràng.

first(where:), contains(where:), allSatisfy và prefix có thể dừng sớm. Nếu chỉ cần tìm phần tử đầu tiên phù hợp, không filter toàn bộ rồi first.

## 4. Độ phức tạp Big-O và ví dụ loại trùng

Big-O mô tả tốc độ tăng chi phí theo kích thước dữ liệu, không phải số mili giây cố định.

| Thao tác thường gặp | Độ phức tạp |
| --- | --- |
| Array truy cập index hợp lệ | O(1) |
| Array contains/first tìm tuần tự | O(n) trường hợp xấu |
| Array append | Thường amortized O(1), có lúc cần cấp phát/copy |
| Array insert/remove đầu hoặc giữa | O(n) do dời phần tử |
| Set contains, Dictionary lookup | O(1) kỳ vọng với hash tốt; trường hợp xấu O(n) |
| sort/sorted theo so sánh | O(n log n) theo tài liệu Swift |

Chi phí hash/so sánh của key, Copy-on-Write và allocation (cấp phát) có thể ảnh hưởng thời gian thực tế. Xem [Performance của Struct và Class](struct-performance.md) và [Copy-on-Write](copy-on-write.md).

```swift
let ids = ["f1", "f2", "f1", "f3", "f2"]

var seen = Set<String>()
let uniqueInOrder = ids.filter { seen.insert($0).inserted }
print(uniqueInOrder) // ["f1", "f2", "f3"]
```

Duyệt một lượt và ghi Set các ID đã thấy. Với hash tốt, tổng thời gian kỳ vọng O(n), bộ nhớ thêm O(n) trong trường hợp mọi ID khác nhau. Array(Set(ids)) cũng loại trùng nhưng không giữ thứ tự xuất hiện.

## 5. Lazy sequences và xử lý dữ liệu lớn

```swift
let numbers = 1...100_000
let firstThree = Array(numbers.lazy.filter { $0.isMultiple(of: 2) }.prefix(3))
print(firstThree) // [2, 4, 6]
```

lazy sequence trì hoãn biến đổi cho đến khi duyệt phần tử, giúp tránh tạo array trung gian trong một số pipeline. Không phải mọi lazy pipeline đều nhanh hơn; phần tử có thể được tính lại mỗi lượt duyệt. Closure nên có behavior rõ ràng, không phụ thuộc side effect. Đo trên thiết bị với dữ liệu đại diện trước khi tối ưu.

Nếu dữ liệu lớn từ backend, kết hợp pagination (phân trang), stable ID và hủy request cũ; không tải 10.000 ảnh vào memory chỉ vì dùng lazy. RxSwift có operators cùng tên nhưng hoạt động trên stream theo thời gian; xem [Higher-order Functions trong RxSwift](../rxswift-+-mvvm-+-clean-architure/higher-order-functions.md).

## Kiểm tra kiến thức

**Câu 1: Khi nào dùng Set thay Array?**

Khi ưu tiên kiểm tra thành viên và không cần thứ tự, ví dụ danh sách ID đã yêu thích. Nếu cần hiển thị theo thứ tự người dùng thêm, dùng Array với Set hỗ trợ tra cứu hoặc cấu trúc phù hợp khác. Set không tự giữ thứ tự insertion theo quy ước API.

**Câu 2: map, compactMap và flatMap khác nhau?**

map biến đổi mỗi phần tử, compactMap bỏ kết quả nil, flatMap với closure trả Sequence làm phẳng các collection con. Nếu parse chuỗi sang Int? và cần giữ lỗi từng phần tử, compactMap không phù hợp vì nó bỏ kết quả nil; hãy trả Result hoặc lưu trạng thái riêng.

**Câu 3: Hashable có nghĩa ID duy nhất không?**

Không. Hash collision (hai giá trị có cùng hash) hợp lệ. Set/Dictionary dùng thêm equality để phân biệt; hai giá trị bằng nhau phải hash nhất quán. Business identity dùng id server hoặc id lưu bền, không phải hashValue.

**Câu 4: Tại sao contains của Set thường nhanh hơn Array?**

Array có thể phải kiểm tra từng phần tử, O(n) trường hợp xấu. Set dựa trên hash, lookup kỳ vọng O(1) với hash phù hợp, nhưng tốn bộ nhớ và chi phí xây dựng Set. Nếu chỉ tìm một lần trong Array rất nhỏ, chưa chắc chuyển sang Set có lợi.

**Bài thực hành:** Tạo 1.000 model, chọn premium, sắp xếp theo title, loại trùng theo id giữ thứ tự. Dùng Dictionary(grouping:by:) để chia nhóm; so sánh kết quả với vòng for, đo bằng Instruments khi có nhu cầu performance.

[Tài liệu Swift – Collection Types](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/collectiontypes/)

**Bài trước:** [Function và tham số](functions-parameters.md)

**Bài tiếp theo:** [Enum (Enumeration)](enums.md)
