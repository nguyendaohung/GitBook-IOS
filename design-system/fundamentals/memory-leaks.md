# ARC, Memory Leak và Retain Cycle

Khi tạo một đối tượng bằng Class, Swift cần biết khi nào đối tượng ấy không còn được sử dụng để giải phóng bộ nhớ. ARC (Automatic Reference Counting – đếm tham chiếu tự động) giúp thực hiện việc này. Tuy nhiên, nếu các đối tượng liên tục giữ nhau bằng tham chiếu mạnh, chúng có thể không được giải phóng. Bài học sẽ giải thích từ một ví dụ đơn giản đến trường hợp màn hình, closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài) và Task.

## ARC quản lý lifetime như thế nào?

Swift dùng Automatic Reference Counting (ARC) để quản lý vòng đời của class instance. Mỗi strong reference (tham chiếu mạnh) có thể kéo dài vòng đời. Khi không còn strong owner, object có thể deinit (hàm chạy khi đối tượng được giải phóng). ARC không phải garbage collector có khả năng tự thu gom mọi vòng tham chiếu.

```text
Parent ── strong ──> Child
   ^                   |
   └────── strong ─────┘  cả hai giữ nhau dù bên ngoài bỏ owner

Parent ── strong ──> Child
   ^                   |
   └────── weak ───────┘  Child không sở hữu Parent
```

Nếu Child chỉ cần báo sự kiện về Parent, back-reference nên là weak. Nếu A strong B, B weak C, C strong A thì đường đi không tạo vòng toàn strong; tuy nhiên vẫn cần kiểm tra các owner khác. Struct cũng có thể chứa reference hoặc closure tham gia vào một cycle.

## weak, unowned và strong

| Reference | Giữ object sống? | Khi object đã giải phóng |
| --- | --- | --- |
| strong | Có | Không giải phóng khi owner còn giữ |
| weak | Không | Tự trở thành nil |
| unowned (thông thường) | Không | Truy cập khi object đã deinit có thể trap |

Đừng thêm weak self máy móc. Nếu object chịu trách nhiệm hoàn thành một tác vụ ngắn và không giữ ngược closure, strong capture có thể đúng. Quan trọng là đồ thị owner và vòng đời dự kiến. Sau khi pop, dùng deinit và Memory Graph (đồ thị quan hệ giữ đối tượng trong bộ nhớ) để tìm đường giữ còn lại, khác với memory spike (bộ nhớ tăng đột biến) hoặc cache (bộ nhớ đệm).

## ARC, retain cycle và thực hành

Không phải mọi reference hai chiều đều cần weak cả hai phía. Thiết kế owner mạnh, back-reference/delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác) weak; unowned chỉ khi vòng đời invariant (điều kiện phải luôn được bảo toàn) chắc chắn. Lazy singleton (mẫu quản lý một instance dùng chung) không tự giải quyết leak; singleton thường sống app vòng đời, không giữ VC/subscription người dùng cũ.

```swift
protocol ScreenDelegate: AnyObject {
    func didFinish()
}

final class Child {
    weak var delegate: (any ScreenDelegate)?
    var completion: (() -> Void)?
    deinit { print("Child released") }
}

final class Parent: ScreenDelegate {
    let child = Child()
    init() {
        child.delegate = self
        child.completion = { [weak self] in self?.didFinish() }
    }
    func didFinish() {}
    deinit { print("Parent released") }
}
```

Parent strong child; child weak parent. Closure capture self mạnh nếu child giữ completion sẽ tạo cycle. Weak reference (tham chiếu yếu) tự nil khi dealloc; unowned trap khi truy cập object đã dealloc. Closure one-shot có thể strong capture và clear callback (hàm được gọi lại khi có sự kiện hoặc kết quả) sau completion nếu vòng đời đúng. Task giữ captured values qua await; cancellation (yêu cầu hủy tác vụ) không tự giải phóng nếu task không kết thúc. Timer/CADisplayLink/NotificationCenter block observer/Combine/Rx có vòng đời cần cleanup.

## ARC và retain cycle giữa nhiều object

Retain cycle tồn tại khi có đường đi khép kín gồm các strong reference. A strong B, B weak C, C strong A không tạo strong cycle.

```swift
final class A {
    var b: B?
    deinit { print("A deinit") }
}
final class B {
    weak var c: C?
    deinit { print("B deinit") }
}
final class C {
    var a: A?
    deinit { print("C deinit") }
}

var a: A? = A()
var b: B? = B()
var c: C? = C()
a?.b = b
b?.c = c
c?.a = a

a = nil
b = nil
c = nil
// C deinit, A deinit, B deinit (lifetime minh họa)
```

B weak C không giữ C sống. Khi external owners được giải phóng, C có thể deinit, giải phóng A, rồi B. Nếu B giữ strong C thì tạo cycle. Weak tự nil; unowned không giữ object sống nhưng có thể trap khi truy cập sau deallocation.

Struct cũng có thể tham gia retain cycle gián tiếp:

```swift
struct Handler {
    var action: (() -> Void)?
}

final class Owner {
    var handler = Handler()

    func setup() {
        handler.action = { [weak self] in
            self?.load()
        }
    }

    func load() {}
}
```

Nếu bỏ weak self, Owner -> Handler -> closure -> Owner tạo strong cycle.

## Đọc một retain graph thay vì đoán từ [weak self]

Hãy bắt đầu ở đối tượng lẽ ra phải mất sau khi pop màn hình. Memory Graph cho thấy ai đang giữ reference mạnh tới đối tượng đó. Một đường giữ mạnh không tự là retain cycle (vòng giữ tham chiếu); object có thể cố ý được giữ bởi navigation stack. Retain cycle xảy ra khi có một đường đi strong khép kín, hoặc một chuỗi ownership khiến tài nguyên không được giải phóng đúng lúc. Sau khi bỏ owner hợp lệ, thử xem deinit có được gọi.

## Kiểm tra kiến thức

### 1. weak vs unowned?

weak không tăng retain count, là Optional và tự chuyển nil khi object được giải phóng. unowned cũng không giữ object nhưng giả định object vẫn sống khi truy cập; nếu giả định sai có thể crash. Callback mạng có thể trả sau khi màn hình mất nên weak thích hợp hơn. Chỉ chọn unowned nếu có bất biến vòng đời rõ ràng, không chọn nhằm tránh viết optional.

### 2. A giữ strong B, B giữ weak C, C giữ strong A có retain cycle không?

Không có vòng strong khép kín theo đúng ba cạnh đề bài. Từ B đến C là weak nên B không giữ C sống; nếu C mất owner khác, C deinit và bỏ strong A. Tuy nhiên cần xem còn đường strong nào khác nối B với C không. Hãy vẽ từng cạnh và chỉ lần theo cạnh strong; không kết luận chỉ vì ba object tạo thành vòng trên hình.

### 3. Task [weak self] có luôn tránh giữ self?

Không. Nếu task bắt weak rồi `guard let self else { return }`, biến self strong có thể sống tới hết công việc, kể cả qua nhiều await. Với stream dài sống cùng owner, cần hủy task phù hợp vòng đời và không giữ self xuyên suốt vòng lặp nếu không cần. Cancellation là cooperative; kiểm tra task đã cancel và không cập nhật state cũ.

### 4. Memory leak vs memory spike?

Leak là tài nguyên lẽ ra không còn dùng nhưng vẫn bị giữ. Spike là tăng RAM tạm thời, ví dụ decode nhiều ảnh cùng lúc; khi kết thúc có thể hạ. Hai hiện tượng đều gây memory pressure, nhưng cách sửa khác: leak tìm đường ownership/cycle, spike giới hạn kích thước ảnh, đồng thời và cache. Quan sát nhiều lần mở/đóng màn hình bằng Allocations và Memory Graph.

### Câu hỏi ôn tập bổ sung

**ARC vs garbage collection?**

ARC đếm tham chiếu strong của object và compiler/runtime chèn retain/release; khi không còn tham chiếu mạnh phù hợp, object được giải phóng. ARC không tự tìm mọi vòng strong để thu gom như tracing garbage collector. Developer phải thiết kế ownership, weak/unowned và dọn task/subscription đúng vòng đời.

**DisposeBag có ngăn mọi cycle?**

Không. DisposeBag dispose khi deinit; nếu self giữ bag, bag giữ subscription và closure giữ self mạnh, vòng ngăn self deinit. Xem ownership thực tế, dùng weak capture nếu closure không nên sở hữu owner, hoặc cancel/dispose explicit theo lifecycle. Không dựa vào bag để phá mọi cycle.

## Tài liệu tham khảo

- [Swift — Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
- [All about memory leaks in iOS](https://ali-akhtar.medium.com/all-about-memory-leaks-in-ios-cdd450d0cc34)

## Bài thực hành

Push/pop một controller có timer hoặc callback. Kiểm tra deinit và Memory Graph trước, sau khi ngắt reference gây giữ object.

**Bài trước:** [Closure: capture, escaping và non-escaping](clousure-escaping-va-non-escaping.md)

**Bài tiếp theo:** [Property Wrapper và cách quản lý thuộc tính](property-wrapper.md)
