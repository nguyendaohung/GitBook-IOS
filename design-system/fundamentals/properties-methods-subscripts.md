# Properties, Methods và Subscript

Sau khi biết Struct và Class, ta cần hiểu cách chúng quản lý dữ liệu. Không phải thuộc tính nào cũng cần lưu trong memory; nhiều giá trị có thể được tính trực tiếp từ dữ liệu gốc.

## 1. Stored Property và Computed Property

```swift
struct WatchFacePrice {
    let currency = "USD"         // stored constant
    var basePrice: Double        // stored variable
    var discount: Double

    var finalPrice: Double {      // computed property
        basePrice * (1 - discount)
    }
}

var price = WatchFacePrice(basePrice: 10, discount: 0.2)
print(price.finalPrice) // 8.0
price.discount = 0.5
print(price.finalPrice) // 5.0
```

Stored property (thuộc tính lưu trữ) giữ giá trị. Computed property (thuộc tính tính toán) trả giá trị dựa trên các thuộc tính khác; ở ví dụ này không cần lưu finalPrice riêng và không lo đồng bộ khi discount thay đổi. Computed property có thể có getter và setter:

```swift
struct Progress {
    private(set) var fraction = 0.0

    var percent: Double {
        get { fraction * 100 }
        set { fraction = min(max(newValue / 100, 0), 1) }
    }
}

var progress = Progress()
progress.percent = 75
print(progress.fraction) // 0.75
```

newValue là giá trị được truyền khi gán vào setter (hàm ghi). get có thể bỏ từ khóa get nếu property chỉ đọc. Ví dụ giá và progress dùng Double để minh họa, không dùng Double cho tính tiền chính xác trong hệ thống thanh toán; cần Decimal/quy ước đơn vị tiền và validate dữ liệu.

## 2. Property observer: willSet và didSet

```swift
final class GallerySelection {
    var selectedID: String? {
        willSet {
            print("Chuẩn bị chọn:", newValue as Any)
        }
        didSet {
            print("Đã đổi từ:", oldValue as Any)
        }
    }
}

let selection = GallerySelection()
selection.selectedID = "f1"
```

willSet chạy trước phép gán; didSet chạy sau phép gán. Observer (hàm quan sát thuộc tính) được gọi khi gán, kể cả giá trị mới bằng giá trị cũ; thường không gọi khi khởi tạo thuộc tính lần đầu trong initializer của chính kiểu. Nếu chỉ muốn xử lý thay đổi thật sự, so sánh oldValue với giá trị hiện tại trong didSet. Không đưa công việc mạng nặng vào mỗi thay đổi property; dùng một luồng xử lý state rõ ràng.

## 3. Lazy property, instance và type property

```swift
final class FaceCatalog {
    let titles: [String]

    lazy var index: [String: Int] = {
        var result = [String: Int]()
        for (position, title) in self.titles.enumerated() {
            result[title] = position // trùng tên: vị trí cuối
        }
        return result
    }()

    init(titles: [String]) {
        self.titles = titles
    }
}

let catalog = FaceCatalog(titles: ["Ocean", "Night"])
print(catalog.index["Night"] as Any) // Optional(1)
```

lazy var (thuộc tính khởi tạo trì hoãn) chỉ được khởi tạo khi truy cập lần đầu, hữu ích khi việc khởi tạo tốn công và có thể không dùng đến. Instance lazy property không tự bảo đảm thread-safe khi nhiều thread truy cập đồng thời lần đầu; cần isolation (cô lập truy cập), queue hoặc actor nếu dùng chung. lazy phải là var. Có thể dùng self trong phần khởi tạo lazy vì instance đã được khởi tạo trước khi truy cập.

```swift
struct CatalogConfig {
    static let maximumFavorites = 100
    var currentCount = 0
}
print(CatalogConfig.maximumFavorites) // 100
```

currentCount thuộc mỗi instance; maximumFavorites thuộc type. Static stored property được khởi tạo trì hoãn theo cơ chế type property của Swift; việc khởi tạo một lần không khiến mọi mutation sau đó tự thread-safe. Phân biệt static và class method ở [class func và static func](class-func-va-static-func-swift.md).

## 4. Instance method, mutating và inout

```swift
struct FavoriteList {
    private(set) var ids: Set<String> = []

    mutating func toggle(_ id: String) {
        if ids.contains(id) {
            ids.remove(id)
        } else {
            ids.insert(id)
        }
    }
}
var favorites = FavoriteList()
favorites.toggle("f1")
print(favorites.ids.contains("f1")) // true
```

Method của value type cần mutating khi sửa thuộc tính hoặc gán lại self; caller cần biến var. Class không cần mutating để thay đổi var của object vì biến giữ reference không bị gán lại. Đối với hàm bên ngoài, inout (tham số cho phép sửa giá trị bên gọi) chỉ định bằng & tại call site. Trong thời gian sửa, Swift yêu cầu truy cập độc quyền; xem [Functions](functions-parameters.md) và [Memory Safety](advanced-swift.md).

## 5. Subscript

Subscript cho phép dùng cú pháp ngoặc vuông giống Array hoặc Dictionary. Ví dụ cache theo FaceID:

```swift
struct FaceCache {
    private var titles: [String: String] = [:]

    subscript(id: String) -> String? {
        get { titles[id] }
        set { titles[id] = newValue }
    }
}

var cache = FaceCache()
cache["f1"] = "Ocean"
print(cache["f1"] as Any) // Optional("Ocean")
cache["f1"] = nil         // xóa mục khỏi Dictionary
```

Subscript có thể read-only hoặc read/write. Nếu truy cập Array theo index không hợp lệ sẽ trap (dừng do lỗi runtime); với dữ liệu từ người dùng, kiểm tra indices.contains(index) trước. Không nhầm index trong danh sách với ID ổn định.

## Kiểm tra kiến thức

**Câu 1: Khi nào dùng stored property, khi nào dùng computed property?**

Dữ liệu gốc cần được lưu (name, price) phù hợp stored property. Giá trị suy ra từ dữ liệu gốc (fullName, formattedPrice) phù hợp computed property. Nếu tính toán đắt hoặc gọi lặp nhiều, cân nhắc cache có quy tắc invalidation (làm mới khi dữ liệu thay đổi) thay vì tính vô điều kiện.

**Câu 2: lazy var và static let khác nhau?**

lazy var được khởi tạo khi một instance truy cập lần đầu, mỗi instance có giá trị riêng. static let thuộc type, chia sẻ một giá trị giữa các lần truy cập của type trong process. lazy instance không tự bảo đảm đồng bộ đa luồng. static let bảo đảm khởi tạo một lần nhưng object được tham chiếu có thể có mutable state cần đồng bộ.

**Câu 3: didSet có tương đương với State trong SwiftUI không?**

Không. didSet cung cấp callback khi property được gán. @State và Observation quản lý việc lưu state, theo dõi phụ thuộc và làm mới view theo cơ chế SwiftUI. Xem [State và Layout](../ui-+-autolayout/swiftui-state-layout.md).

**Câu 4: Vì sao subscript cache trả Optional<String> thay vì String?**

Do key có thể chưa tồn tại; Optional phản ánh trường hợp hợp lệ đó. Nếu trả String với mặc định rỗng, caller không còn phân biệt chưa có data và tiêu đề thật sự rỗng.

**Bài thực hành:** Viết struct chứa danh sách yêu thích, computed property count, subscript kiểm tra phần tử và method mutating để cập nhật. Thử dùng let cho instance rồi xem compiler phản hồi khi gọi method mutating.

[Tài liệu Swift – Properties](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/properties/), [Methods](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/methods/), [Subscripts](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/subscripts/)

**Bài trước:** [Struct vs Class](struct-vs-class.md)

**Bài tiếp theo:** [Initialization, Inheritance và Deinitialization](initialization-inheritance.md)
