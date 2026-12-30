# Swift căn bản: kiểu dữ liệu, hàm và control flow

Swift là ngôn ngữ lập trình được sử dụng để phát triển ứng dụng trên các nền tảng của Apple. Trước khi xây dựng một màn hình, chúng ta cần biết cách khai báo dữ liệu, viết hàm và kiểm tra những trường hợp dữ liệu không hợp lệ. Trong bài này, hãy thử từng ví dụ nhỏ để hiểu cách Swift kiểm tra kiểu dữ liệu.

## Khai báo giá trị và kiểu

Swift là ngôn ngữ có kiểm tra kiểu dữ liệu (type-safe). Trước khi app chạy, Compiler (trình biên dịch) kiểm tra xem một hàm nhận và trả về đúng kiểu hay không.

- `let`: khai báo một giá trị không được gán lại.
- `var`: khai báo một biến có thể gán lại.

Swift có khả năng suy luận kiểu từ giá trị khởi tạo. Ví dụ, khi viết `let appName = "Watch Faces"`, trình biên dịch biết appName có kiểu String.

```swift
let appName = "Watch Faces" // String
var favoriteCount = 0      // Int
let price: Double = 2.99
favoriteCount += 1
```

Lưu ý: `let` không có nghĩa mọi đối tượng mà biến đang tham chiếu đều trở thành bất biến. Nếu biến giữ một tham chiếu đến Class, các thuộc tính khai báo `var` của đối tượng vẫn có thể thay đổi. Chúng ta sẽ xem kỹ vấn đề này trong bài Struct và Class.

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

Set yêu cầu Element: Hashable; Dictionary yêu cầu Key: Hashable. Xem [Collections](collections-algorithms.md) để hiểu độ phức tạp và các phép map/filter/reduce. Dùng stable ID (định danh ổn định) cho nghiệp vụ, không lưu hashValue làm identifier dài hạn.

## Optional và control flow

Optional (kiểu có thể chứa giá trị hoặc nil) biểu diễn có hoặc không có giá trị. Nếu ID không có trong Dictionary, kết quả là String? thay vì String. Không force unwrap (ép mở Optional, có thể crash nếu nil) nếu dữ liệu có thể thiếu.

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

Enum có associated value (giá trị đi kèm) rất phù hợp để biểu diễn trạng thái UI. Compiler yêu cầu switch xử lý các case cần thiết. Xem bài [Enum](enums.md) để phân biệt raw value, associated value và cách dùng trong ViewModel.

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

throws cho biết bên gọi cần xử lý khả năng lỗi. Optional hợp lý khi không có giá trị là tình huống bình thường; Error phù hợp khi bên gọi cần biết thao tác thất bại vì lý do gì. try? chuyển lỗi thành nil, chỉ dùng nếu không cần phân biệt nguyên nhân. Bài [Error Handling](error-handling.md) giải thích do-catch, throw, throws, try/try?/try! và xử lý lỗi API.

**Tự kiểm tra:** Nếu không có FaceID, app nên dừng điều hướng hay lấy default ID? Chọn cách biểu diễn và nêu lý do.

[Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)

## Đọc Swift theo dữ liệu và luồng thực thi

Trước khi viết một hàm, hãy xác định input (dữ liệu đầu vào), output (giá trị trả về) và trường hợp không hợp lệ. Ví dụ màn hình tìm Watch Faces nhận query từ TextField: chuỗi rỗng thì hiển thị danh sách gốc; chuỗi hợp lệ thì tìm kiếm; request lỗi thì hiển thị retry. Compiler kiểm tra kiểu dữ liệu, nhưng việc chuỗi rỗng có hợp lệ hay không thuộc business rule (quy tắc nghiệp vụ). Không dùng force unwrap để bỏ qua quy tắc đó.

`let` dành cho binding không được gán lại, `var` cho binding có thể thay đổi. Hãy mặc định chọn let rồi đổi thành var khi có lý do. Optional biểu diễn khả năng không có giá trị, không phải một chuỗi rỗng hay số 0. Khi dữ liệu bắt buộc bị thiếu, trả error; khi dữ liệu tùy chọn bị thiếu, xử lý fallback (phương án dự phòng) có ý nghĩa.

## Kiểm tra kiến thức

### 1. Struct có dùng let được không, hay chỉ dùng var?

Hoàn toàn dùng được let ở hai cấp: khai báo thuộc tính bên trong struct và biến chứa struct. Thuộc tính let được thiết lập lúc khởi tạo rồi không thể gán lại. Nếu `let face = Face(...)` thì cả thuộc tính var của face cũng không được sửa, bởi thay đổi thuộc tính là thay đổi giá trị của struct. Nếu `var face = Face(...)`, bạn sửa được thuộc tính var nhưng không sửa thuộc tính let. Dùng let cho ID ổn định của mặt đồng hồ, var cho tiêu đề hay trạng thái favorite.

### 2. guard và if khác nhau thế nào?

Cả hai kiểm tra điều kiện. if phù hợp khi có hai nhánh xử lý hoặc phạm vi kiểm tra ngắn. guard dùng cho điều kiện bắt buộc để tiếp tục: nhánh else phải thoát scope bằng return, throw, break hoặc tương đương; giá trị được unwrap còn dùng được ở phần sau. Ví dụ khi mở chi tiết, guard let face = selectedFace else { return } giúp phần render sau đó chỉ xử lý face hợp lệ. Không phải guard luôn nhanh hơn if; lựa chọn dựa trên ý nghĩa của control flow (luồng điều khiển).

### 3. Khi nào dùng Array, Set và Dictionary?

Array giữ thứ tự và cho phép trùng, hợp với danh sách mặt đồng hồ. Set chứa các phần tử Hashable duy nhất, hợp với tập favorite ID để kiểm tra membership. Dictionary ánh xạ key duy nhất tới value, hợp với cache (bộ nhớ đệm) theo ID. Không chọn Set để thay Array nếu thứ tự hiển thị là yêu cầu; cũng không dùng hashValue làm ID bền vững.

### 4. Optional nil có giống giá trị mặc định không?

Không. nil là không có giá trị; 0 là số 0, chuỗi rỗng là một String có giá trị. Nếu server trả count thiếu và app dùng count ?? 0 thì UI đã quyết định coi thiếu là 0. Chỉ làm vậy nếu quy ước cho phép; nếu count bắt buộc, báo decode/validation error để không hiển thị dữ liệu sai.

## Bài thực hành

Chạy các đoạn ví dụ trong Playground; thay đổi dữ liệu nil và kiểm tra nhánh xử lý.

**Bài trước:** [💻 Fundamentals](README.md)

**Bài tiếp theo:** [Operators, String, Tuple và Control Flow](operators-string-control-flow.md)
