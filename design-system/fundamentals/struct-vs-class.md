# Struct vs Class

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

## Performance: phân tích chi tiết

Không kết luận struct luôn nhanh hơn class. Cần tách chi phí allocation, ARC, copy, dispatch và memory locality; so sánh cùng workload và cùng semantics.

### 1. Memory allocation: Stack, Heap và Register

```swift
struct PointValue {
    var x: Int
    var y: Int
}

final class PointObject {
    var x: Int
    var y: Int

    init(x: Int, y: Int) {
        self.x = x
        self.y = y
    }
}

final class Player {
    var position = PointValue(x: 0, y: 0)
}
```

* Stack allocation thường chỉ cần điều chỉnh stack pointer; giá trị nhỏ có thể nằm trong CPU register hoặc được tối ưu hoàn toàn.
* Heap allocation thường cần allocator, object header, quản lý lifetime và deallocation; có thể phát sinh fragmentation.
* PointValue nằm trong Player instance nên có thể nằm trên heap. Struct không đồng nghĩa stack; class không tuyệt đối luôn heap (escape analysis/optimization).
* Khi tạo 100.000 PointValue trong Array, các phần tử thường nằm trực tiếp trong một buffer. Với PointObject, thường có buffer reference và allocation riêng cho mỗi object.

### 2. ARC overhead

Class assignment có thể phát sinh retain/release. Runtime có thể cần cập nhật reference count; compiler có thể loại bỏ các thao tác không cần thiết hoặc truyền giá trị theo borrowing convention. Không nên suy ra retain count chính xác chỉ từ số dòng assignment.

```swift
final class Storage {}
struct Record {
    var id: Int
    var storage: Storage
}

let a = Record(id: 1, storage: Storage())
let b = a
print(a.storage === b.storage) // true
```

Struct không cần ARC cho bản thân, nhưng String, Array và reference properties có thể có ARC cho backing storage. Nếu struct chứa nhiều reference properties, copy có thể cần retain nhiều storage; class wrapper có thể chỉ cần giữ một reference tới wrapper. Đổi lại class cần heap allocation và chia sẻ identity.

### 3. Copying cost

```swift
struct Vector8 {
    var a, b, c, d, e, f, g, h: Double
}

let original = Vector8(a: 1, b: 2, c: 3, d: 4,
                       e: 5, f: 6, g: 7, h: 8)
var copy = original
copy.a = 99
print(original.a) // 1
```

Vector8 có dữ liệu inline khoảng 64 bytes; một class reference thường 8 bytes trên iOS 64-bit. Copy một giá trị lớn có thể tốn bandwidth bộ nhớ, nhưng compiler có thể loại bỏ copy hoặc dùng borrow/inout. Không có ngưỡng kích thước cố định mà cứ vượt qua là class nhanh hơn.

Class assignment không tạo bản sao độc lập; nếu cần snapshot độc lập phải thiết kế copy/deep copy phù hợp. Struct chứa Array lớn không đồng nghĩa struct có kích thước inline lớn nhờ COW.

### 4. Method dispatch

```swift
protocol Calculating {
    func sum(_ a: Int, _ b: Int) -> Int
}

struct ValueCalculator: Calculating {
    func sum(_ a: Int, _ b: Int) -> Int { a + b }
}

final class ObjectCalculator: Calculating {
    func sum(_ a: Int, _ b: Int) -> Int { a + b }
}

func calculate<T: Calculating>(_ calculator: T) -> Int {
    calculator.sum(10, 20)
}

let calculator: any Calculating = ValueCalculator()
print(calculator.sum(10, 20))
```

| Dispatch | Cơ chế / tác động |
| --- | --- |
| Concrete struct method | Thường direct dispatch, dễ inline |
| Overridable class method | Có thể qua vtable |
| Final class method | Thường direct dispatch, có thể inline |
| Protocol existential (any P) | Có thể qua witness table, có thể cần boxing |
| Generic (T: P) | Có thể specialize thành concrete call |
| @objc dynamic | Objective-C runtime dispatch |

Compiler có thể devirtualize khi biết concrete implementation. Dynamic dispatch không phải luôn là bottleneck; cần đo trước khi tối ưu. Final chỉ loại bỏ khả năng override, không tự loại bỏ heap/ARC.

### 5. Memory layout và CPU cache locality

```text
Array<PointValue>:
[ x1 y1 ][ x2 y2 ][ x3 y3 ]  (contiguous buffer)

Array<PointObject>:
[ ref1 ][ ref2 ][ ref3 ]
    |       |       |
    v       v       v
  object1 object2 object3     (heap allocations)
```

CPU tải dữ liệu theo cache line. Các struct nhỏ nằm liên tục thường giúp tận dụng cache và prefetch khi duyệt tuần tự. Array class cần pointer indirection để lấy properties; objects có thể nằm rải rác, gây cache miss. Tuy nhiên struct rất lớn cũng có thể làm giảm cache density nếu chỉ đọc một property; class có thể hữu ích khi cần chia sẻ dữ liệu lớn.

### 6. Ước tính memory footprint

```swift
print(MemoryLayout<PointValue>.size)      // thường 16
print(MemoryLayout<PointValue>.stride)    // thường 16
print(MemoryLayout<PointValue>.alignment) // thường 8
print(MemoryLayout<PointObject>.size)     // thường 8: reference
```

size là kích thước dữ liệu inline, stride là khoảng cách giữa các phần tử liên tiếp, alignment là yêu cầu căn chỉnh. MemoryLayout của class không đo kích thước instance trên heap.

Ví dụ minh họa 1 triệu Point trên 64-bit, giả định header class 16 bytes:

| Thành phần | Struct | Class |
| --- | ---: | ---: |
| Payload x, y | 16 MB | 16 MB |
| Object headers | 0 | ~16 MB |
| Array references | 0 | ~8 MB |
| Tổng ước tính | 16 MB | ~40 MB |

Không phải kết quả đo thực tế; chưa tính allocator overhead, alignment, array capacity, metadata phụ hoặc compiler optimization. Không áp dụng tỷ lệ này cho mọi model.

## Copy-on-Write (COW)

COW là kỹ thuật trì hoãn copy backing storage cho đến khi cần mutation trên storage đang chia sẻ. Array, Dictionary, Set, String và Data sử dụng COW hoặc các tối ưu storage tương ứng; chi tiết phụ thuộc implementation (ví dụ small String có thể lưu inline).

### Cơ chế hoạt động

```swift
var a = [1, 2, 3]
var b = a             // thường chia sẻ backing storage
print(b[0])           // chỉ đọc, không cần copy
b[0] = 99             // tách storage nếu đang chia sẻ
b[1] = 88             // có thể sửa trực tiếp nếu đã unique
print(a)              // [1, 2, 3]
print(b)              // [99, 88, 3]
```

```text
Assignment:
a ----+
      +----> [1, 2, 3]
b ----+

Mutation b[0] = 99:
a ---------> [1, 2, 3]
b ---------> [99, 2, 3]
```

Trước khi mutation, kiểm tra storage có unique owner không. Nếu unique và storage phù hợp, mutate trực tiếp. Nếu shared, tạo storage riêng trước khi mutate. Append vẫn có thể allocate khi thiếu capacity ngay cả khi unique. Một số thao tác như removeAll không cần copy dữ liệu cũ.

| Thao tác Array native | Complexity thường gặp |
| --- | --- |
| Assignment / truyền đọc | O(1) |
| Đọc bằng index | O(1) |
| Thay phần tử, unique storage | O(1) |
| Thay phần tử, shared storage | O(n) |
| Append, unique và đủ capacity | O(1) |
| Append trên Array độc lập | Amortized O(1) |
| Append khi phải copy/grow | O(n) |

Một triệu Int trên 64-bit chiếm khoảng 8 MB payload. Hai Array chưa mutate có thể dùng chung 8 MB; khi tách thành hai buffer đầy đủ, khoảng 16 MB payload (chưa kể capacity và overhead). COW trì hoãn chi phí chứ không loại bỏ chi phí copy.

### Tự triển khai COW

Custom struct không tự động COW toàn bộ dữ liệu. Dùng private reference storage và kiểm tra uniqueness trước mọi mutation.

```swift
struct CowCounter {
    private final class Storage {
        var value: Int

        init(_ value: Int) {
            self.value = value
        }

        func copy() -> Storage {
            Storage(value)
        }
    }

    private var storage: Storage

    init(_ value: Int) {
        storage = Storage(value)
    }

    var value: Int {
        get { storage.value }
        set {
            ensureUniqueStorage()
            storage.value = newValue
        }
    }

    private mutating func ensureUniqueStorage() {
        if !isKnownUniquelyReferenced(&storage) {
            storage = storage.copy()
        }
    }
}

let first = CowCounter(10)
var second = first
second.value = 20
second.value = 30
print(first.value)  // 10
print(second.value) // 30
```

isKnownUniquelyReferenced trả true khi object được biết chỉ có một strong reference; false thì không thể đảm bảo unique. Đây không phải API lấy retain count, cũng không phải synchronization. Storage phải được encapsulate; nếu copy chứa nested mutable references, cần thiết kế copy để giữ đúng value semantics. Counter chỉ minh họa; Int đơn thuần không đáng thêm heap allocation.

### Array chứa class: COW không phải deep copy

```swift
final class User {
    var name: String
    init(_ name: String) { self.name = name }
}

let a = [User("Alex")]
var b = a
b[0].name = "David"
print(a[0].name) // David

b[0] = User("Peter")
print(a[0].name) // David
print(b[0].name) // Peter
```

Mutation property của User thay đổi object chung, không thay thế Array element. Khi thay reference tại index, Array phải bảo toàn giá trị của a. COW nói về thời điểm copy storage; shallow/deep copy nói về phạm vi copy.

### COW performance pitfalls

```swift
func process(_ values: [Int]) {
    // Đọc dữ liệu; không giữ snapshot trong ví dụ này.
    print(values[0])
}

let original = Array(0..<100_000)
for index in 0..<10 {
    var temporary = original
    temporary[0] = index
    process(temporary)
}
```

Mỗi vòng có thể copy toàn bộ buffer. Nếu chỉ cần cập nhật phần tử đầu và process không giữ snapshot, đưa temporary ra ngoài loop để thường chỉ tách storage ở lần đầu. Với n phần tử và m lần copy/mutate, chi phí có thể O(m*n).

```swift
func appendValue(_ values: inout [Int], _ value: Int) {
    values.append(value)
}

var values = [1, 2, 3]
appendValue(&values, 4)
```

inout cung cấp quyền truy cập sửa đổi độc quyền tới biến, có thể tránh temporary copy không cần thiết, nhưng không bỏ COW nếu backing storage vẫn shared. reserveCapacity có thể giảm reallocations khi biết kích thước; không gọi tăng capacity từng phần tử theo kiểu làm mất amortization.

### COW và thread safety

COW không thay thế lock, serial queue hay actor. Nhiều task cùng mutate một biến Array/struct có thể data race; struct chứa class mutable cũng có thể chia sẻ state. Swift strict concurrency có thể phát hiện nhiều trường hợp.

```swift
actor MessageStore {
    private var messages: [Message] = []

    func append(_ message: Message) {
        messages.append(message)
    }

    func snapshot() -> [Message] {
        messages
    }
}
```

Actor bảo vệ mutable state; COW giúp snapshot Array giá trị có thể chia sẻ buffer trước khi mutation. Message ở ví dụ trên conform Sendable.

### Quan sát backing storage

```swift
func printAddress(_ label: String, _ values: [Int]) {
    values.withUnsafeBufferPointer { buffer in
        print(label, buffer.baseAddress as Any)
    }
}

let first = [1, 2, 3]
var second = first
printAddress("first", first)
printAddress("second", second)
second[0] = 99
printAddress("first", first)
printAddress("second", second)
```

Thông thường địa chỉ trước mutation giống nhau và sau mutation khác nhau. Không lưu pointer ra ngoài closure; địa chỉ chỉ là quan sát implementation, không phải contract của Swift.

## Ứng dụng thực tế và tối ưu iOS

* Chat / Livestream: Message struct giúp giảm allocation riêng lẻ; ChatState chứa Array COW, thay isLoading không cần copy danh sách. Nếu giữ snapshot mỗi khi append, có thể copy danh sách tăng dần và tổng thời gian/bộ nhớ O(n²). Batch events, pagination, giới hạn history và chỉ lưu snapshot cần thiết.
* Form Edit/Cancel/Save: dùng struct để tạo draft độc lập, collection COW giúp tránh copy toàn bộ khi sửa field khác.
* SwiftUI: View là mô tả UI, @State được framework quản lý theo identity; hiệu năng còn phụ thuộc dependency tracking và update granularity.
* UIKit: UIView/Cell cần identity và lifecycle. Cell reuse giảm allocation; không kết luận SwiftUI nhanh hơn UIKit chỉ vì struct.
* Network/Auth/WebSocket: class hoặc actor quản lý connection/token lifetime; dữ liệu response dùng struct. Dùng actor hoặc isolation khi chia sẻ mutable state.

### Khi nào class có lợi về performance?

| Workload | Lựa chọn có thể có lợi |
| --- | --- |
| Nhiều giá trị nhỏ, duyệt tuần tự | Struct: locality, ít allocation |
| Copy giá trị inline lớn liên tục | Class nếu shared identity đúng nghiệp vụ; hoặc thiết kế COW |
| Nhiều reference properties, truyền qua nhiều lớp | Class wrapper có thể giảm retain/release |
| Nhiều reader, ít mutation | Struct với COW |
| Nhiều snapshot lớn được giữ và mutate | Đo COW cost, cân nhắc batch/persistent structure |
| Tái sử dụng object có lifecycle | Class, ví dụ UIKit cell reuse |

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

Nếu bỏ weak self, Owner -> Handler -> closure -> Owner tạo strong cycle. Xem thêm [Memory leaks](memory-leaks.md).

## Benchmark và profiling

Đo allocation, iteration, copy và mutation riêng; dùng Release optimization, thiết bị thật, cùng input, nhiều lần chạy và sử dụng kết quả để hạn chế dead-code elimination. Không dùng số liệu lý thuyết như benchmark thực tế.

```swift
import XCTest

final class ValueReferencePerformanceTests: XCTestCase {
    func testValueAllocationAndIteration() {
        let input = Array(0..<100_000)
        measure {
            let points = input.map { PointValue(x: $0, y: $0) }
            let sum = points.reduce(0) { $0 + $1.x }
            XCTAssertEqual(sum, 4_999_950_000)
            withExtendedLifetime(points) {}
        }
    }

    func testReferenceAllocationAndIteration() {
        let input = Array(0..<100_000)
        measure {
            let points = input.map { PointObject(x: $0, y: $0) }
            let sum = points.reduce(0) { $0 + $1.x }
            XCTAssertEqual(sum, 4_999_950_000)
            withExtendedLifetime(points) {}
        }
    }
}
```

Ví dụ đo combined allocation/iteration/lifetime, chưa loại trừ hoàn toàn compiler optimization. Để phân tích riêng iteration, tạo collection ngoài measure; để đo COW, tạo hai live snapshots và mutate một bản, so sánh unique mutation. Dùng Allocations để xác nhận allocation thực sự.

| Tool / dấu hiệu | Mục đích |
| --- | --- |
| Instruments Time Profiler | CPU hotspots |
| Allocations / XCTMemoryMetric | Allocation count, memory footprint |
| Memory Graph / Leaks | Ownership, cycles và leak |
| XCTest measure / XCTCPUMetric | So sánh workload có kiểm soát |
| swift_retain / swift_release | Điều tra ARC overhead |
| swift_allocObject | Điều tra object allocation |
| memcpy / memmove | Điều tra copy, COW, buffer movement |

Các runtime symbols chỉ là dấu hiệu điều tra, không tự chứng minh nguyên nhân. Xem [Performance](../production/performance.md).

## Câu hỏi phỏng vấn

**Q: Struct và class khác nhau cơ bản thế nào?** Struct là value type; class là reference type có object identity, ARC và có thể inheritance. Chọn theo semantics trước.

**Q: Struct luôn stack, class luôn heap?** Không. Allocation là implementation detail; struct có thể nằm trong class, Array buffer hoặc existential box; compiler cũng có thể tối ưu class allocation.

**Q: Struct có luôn nhanh hơn class?** Không. Struct nhỏ thường lợi về allocation, ARC, locality. Class có thể lợi khi chia sẻ object lớn hoặc tránh copy nhiều reference properties. Cần profiling.

**Q: MemoryLayout<Class>.size bằng 8 có nghĩa instance chỉ 8 bytes?** Không, đó là kích thước reference trên 64-bit; instance nằm ngoài reference.

**Q: Final class có nhanh bằng struct?** Dispatch có thể tương đương nhờ direct call/inlining; heap, ARC và pointer indirection vẫn có thể khác.

**Q: Struct luôn static dispatch?** Không. Protocol existential có thể dùng witness table; generics có thể specialize, class cũng có thể devirtualize.

**Q: let class có immutable không?** let giữ reference cố định, mutable properties vẫn thay đổi được.

**Q: COW là gì và khi nào copy?** Chia sẻ backing storage cho đến khi mutation cần tách storage; nếu unique thì có thể mutate trực tiếp. Capacity growth vẫn có thể allocate.

**Q: Tất cả struct tự động COW?** Không. Custom struct cần thiết kế storage và uniqueness; Array property đã có COW riêng.

**Q: COW có ARC không?** Có thể có reference counting cho backing storage dù kiểu public là struct.

**Q: Array chứa class, copy Array rồi sửa object có ảnh hưởng bản gốc?** Có, vì object reference vẫn shared. Thay phần tử Array thì COW bảo vệ cấu trúc Array; không deep copy object.

**Q: inout hoặc reserveCapacity có loại bỏ COW?** Không; chúng giúp giảm một số copy/reallocation nhưng không bỏ yêu cầu bảo toàn value semantics.

**Q: Struct/COW có thread safe không?** Không mặc định. Shared variable hoặc nested mutable references cần synchronization/isolation; Sendable là contract riêng.

**Q: A strong B, B weak C, C strong A có retain cycle?** Không có strong cycle theo đồ thị này; weak phá vòng. Cần kiểm tra các strong paths khác nếu có.

**Q: Struct có thể gây memory leak không?** Có thể tham gia cycle qua class hoặc closure chứa trong struct.

**Q: SwiftUI dùng struct vì sao?** View là mô tả UI; framework quản lý state, identity và dependencies. Không đồng nghĩa mọi SwiftUI screen nhanh hơn UIKit.

**Q: SwiftData model nên struct hay class?** @Model class, domain DTO có thể struct Sendable. Không tùy tiện truyền managed model qua isolation boundary.

**Q: Làm sao đo performance?** Dùng XCTest Release, Instruments Time Profiler/Allocations, cùng workload trên thiết bị thật; đo allocation, copying, mutation, iteration riêng.

### English interview answer

> Structs are value types, while classes are reference types. I prefer structs for data models and UI state, and classes when object identity, shared lifetime or inheritance is required. Small structs can reduce individual heap allocations, ARC overhead and improve cache locality. Classes can be more efficient when sharing large objects. Copy-on-Write helps value types share storage until mutation, but it is not deep copying or thread synchronization. I choose semantics first and use Instruments to measure actual bottlenecks.

**Bài tập:** kiểm tra Array COW bằng buffer address; triển khai custom COW; so sánh Array<PointValue> và Array<PointObject> bằng Instruments; thử retain cycle A/B/C khi đổi weak thành strong; thiết kế ChatState cập nhật theo batch.

## Tham khảo

* [Swift — Classes and Structures](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/classesandstructures/)
* [Swift — Automatic Reference Counting](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)
* [Apple — isKnownUniquelyReferenced](https://developer.apple.com/documentation/swift/isknownuniquelyreferenced(_:))
* [Apple WWDC — Understanding Swift Performance](https://developer.apple.com/videos/play/wwdc2016/416/)
