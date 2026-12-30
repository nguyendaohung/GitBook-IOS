# Swift căn bản: kiểu dữ liệu, hàm và control flow

Trước khi thiết kế model, chúng ta cần đọc được code Swift, hiểu vì sao compiler yêu cầu kiểu dữ liệu rõ ràng và cách điều khiển chương trình khi dữ liệu thiếu.

## Khai báo giá trị và kiểu

Swift là ngôn ngữ type-safe. Compiler giúp kiểm tra một function nhận đúng kiểu dữ liệu trước khi app chạy. let là binding không thể được gán lại; var được phép gán lại. Swift thường suy luận type từ giá trị khởi tạo.

```swift
let appName = "Watch Faces" // String
var favoriteCount = 0      // Int
let price: Double = 2.99
favoriteCount += 1
```

let không luôn có nghĩa object bên trong bất biến: nếu giữ một class reference, các var property của instance vẫn có thể thay đổi. Bài sau giải thích rõ value/reference semantics.

## Collection: Array, Set và Dictionary

| Kiểu | Đặc điểm | Ví dụ |
| --- | --- | --- |
| Array | Có thứ tự, cho phép phần tử trùng | Danh sách mặt đồng hồ |
| Set | Các phần tử duy nhất, không dựa vào thứ tự | Tập ID đã yêu thích |
| Dictionary | Key duy nhất ánh xạ tới value | Cache theo FaceID |

```swift
let faceIDs = ["f1", "f2", "f1"]
var seen = Set<String>()
let uniqueIDs = faceIDs.filter { seen.insert($0).inserted }
// ["f1", "f2"], giữ thứ tự xuất hiện lần đầu
let namesByID = ["f1": "Ocean", "f2": "Night"]
```

Set và Dictionary yêu cầu các kiểu key phù hợp Hashable; dùng stable ID cho nghiệp vụ, không lưu hashValue làm identifier dài hạn.

## Optional và control flow

Optional biểu diễn có hoặc không có giá trị. Nếu ID không có trong Dictionary, kết quả là String? thay vì String. Không force unwrap nếu dữ liệu có thể thiếu.

```swift
func title(for id: String, names: [String: String]) -> String {
    guard let name = names[id] else {
        return "Unknown" // thoát sớm khi không có dữ liệu
    }
    return name // name có scope ở phần còn lại của hàm
}

if let title = namesByID["f1"] {
    print(title) // Ocean
}
```

guard kiểm tra điều kiện bắt buộc và thoát khỏi scope hiện tại nếu sai (return/throw/break/continue phù hợp). if thích hợp khi muốn thực hiện các nhánh khác nhau nhưng không nhất thiết thoát hàm. if let chỉ mở Optional trong nhánh thành công; guard let cho phép dùng giá trị ở phần còn lại của scope.

```swift
enum LoadState {
    case idle, loading, content([String]), failed(String)
}

func message(_ state: LoadState) -> String {
    switch state {
    case .idle: return "Ready"
    case .loading: return "Loading"
    case .content(let ids): return "Loaded: " + String(ids.count)
    case .failed(let reason): return reason
    }
}
```

Enum có associated value rất phù hợp để biểu diễn trạng thái UI. Compiler yêu cầu switch xử lý các case cần thiết.

## Function và error handling

```swift
enum SaveError: Error { case missingID }

func normalizedID(_ raw: String?) throws -> String {
    guard let raw, !raw.isEmpty else { throw SaveError.missingID }
    return raw
}

do {
    let id = try normalizedID("f1")
    print(id)
} catch {
    print("Không thể lưu")
}
```

throws cho biết caller cần xử lý khả năng lỗi. Optional hợp lý khi không có giá trị là tình huống bình thường; Error phù hợp khi caller cần biết thao tác thất bại vì lý do gì. try? chuyển lỗi thành nil, chỉ dùng nếu không cần phân biệt nguyên nhân.

**Tự kiểm tra:** Nếu không có FaceID, app nên dừng điều hướng hay lấy default ID? Chọn cách biểu diễn và nêu lý do.

[Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)

## Bài thực hành

Chạy các đoạn ví dụ trong Playground; thay đổi dữ liệu nil và kiểm tra nhánh xử lý.

**Bài trước:** [Swift Standard Library, Foundation và UIKit](uikit-vs-foundation.md)

**Bài tiếp theo:** [Struct và Class: Value Type hay Reference Type?](struct-vs-class.md)
