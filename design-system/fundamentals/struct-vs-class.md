# Struct và Class: Value Type hay Reference Type?

Giả sử màn hình Gallery giữ một mặt đồng hồ đang hiển thị, còn màn hình Edit tạo bản chỉnh sửa. Nếu chúng cùng trỏ vào một object, thay đổi ở Edit có thể xuất hiện ngay cả khi chưa bấm Save. Nếu dữ liệu có value semantics, ta có thể tạo bản draft độc lập. Đây là lý do phải chọn semantics trước khi bàn đến tốc độ.

## Khái niệm và sự khác nhau

Struct và class đều có stored/computed properties, methods, initializer, subscript, extension và protocol conformance. Có business logic không phải là lý do bắt buộc dùng class.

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

Noncopyable struct trong Swift hiện đại có quy tắc riêng, có thể có deinit và không cho phép copy thông thường. Class có thể có default initializer nếu các stored properties có giá trị mặc định và thỏa điều kiện tổng hợp; không bắt buộc khai báo Optional.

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

Value semantics nghĩa là thay đổi giá trị này không ảnh hưởng giá trị kia. Không có nghĩa là compiler luôn copy vật lý ngay lúc gán.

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

Wrapper là value type nhưng hai bản sao vẫn giữ reference đến cùng Box. Struct không tự động deep copy object và cũng không mặc định thread safe.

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

ViewModel quản lý trạng thái màn hình; Message và ChatState biểu diễn giá trị. Không cần class chỉ vì một model có methods. Nếu manager chia sẻ mutable state giữa concurrent tasks, cân nhắc actor hoặc isolation thích hợp.

## Từ semantics đến tối ưu

Khi đã chọn đúng loại, hãy học tiếp [chi phí của Struct và Class](struct-performance.md), rồi [Copy-on-Write](copy-on-write.md). Để hiểu retain cycle và ownership, xem [ARC và Memory Leak](memory-leaks.md). Không đoán allocation chỉ theo từ khóa struct/class.

### English interview answer

> Structs are value types, while classes are reference types. I prefer structs for data models and UI state, and classes when object identity, shared lifetime or inheritance is required. Small structs can reduce individual heap allocations, ARC overhead and improve cache locality. Classes can be more efficient when sharing large objects. Copy-on-Write helps value types share storage until mutation, but it is not deep copying or thread synchronization. I choose semantics first and use Instruments to measure actual bottlenecks.

## Tài liệu tham khảo

* [Swift — Classes and Structures](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/classesandstructures/)
* [Swift — Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
* [Apple — isKnownUniquelyReferenced](https://developer.apple.com/documentation/swift/isknownuniquelyreferenced(_:))
* [Apple WWDC — Understanding Swift Performance](https://developer.apple.com/videos/play/wwdc2016/416/)

## Bài tập trong bài

- kiểm tra Array COW bằng buffer address; triển khai custom COW; so sánh Array<PointValue> và Array<PointObject> bằng Instruments; thử retain cycle A/B/C khi đổi weak thành strong; thiết kế ChatState cập nhật theo batch.

## Kiểm tra kiến thức

**Struct và class khác nhau cơ bản thế nào?**

Struct là value type; class là reference type có object identity, ARC và có thể inheritance. Chọn theo semantics trước.

**Struct luôn stack, class luôn heap?**

Không. Allocation là implementation detail; struct có thể nằm trong class, Array buffer hoặc existential box; compiler cũng có thể tối ưu class allocation.

**Struct có luôn nhanh hơn class?**

Không. Struct nhỏ thường lợi về allocation, ARC, locality. Class có thể lợi khi chia sẻ object lớn hoặc tránh copy nhiều reference properties. Cần profiling.

**MemoryLayout<Class>.size bằng 8 có nghĩa instance chỉ 8 bytes?**

Không, đó là kích thước reference trên 64-bit; instance nằm ngoài reference.

**Final class có nhanh bằng struct?**

Dispatch có thể tương đương nhờ direct call/inlining; heap, ARC và pointer indirection vẫn có thể khác.

**Struct luôn static dispatch?**

Không. Protocol existential có thể dùng witness table; generics có thể specialize, class cũng có thể devirtualize.

**let class có immutable không?**

let giữ reference cố định, mutable properties vẫn thay đổi được.

**COW là gì và khi nào copy?**

Chia sẻ backing storage cho đến khi mutation cần tách storage; nếu unique thì có thể mutate trực tiếp. Capacity growth vẫn có thể allocate.

**Tất cả struct tự động COW?**

Không. Custom struct cần thiết kế storage và uniqueness; Array property đã có COW riêng.

**COW có ARC không?**

Có thể có reference counting cho backing storage dù kiểu public là struct.

**Array chứa class, copy Array rồi sửa object có ảnh hưởng bản gốc?**

Có, vì object reference vẫn shared. Thay phần tử Array thì COW bảo vệ cấu trúc Array; không deep copy object.

**inout hoặc reserveCapacity có loại bỏ COW?**

Không; chúng giúp giảm một số copy/reallocation nhưng không bỏ yêu cầu bảo toàn value semantics.

**Struct/COW có thread safe không?**

Không mặc định. Shared variable hoặc nested mutable references cần synchronization/isolation; Sendable là contract riêng.

**A strong B, B weak C, C strong A có retain cycle?**

Không có strong cycle theo đồ thị này; weak phá vòng. Cần kiểm tra các strong paths khác nếu có.

**Struct có thể gây memory leak không?**

Có thể tham gia cycle qua class hoặc closure chứa trong struct.

**SwiftUI dùng struct vì sao?**

View là mô tả UI; framework quản lý state, identity và dependencies. Không đồng nghĩa mọi SwiftUI screen nhanh hơn UIKit.

**SwiftData model nên struct hay class?**

@Model class, domain DTO có thể struct Sendable. Không tùy tiện truyền managed model qua isolation boundary.

**Làm sao đo performance?**

Dùng XCTest Release, Instruments Time Profiler/Allocations, cùng workload trên thiết bị thật; đo allocation, copying, mutation, iteration riêng.

## Bài thực hành

Tạo bản sao một model Face, sửa tên và dự đoán giá trị ở bản gốc; giải thích lại bằng value hoặc reference semantics.

**Bài trước:** [Swift căn bản: kiểu dữ liệu, hàm và control flow](swift-basics.md)

**Bài tiếp theo:** [Performance của Struct và Class](struct-performance.md)
