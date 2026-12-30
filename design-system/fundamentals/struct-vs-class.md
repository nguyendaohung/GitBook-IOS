# Struct và Class: Value Type hay Reference Type?

Struct và Class là hai cách để định nghĩa một kiểu dữ liệu trong Swift. Cả hai đều có thể chứa thuộc tính và phương thức, nhưng sự khác nhau quan trọng nhất nằm ở cách chúng ta truyền và thay đổi dữ liệu. Hãy tưởng tượng hai màn hình cùng hiển thị một mặt đồng hồ: khi sửa tên ở màn hình thứ hai, liệu tên ở màn hình đầu tiên có thay đổi theo không? Đó chính là vấn đề Value Type (kiểu giá trị) và Reference Type (kiểu tham chiếu) cần giải quyết.

## Khái niệm và sự khác nhau

Struct và Class có nhiều điểm giống nhau:

- **Property (thuộc tính):** lưu dữ liệu hoặc tính ra giá trị khi được đọc.
- **Method (phương thức):** thực hiện một công việc liên quan tới kiểu dữ liệu.
- **Initializer (hàm khởi tạo):** thiết lập giá trị ban đầu.
- **Subscript:** cho phép truy cập dữ liệu qua cú pháp như `items[index]`.
- **Extension và Protocol:** mở rộng hành vi hoặc tuân thủ các yêu cầu đã định nghĩa.

Vì vậy, chỉ vì một model có các phương thức xử lý nghiệp vụ không có nghĩa chúng ta bắt buộc phải dùng Class. Hãy nhìn bảng so sánh dưới đây để thấy điểm khác nhau.

| Tiêu chí | Struct | Class |
| --- | --- | --- |
| Type | Value type | Reference type |
| Assignment / parameter | Ngữ nghĩa sao chép giá trị | Chia sẻ reference tới instance |
| Identity | Không có object identity | Có, so sánh bằng `===` |
| Inheritance | Không | Có, trừ final class |
| Mutation | Method thay đổi self cần mutating | Không cần mutating |
| let | Không thể thay đổi stored value trực tiếp | Không thể gán lại reference, mutable properties vẫn thay được |
| Initializer | Có thể được tổng hợp memberwise initializer | Không có memberwise initializer tự động |
| Deinit | Struct copyable thông thường không có | Có |
| ARC | Không quản lý chính struct, nhưng có thể quản lý storage/property bên trong | Quản lý lifetime instance |
| Allocation | Stack, register, heap hoặc bị loại bỏ | Thường heap, có thể được compiler tối ưu |
| Concurrency | Giảm shared mutable state nếu có value semantics | Cần isolation/synchronization khi chia sẻ mutable state |

Noncopyable struct trong Swift hiện đại có quy tắc riêng, có thể có deinit (hàm chạy khi đối tượng được giải phóng) và không cho phép copy thông thường. Class có thể có default initializer nếu các stored properties có giá trị mặc định và thỏa điều kiện tổng hợp; không bắt buộc khai báo Optional (kiểu có thể chứa giá trị hoặc nil).

### Value type vs reference type

```swift
struct Employee {
    var code: Int
    var name: String
    var address: String
}

let a = Employee(code: 5, name: "BXH", address: "Sun")
var b = a
b.name = "MH"
print(a.name) // BXH
print(b.name) // MH
```

Value semantics (ngữ nghĩa giá trị) nghĩa là thay đổi giá trị này không ảnh hưởng giá trị kia. Không có nghĩa là compiler luôn copy vật lý ngay lúc gán.

```swift
final class Employee {
    var code: Int
    var name: String
    var address: String

    init(code: Int, name: String, address: String) {
        self.code = code
        self.name = name
        self.address = address
    }
}

let a = Employee(code: 5, name: "BXH", address: "Sun")
let b = a
b.name = "MH"
print(a.name) // MH
print(a === b) // true
```

### let, mutating và reference bên trong struct

```swift
struct Counter {
    private(set) var value = 0
    mutating func increment() { value += 1 }
}

var counter = Counter()
counter.increment()
let constant = Counter()
// constant.increment() // Compile error
```

```swift
final class Box { var value = 0 }
struct Wrapper { var box = Box() }

let first = Wrapper()
let second = first
second.box.value = 10
print(first.box.value) // 10
```

Wrapper là value type nhưng hai bản sao vẫn giữ reference đến cùng Box. Struct không tự động deep copy (sao chép cả đối tượng con) object và cũng không mặc định thread (luồng thực thi) safe.

### Ví dụ: kết hợp let và var trong cùng một Struct

Khi tạo một kiểu mặt đồng hồ, mã định danh không nên thay đổi sau khi khởi tạo, nhưng tên có thể được sửa. Ta có thể khai báo cả hai loại thuộc tính:

```swift
struct WatchFaceDraft {
    let id: String
    var title: String
}

var draft = WatchFaceDraft(id: "f1", title: "Ocean")
draft.title = "Night" // Hợp lệ: draft là var, title là var.
// draft.id = "f2" // Lỗi biên dịch: id là let.

let saved = WatchFaceDraft(id: "f2", title: "Classic")
// saved.title = "New" // Lỗi biên dịch: saved là let.
```

Nhận xét: từ khóa let trong khai báo thuộc tính bảo vệ thuộc tính đó; từ khóa let khi khai báo biến chứa Struct bảo vệ toàn bộ giá trị của biến. Nếu Struct chứa thuộc tính là một Class, đối tượng bên trong vẫn có thể thay đổi theo quy tắc tham chiếu đã học ở trên. Đây là lý do cần xét cả kiểu của thuộc tính, không chỉ nhìn từ khóa let.

## Khi nào sử dụng Struct hoặc Class?

| Thành phần iOS | Lựa chọn thường phù hợp | Lý do |
| --- | --- | --- |
| DTO, API Response, Message, Product | Struct | Dữ liệu giá trị, dễ test |
| Configuration, UI State | Struct | Snapshot độc lập, dễ kiểm soát mutation |
| SwiftUI View | Struct | Mô tả giao diện; framework quản lý identity/state |
| UIViewController, UITableViewCell | Class | UIKit yêu cầu identity, lifecycle, inheritance |
| ViewModel | Class hoặc struct tùy kiến trúc | ObservableObject/@Observable class thường có lifecycle dài |
| Coordinator | Class | Navigation, ownership của child coordinator |
| Auth / WebSocket / Cache Manager | Class hoặc actor | Shared state, connection/resource lifetime |
| Repository / Use Case / Network Client | Struct hoặc class | Tùy state, identity và dependencies |
| SwiftData @Model | Class | Persistent model identity; DTO domain có thể struct |

Ví dụ data model và UI state:

```swift
import Foundation

struct Message: Codable, Equatable, Sendable {
    let id: String
    let content: String
    let timestamp: Date
}

struct ChatState {
    var messages: [Message] = []
    var isLoading = false
    var isConnected = false
}

@MainActor
final class ChatViewModel {
    private(set) var state = ChatState()

    func receive(_ message: Message) {
        state.messages.append(message)
    }
}
```

ViewModel (thành phần xử lý state và intent cho View) quản lý trạng thái màn hình; Message và ChatState biểu diễn giá trị. Không cần class chỉ vì một model có methods. Nếu manager chia sẻ mutable state giữa concurrent tasks, cân nhắc actor hoặc isolation thích hợp.

## Từ semantics đến tối ưu

Khi đã chọn đúng loại, hãy học tiếp [chi phí của Struct và Class](struct-performance.md), rồi [Copy-on-Write](copy-on-write.md). Để hiểu retain cycle (vòng tham chiếu mạnh) và ownership (quyền sở hữu và quản lý vòng đời), xem [ARC và Memory Leak](memory-leaks.md). Không đoán allocation (cấp phát bộ nhớ) chỉ theo từ khóa struct/class.

### English interview answer

> Structs are value types, while classes are reference types. I prefer structs for data models and UI state, and classes when object identity, shared lifetime or inheritance is required. Small structs can reduce individual heap allocations, ARC overhead and improve cache locality. Classes can be more efficient when sharing large objects. Copy-on-Write helps value types share storage until mutation, but it is not deep copying or thread synchronization. I choose semantics first and use Instruments to measure actual bottlenecks.

## Tài liệu tham khảo

* [Swift — Classes and Structures](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/classesandstructures/)
* [Swift — Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
* [Apple — isKnownUniquelyReferenced](https://developer.apple.com/documentation/swift/isknownuniquelyreferenced(_:))
* [Apple WWDC — Understanding Swift Performance](https://developer.apple.com/videos/play/wwdc2016/416/)


Phần chi phí allocation, ARC (cơ chế đếm tham chiếu tự động), dispatch (cơ chế lựa chọn hoặc lên lịch thực thi) và cách benchmark (phép đo hiệu năng có kiểm soát) nằm ở [Performance của Struct và Class](struct-performance.md); chi tiết mutation và storage thuộc [Copy-on-Write](copy-on-write.md), còn strong reference (tham chiếu mạnh) cycle thuộc [ARC và Memory Leak](memory-leaks.md).

## Phân tích ownership của dữ liệu qua màn hình Edit

Khi mở màn hình sửa một Watch Face, hãy hỏi: chỉnh sửa ở màn hình B có được phép ảnh hưởng màn hình A ngay không? Nếu A cần giữ bản cũ cho đến khi người dùng Save, struct mang value semantics (ngữ nghĩa giá trị) giúp tạo draft riêng. Nếu các màn hình cần quan sát cùng một session hay repository (ranh giới truy xuất dữ liệu), class có reference semantics (ngữ nghĩa tham chiếu) thích hợp hơn vì mọi bên có thể nhìn cùng một instance. Không chọn class chỉ vì model có nhiều thuộc tính.

Một struct có thể khai báo let và var. Bản thân struct không có vòng đời do ARC quản lý như class, nhưng thuộc tính của nó vẫn có thể giữ class hay closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài) tham chiếu mạnh. Vì vậy phải xét toàn bộ đồ thị tham chiếu, không chỉ tên kiểu.

## Kiểm tra kiến thức

### 1. Struct và class khác nhau cơ bản thế nào?

Struct là value type: khi gán một giá trị cho biến khác, sửa phần dữ liệu có value semantics của biến mới không làm biến cũ đổi. Class là reference type: phép gán tạo thêm tham chiếu tới cùng một object nên hai biến thấy cùng mutation. Struct không hỗ trợ kế thừa class; class có identity và vòng đời được ARC quản lý. Điều cốt lõi là chọn theo yêu cầu chia sẻ trạng thái, không phải mặc định struct chạy nhanh hơn class.

### 2. let class có immutable không?

Không nhất thiết. Với `let vm = ViewModel()`, vm không được gán thành một ViewModel khác, nhưng các thuộc tính khai báo var vẫn có thể đổi. Với `let draft = FaceDraft(...)` là struct, bạn không thể trực tiếp thay đổi stored var vì sẽ làm thay đổi chính giá trị draft. Nếu draft chứa một reference type, vẫn có thể mutate object bên trong mà không đổi reference.

### 3. Struct có thể gây memory leak không?

Có thể tham gia gián tiếp. Ví dụ class Screen giữ một struct Handler; Handler chứa closure bắt strong Screen. Đồ thị là Screen → Handler.closure → Screen. Struct không có retain count riêng nhưng closure giữ Screen, khiến Screen không giải phóng. Cần sửa capture thành [weak self] nếu callback không sở hữu màn hình, hoặc thiết kế rõ thời điểm hủy callback. Chỉ đổi class Handler thành struct không giải quyết vòng tham chiếu.

### 4. Array chứa class, copy Array rồi sửa object có ảnh hưởng bản gốc?

Có, nếu hai array cùng chứa reference tới object đó. Array là value type và COW bảo vệ việc thay thế, thêm hoặc xóa phần tử; nó không tự clone object được tham chiếu. Ví dụ a và b cùng chứa một FaceModel class, b[0].title = ... sửa đúng instance mà a[0] đang giữ. Nếu cần draft độc lập hãy dùng value model hoặc thực hiện copy dữ liệu theo nghiệp vụ.

### Câu hỏi ôn tập bổ sung

**Struct/COW có thread safe không?**

Không mặc định. Value semantics giảm chia sẻ mutable state, COW giúp Array bảo toàn giá trị khi copy. Nếu hai task mutate cùng biến, hoặc struct chứa class mutable shared, vẫn data race. Dùng actor hoặc cơ chế synchronization; kiểm tra Sendable xuyên actor boundary.

**SwiftUI dùng struct vì sao?**

View struct là mô tả giao diện theo input/state, có thể tạo lại rẻ và SwiftUI dùng identity/dependency để quản lý vòng đời riêng. Điều đó không nghĩa toàn bộ UI state nằm trong stack hay không còn reference. Observable models, rendering và image cache vẫn dùng memory, nên không kết luận SwiftUI nhanh hơn chỉ vì struct.

**SwiftData model nên struct hay class?**

@Model persistent model là class theo SwiftData quy ước; domain model/DTO có thể là struct để truyền value và test. Giữa contexts/actors, tránh mang managed instance qua boundary; truyền DTO Sendable hoặc ID thích hợp rồi fetch. Tách model API và schema persistence để migration dễ kiểm soát.

## Bài thực hành

- kiểm tra Array COW bằng buffer address; triển khai custom COW; so sánh Array<PointValue> và Array<PointObject> bằng Instruments; thử retain cycle A/B/C khi đổi weak thành strong; thiết kế ChatState cập nhật theo batch.
- Tạo bản sao một model Face, sửa tên và dự đoán giá trị ở bản gốc; giải thích lại bằng value hoặc reference semantics.

**Bài trước:** [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md)

**Bài tiếp theo:** [Performance của Struct và Class](struct-performance.md)
