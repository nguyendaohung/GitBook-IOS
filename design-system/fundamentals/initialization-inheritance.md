# Initialization, Inheritance và Deinitialization

Initializer (hàm khởi tạo) có nhiệm vụ đưa đối tượng về trạng thái hợp lệ trước khi sử dụng. Ví dụ một Face cần có id và title; không nên tạo Face thiếu id nếu mọi API khác đều giả định id tồn tại.

## 1. Default, memberwise và custom initializer

```swift
struct Preferences {
    var isDarkMode = false
}

struct Face {
    let id: String
    var title: String
}

let preferences = Preferences() // default initializer
let face = Face(id: "f1", title: "Ocean") // memberwise
```

Default initializer được tổng hợp khi mọi stored property có giá trị mặc định và kiểu không có custom initializer ngăn việc tổng hợp. Struct có memberwise initializer (khởi tạo bằng các thuộc tính được phép truyền) khi không tự cung cấp initializer trong thân kiểu. Class không có memberwise initializer tự động như Struct.

Nếu dùng custom initializer, ta có thể đảm bảo invariant (điều kiện luôn đúng của dữ liệu):

```swift
struct FaceID {
    let rawValue: String

    init?(_ rawValue: String) {
        guard !rawValue.isEmpty else { return nil }
        self.rawValue = rawValue
    }
}

let validID = FaceID("f1") // FaceID?
let invalidID = FaceID("") // nil
```

init? là failable initializer (khởi tạo có thể thất bại), trả Optional. Nếu cần biết nguyên nhân, dùng init throws, ví dụ lỗi missingID hoặc invalidFormat. Xem [Error Handling](error-handling.md).

## 2. Designated và convenience initializer của Class

Class có thể có designated initializer (khởi tạo chính), chịu trách nhiệm khởi tạo stored properties do class đó khai báo, và convenience initializer (khởi tạo tiện ích) gọi initializer khác của cùng class. Mọi đường convenience init cuối cùng phải đi đến designated init.

```swift
class FaceControllerModel {
    let id: String
    var title: String

    init(id: String, title: String) {
        self.id = id
        self.title = title
    }

    convenience init(id: String) {
        self.init(id: id, title: "Untitled")
    }
}

final class PremiumFaceModel: FaceControllerModel {
    let premiumCode: String

    init(id: String, title: String, premiumCode: String) {
        self.premiumCode = premiumCode
        super.init(id: id, title: title)
    }

    convenience init(id: String, premiumCode: String) {
        self.init(id: id, title: "Premium", premiumCode: premiumCode)
    }
}

let premium = PremiumFaceModel(id: "f2", premiumCode: "demo")
print(premium.title) // Premium
```

```text
convenience init (PremiumFaceModel)
       |
       v self.init(...)
designated init (PremiumFaceModel)
       | khởi tạo premiumCode
       v super.init(...)
designated init (FaceControllerModel)
       | khởi tạo id, title
       v
object hợp lệ, hoàn tất khởi tạo
```

Swift có two-phase initialization (khởi tạo hai giai đoạn). Ở giai đoạn 1, mọi stored property do từng class khai báo phải có giá trị trước khi gọi designated initializer của superclass theo quy tắc. Chỉ sau khi toàn bộ hierarchy được khởi tạo, giai đoạn 2 cho phép tùy chỉnh state và dùng self bình thường. Không gọi instance method, đọc instance property hoặc để self thoát ra trước khi an toàn.

Subclass không luôn tự thừa kế initializer. Nếu subclass cung cấp giá trị mặc định cho mọi property mới và không định nghĩa designated init, nó có thể tự thừa kế designated init của superclass; nếu đáp ứng tất cả designated init của superclass, có thể tự thừa kế convenience init. Chi tiết phụ thuộc quy tắc initialization của Swift.

## 3. required, override và final

```swift
class ScreenModel {
    let id: String

    required init(id: String) {
        self.id = id
    }

    func displayTitle() -> String { id }
}

final class DetailModel: ScreenModel {
    required init(id: String) {
        super.init(id: id)
    }

    override func displayTitle() -> String {
        "Detail: \(id)"
    }
}
print(DetailModel(id: "f1").displayTitle())
```

required bắt buộc subclass cung cấp initializer tương ứng (hoặc tự thừa kế hợp lệ). Khi triển khai required initializer từ superclass dùng required, không cần override. override đánh dấu ghi đè member có thể override; final ngăn subclass hoặc ngăn override member. Overload (nạp chồng) là các hàm cùng tên có chữ ký khác; override là subclass thay implementation của member được kế thừa. Cần chọn composition (ghép thành phần) khi chỉ muốn thay hành vi độc lập, không cần inheritance (kế thừa class).

Trong UIKit, đôi khi ViewController có init(dependency:) riêng và required init?(coder: NSCoder) vì storyboard/nib sử dụng coder. Nếu controller chỉ được tạo bằng code, initializer coder có thể trả nil khi thật sự không hỗ trợ khởi tạo theo storyboard. Nếu app dùng storyboard thì phải triển khai đường khởi tạo hợp lệ, không gọi fatalError tùy tiện.

## 4. Deinitialization

```swift
final class PreviewSession {
    let id: String
    init(id: String) {
        self.id = id
        print("Start \(id)")
    }

    deinit {
        print("Release \(id)")
    }
}

var session: PreviewSession? = PreviewSession(id: "f1")
session = nil // nếu không còn owner mạnh khác: Release f1
```

deinit chạy khi class instance được ARC giải phóng vì không còn strong reference. Không gọi deinit thủ công. Trong Swift hiện đại, noncopyable value types có quy tắc deinit riêng; đoạn trên nói về class và struct/enum Copyable thông thường.

Không chờ deinit để lưu dữ liệu nghiệp vụ quan trọng hoặc đảm bảo logout server: app có thể bị terminate mà callback không chạy. Hủy task/observer đúng vòng đời; nếu có retain cycle khiến deinit không chạy, tìm nguyên nhân trong [Memory leaks](memory-leaks.md).

## Kiểm tra kiến thức

**Câu 1: Vì sao Class cần tự viết init nhưng Struct có thể không cần?**

Struct thường có memberwise initializer được compiler tổng hợp khi phù hợp. Class chỉ tự tổng hợp default initializer trong điều kiện nhất định, không tự sinh initializer theo tất cả thuộc tính giống struct. Class có hệ thống kế thừa và hai giai đoạn khởi tạo nên initializer phải xử lý đúng superclass.

**Câu 2: convenience init khác designated init?**

Designated init khởi tạo các thuộc tính do class khai báo và gọi designated init của superclass nếu có. Convenience init giúp cung cấp cách tạo thuận tiện, nhưng phải gọi initializer trong cùng class và cuối cùng đến designated init. Không gọi trực tiếp super.init trong convenience init.

**Câu 3: required có nghĩa hàm được gọi mỗi lần vào màn hình không?**

Không. required quy định initializer cần tồn tại cho subclass, không liên quan đến số lần lifecycle callback chạy. init tạo instance; viewDidLoad xử lý view sau khi được tải. Khi pop rồi mở màn mới, có thể tạo instance mới và gọi init lại.

**Câu 4: Vì sao deinit không chạy dù đã pop ViewController?**

Có thể controller vẫn được navigation stack, coordinator hoặc closure giữ. Kiểm tra strong ownership và retain cycle trong Memory Graph; pop không phải lệnh giải phóng bộ nhớ. Không cố gọi deinit trực tiếp.

**Bài thực hành:** Tạo class ScreenModel và subclass như trên; thêm convenience init, thử override method, log init và deinit. Sau đó thử tạo struct với custom init trong thân kiểu và trong extension để thấy sự khác biệt.

[Tài liệu Swift – Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/), [Inheritance](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/inheritance/), [Deinitialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/deinitialization/)

**Bài trước:** [Properties, Methods và Subscript](properties-methods-subscripts.md)

**Bài tiếp theo:** [Performance của Struct và Class](struct-performance.md)
