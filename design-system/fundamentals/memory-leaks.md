# ARC, Memory Leak và Retain Cycle

Khi pop màn hình Detail, kỳ vọng controller và model không còn cần thiết được giải phóng. Nếu chúng vẫn sống, điều đầu tiên cần kiểm tra là đồ thị strong references. ARC biết số owner, không biết nghiệp vụ đã xong hay chưa.

## ARC quản lý lifetime như thế nào?

Swift dùng Automatic Reference Counting (ARC) để quản lý lifetime của class instance. Mỗi strong reference có thể kéo dài lifetime. Khi không còn strong owner, object có thể deinit. ARC không phải garbage collector có khả năng tự thu gom mọi vòng tham chiếu.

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

Đừng thêm weak self máy móc. Nếu object chịu trách nhiệm hoàn thành một tác vụ ngắn và không giữ ngược closure, strong capture có thể đúng. Quan trọng là đồ thị owner và lifetime dự kiến. Sau khi pop, dùng deinit và Memory Graph để tìm đường giữ còn lại, khác với memory spike hoặc cache.

## ARC, retain cycle và thực hành

Không phải mọi reference hai chiều đều cần weak cả hai phía. Thiết kế owner mạnh, back-reference/delegate weak; unowned chỉ khi lifetime invariant chắc chắn. Lazy singleton không tự giải quyết leak; singleton thường sống app lifetime, không giữ VC/subscription user cũ.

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

Parent strong child; child weak parent. Closure capture self mạnh nếu child giữ completion sẽ tạo cycle. Weak reference tự nil khi dealloc; unowned trap khi truy cập object đã dealloc. Closure one-shot có thể strong capture và clear callback sau completion nếu lifetime đúng. Task giữ captured values qua await; cancellation không tự giải phóng nếu task không kết thúc. Timer/CADisplayLink/NotificationCenter block observer/Combine/Rx có lifetime cần cleanup.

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

## Kiểm tra kiến thức

**ARC vs garbage collection?**

ARC reference count, giải phóng khi strong references hết; không tự collect strong cycle.

**weak vs unowned?**

weak optional tự nil, unowned giả định lifetime và trap nếu sai.

**Memory leak vs memory spike?**

Leak object còn giữ khi không cần; spike allocation tạm, cache growth không nhất thiết leak. Dùng Memory Graph/Allocations/Leaks.

**DisposeBag có ngăn mọi cycle?**

Không, nếu self giữ bag và closure giữ self thì bag không deinit.

**Task [weak self] có luôn tránh giữ self?**

Nếu guard let self trước await, strong self có thể được giữ xuyên await; thiết kế lifetime và cancel.

## Tài liệu tham khảo

- [Swift — Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
- [All about memory leaks in iOS](https://ali-akhtar.medium.com/all-about-memory-leaks-in-ios-cdd450d0cc34)

## Bài thực hành

Push/pop một controller có timer hoặc callback. Kiểm tra deinit và Memory Graph trước, sau khi ngắt reference gây giữ object.

**Bài trước:** [Closure: capture, escaping và non-escaping](clousure-escaping-va-non-escaping.md)

**Bài tiếp theo:** [Property Wrapper và cách quản lý thuộc tính](property-wrapper.md)
