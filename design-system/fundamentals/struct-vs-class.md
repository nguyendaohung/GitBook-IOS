# Struct vs Class

Chúng ta có thể liệt kê một số điểm **giống nhau** giữa Struct và Class trong Swift như sau:

* Công dụng: Giúp cấu hình/định nghĩa 1 object.
* Properties: struct và class đều có property (thuộc tính).
* Method: cả struct và class đều có method (phương thức).
* Initializier: struct và class hỗ trợ các phương thức khởi tạo mặc định, hoặc các phương thức khởi tạo tuỳ chỉnh theo mục đích và logic của lập trình viên.
* Subscript: Struct và class hỗ trợ cú pháp truy cập phần tử hoặc giá trị bằng dấu ngoặc vuông, ví dụ `items[index]`.
* Extension: Extension là khái niệm mới trong Swift, nó giúp lập trình viên có thể mở rộng các struct, hoặc class sẵn có hoặc đã được xây dựng từ trước.

**Khác nhau:**

* Type (kiểu): struct là **value type(tham trị)** còn class là **reference type(tham chiếu)**

**Value Type**: Mỗi giá trị được gán hoặc truyền đi có ngữ nghĩa giá trị độc lập. Swift có thể tối ưu bản sao vật lý (ví dụ Copy-on-Write); nếu struct chứa một class thì các bản sao có thể vẫn tham chiếu đến cùng đối tượng. Xem ví dụ để hiểu hơn về khái niệm này

```Swift
struct Employee {
    var code: Int
    var name: String
    var address: String
}

var a = Employee(code: 5, name: "BXH", address: "Sun*")
var b = a
b.name = "MH"
print(a.name) //  In ra "BXH"
print(b.name) // In ra "MH"

// Nhận thấy instance a khi được gắn cho b, nó sẽ copy giá
// trị và tạo ra một instance mới có giá trị giống với a nhưng
// độc lập với a. Do đó khi thay đổi name của b, name của a
// không bị thay đổi theo 
```

**Reference Type**: Nhiều biến có thể tham chiếu tới cùng một instance (đối tượng cụ thể). Một kiểu mà khi được khởi tạo, khi được gán cho một biến hoặc hằng hoặc khi được truyền cho một hàm, sẽ trả về một tham chiếu đến cùng instance hiện có. Khái niệm thật khó hiểu đúng không. Đọc ví dụ để dễ hiểu hơn nhé

```Swift
class Employee {
    var code: Int
    var name: String
    var address: String
    
    init(code: Int, name: String, address: String) {
        self.code = code
        self.name = name
        self.address = address
    }
}

var a = Employee(code: 5, name: "BXH", address: "Sun*")
var b = a
b.name = "MH"
print(a.name) // In ra  "MH"
print(b.name) // In ra "MH"
// Khi b được gắn bằng a, cả 2 sẽ cùng tham chiếu tới một
// instance. Do đó khi ta thay đổi name của b, name 
// của a cũng bị thay đổi theo
```

* Inheritance (kế thừa): Struct không thể kế thừa, còn class thì có thể ( hiển nhiên – OOP mà).
* Deinitializers: Struct Copyable thông thường không có deinit, chỉ có hàm khởi tạo initializer (constructor trong java/C++), còn Class thì có deinit. Lưu ý: kiểu noncopyable trong Swift hiện đại có quy tắc riêng, không xét trong ví dụ struct thông thường này
* Class là kiểu Reference Type, do đó có thể thay đổi trực tiếp giá trị của các thuộc tính qua phương thức của nó. Còn với Struct ta phải khai báo từ khoá **mutating** trước phương thức để làm việc đó.
* Khi tạo Struct, sẽ mặc định sinh ra một hàm khởi tạo với đầy đủ tham số tương ứng với tất cả Stored Properties (gọi là Memberwise Initializer). Còn Class không có memberwise initializer. Class có thể có default initializer nếu mọi thuộc tính có giá trị mặc định, hoặc tự định nghĩa initializer.
* The way they deal with constants:
  * If you have a constant struct with a variable property, that property can’t be changed because the struct itself is constant.
  * If you have a constant class with a variable property, that property can be changed.

```swift
struct StructA {
    var name: String
}

class ClassB {
    var name: String

    init(name: String) {
        self.name = name
    }
}

func viewDidLoad() {
    let structA = StructA(name: "Bradley")
    // structA.name = "HT Kien" // Error: Cannot assign to property: 'structA' is a 'let' constant
    let classB = ClassB(name: "Hoang Trong Kien")
    classB.name = "Bradley"  // Success
}
```

* Multiple reference (đa tham chiếu): chúng ta có thể có nhiều đối tượng cùng tham chiếu đến 1 class instance, còn ở struct thì không thể (vì nó là value type mà).
* Tham chiếu tới đâu => Tham chiếu tới ô nhớ

**Khi nào sử dụng class or struct:**&#x20;

**Struct:**

*   Nếu dữ liệu của bạn là các dữ liệu cần ngữ nghĩa giá trị độc lập và không cần kế thừa class, thì sử dụng Struct là lựa chọn tốt hơn. Structs là giá trị dữ liệu đại diện cho một đối tượng và sẽ được sao chép khi gán hoặc truyền vào hàm.



**Class:**

* Trong khi đó, nếu dữ liệu của bạn cần identity (định danh đối tượng), trạng thái chia sẻ hoặc cần sử dụng kế thừa thì sử dụng Class là lựa chọn tốt hơn. Classes là các đối tượng đại diện cho một đối tượng và chỉ có một bản sao chung cho tất cả các tham chiếu đến nó.

**Ví dụ:**

* Nếu bạn muốn mô tả một đối tượng như một địa chỉ, bạn có thể sử dụng một Struct để lưu trữ các thuộc tính như tên đường, thành phố, và quốc gia.

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-10 at 15.58.47.png" alt=""><figcaption></figcaption></figure>

* Nếu bạn muốn mô tả một đối tượng như một người dùng, bạn có thể sử dụng một Class để lưu trữ các thuộc tính như tên, tuổi, và email, và các phương thức như đăng nhập và đăng ký.

<figure><img src="../.gitbook/assets/Screen Shot 2023-02-10 at 15.59.51.png" alt=""><figcaption></figcaption></figure>

Như vậy, cả User và địa chỉ đều có thể được biểu diễn bằng struct nếu chỉ là dữ liệu. Class hoặc actor thích hợp hơn cho thành phần quản lý phiên đăng nhập khi cần chia sẻ trạng thái. Có method hay computed property không phải là lý do bắt buộc chọn Class.

## Kiến thức bổ sung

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

### Chọn kiểu dữ liệu theo thành phần iOS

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

### Từ semantics đến tối ưu

Khi đã chọn đúng loại, hãy học tiếp [chi phí của Struct và Class](struct-performance.md), rồi [Copy-on-Write](copy-on-write.md). Để hiểu retain cycle (vòng tham chiếu mạnh) và ownership (quyền sở hữu và quản lý vòng đời), xem [ARC và Memory Leak](memory-leaks.md). Không đoán allocation (cấp phát bộ nhớ) chỉ theo từ khóa struct/class.

### English interview answer

> Structs are value types, while classes are reference types. I prefer structs for data models and UI state, and classes when object identity, shared lifetime or inheritance is required. Small structs can reduce individual heap allocations, ARC overhead and improve cache locality. Classes can be more efficient when sharing large objects. Copy-on-Write helps value types share storage until mutation, but it is not deep copying or thread synchronization. I choose semantics first and use Instruments to measure actual bottlenecks.

## Kiểm tra kiến thức

**Câu 1: let class có immutable không?**

Không nhất thiết. Với `let vm = ViewModel()`, vm không được gán thành một ViewModel khác, nhưng các thuộc tính khai báo var vẫn có thể đổi. Với `let draft = FaceDraft(...)` là struct, bạn không thể trực tiếp thay đổi stored var vì sẽ làm thay đổi chính giá trị draft. Nếu draft chứa một reference type, vẫn có thể mutate object bên trong mà không đổi reference.

**Câu 2: Struct có thể gây memory leak không?**

Có thể tham gia gián tiếp. Ví dụ class Screen giữ một struct Handler; Handler chứa closure bắt strong Screen. Đồ thị là Screen → Handler.closure → Screen. Struct không có retain count riêng nhưng closure giữ Screen, khiến Screen không giải phóng. Cần sửa capture thành [weak self] nếu callback không sở hữu màn hình, hoặc thiết kế rõ thời điểm hủy callback. Chỉ đổi class Handler thành struct không giải quyết vòng tham chiếu.

**Câu 3: Array chứa class, copy Array rồi sửa object có ảnh hưởng bản gốc?**

Có, nếu hai array cùng chứa reference tới object đó. Array là value type và COW bảo vệ việc thay thế, thêm hoặc xóa phần tử; nó không tự clone object được tham chiếu. Ví dụ a và b cùng chứa một FaceModel class, b[0].title = ... sửa đúng instance mà a[0] đang giữ. Nếu cần draft độc lập hãy dùng value model hoặc thực hiện copy dữ liệu theo nghiệp vụ.

Đọc tiếp [Enum](enums.md) để hiểu kiểu giá trị biểu diễn tập trường hợp, [Properties, Methods và Subscript](properties-methods-subscripts.md) để hiểu cách quản lý thuộc tính và [Initialization](initialization-inheritance.md) để hiểu init/deinit.
