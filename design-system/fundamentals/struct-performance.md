# Performance của Struct và Class

Sau khi hiểu sự khác nhau giữa Struct và Class, chúng ta thường đặt câu hỏi: kiểu nào nhanh hơn và tốn ít bộ nhớ hơn? Không có một câu trả lời đúng cho mọi trường hợp. Để hiểu lý do, cần xem Swift tạo, truyền, sao chép và giải phóng dữ liệu như thế nào.

## Performance: phân tích chi tiết

Không kết luận struct luôn nhanh hơn class. Cần tách chi phí allocation (cấp phát bộ nhớ), ARC (cơ chế đếm tham chiếu tự động), copy, dispatch (cơ chế lựa chọn hoặc lên lịch thực thi) và memory locality; so sánh cùng khối lượng công việc và cùng semantics.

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
* Heap allocation thường cần allocator, object header, quản lý vòng đời và deallocation (giải phóng bộ nhớ); có thể phát sinh fragmentation.
* PointValue nằm trong Player instance nên có thể nằm trên heap. Struct không đồng nghĩa stack; class không tuyệt đối luôn heap (escape analysis/optimization).
* Khi tạo 100.000 PointValue trong Array, các phần tử thường nằm trực tiếp trong một buffer. Với PointObject, thường có buffer reference và allocation riêng cho mỗi object.

### 2. ARC overhead

Class assignment có thể phát sinh retain/release. Runtime (thời điểm chương trình thực thi) có thể cần cập nhật reference count (số tham chiếu mạnh); compiler có thể loại bỏ các thao tác không cần thiết hoặc truyền giá trị theo borrowing convention. Không nên suy ra retain count chính xác chỉ từ số dòng assignment.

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

Struct không cần ARC cho bản thân, nhưng String, Array và reference properties có thể có ARC cho backing storage. Nếu struct chứa nhiều reference properties, copy có thể cần retain nhiều storage; class wrapper có thể chỉ cần giữ một reference tới wrapper. Đổi lại class cần heap allocation và chia sẻ identity (định danh để nhận biết cùng một thực thể).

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

Vector8 có dữ liệu inline khoảng 64 bytes; một class reference thường 8 bytes trên iOS 64-bit. Copy một giá trị lớn có thể tốn bandwidth (năng lực truyền dữ liệu) bộ nhớ, nhưng compiler có thể loại bỏ copy hoặc dùng borrow/inout. Không có ngưỡng kích thước cố định mà cứ vượt qua là class nhanh hơn.

Class assignment không tạo bản sao độc lập; nếu cần snapshot độc lập phải thiết kế copy/deep copy (sao chép cả đối tượng con) phù hợp. Struct chứa Array lớn không đồng nghĩa struct có kích thước inline lớn nhờ COW (sao chép khi ghi).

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

Compiler có thể devirtualize khi biết phần triển khai cụ thể. Dynamic dispatch (lựa chọn triển khai hàm lúc chạy) không phải luôn là bottleneck; cần đo trước khi tối ưu. Final chỉ loại bỏ khả năng override (ghi đè phương thức kế thừa), không tự loại bỏ heap/ARC.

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

CPU tải dữ liệu theo cache (bộ nhớ đệm) line. Các struct nhỏ nằm liên tục thường giúp tận dụng cache và prefetch (tải trước) khi duyệt tuần tự. Array class cần pointer indirection để lấy properties; objects có thể nằm rải rác, gây cache miss. Tuy nhiên struct rất lớn cũng có thể làm giảm cache density nếu chỉ đọc một property; class có thể hữu ích khi cần chia sẻ dữ liệu lớn.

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

## Ứng dụng thực tế và tối ưu iOS

* Chat / Livestream: Message struct giúp giảm allocation riêng lẻ; ChatState chứa Array COW, thay isLoading không cần copy danh sách. Nếu giữ snapshot mỗi khi append, có thể copy danh sách tăng dần và tổng thời gian/bộ nhớ O(n²). Batch events, pagination (phân trang dữ liệu), giới hạn history và chỉ lưu snapshot cần thiết.
* Form Edit/Cancel/Save: dùng struct để tạo draft độc lập, collection COW giúp tránh copy toàn bộ khi sửa field khác.
* SwiftUI: View là mô tả UI, @State được framework quản lý theo identity; hiệu năng còn phụ thuộc dependency tracking và update granularity.
* UIKit: UIView/Cell cần identity và lifecycle. Cell reuse giảm allocation; không kết luận SwiftUI nhanh hơn UIKit chỉ vì struct.
* Network/Auth/WebSocket: class hoặc actor quản lý connection/token vòng đời; dữ liệu response dùng struct. Dùng actor hoặc isolation khi chia sẻ mutable state.

### Khi nào class có lợi về performance?

| Workload | Lựa chọn có thể có lợi |
| --- | --- |
| Nhiều giá trị nhỏ, duyệt tuần tự | Struct: locality, ít allocation |
| Copy giá trị inline lớn liên tục | Class nếu shared identity đúng nghiệp vụ; hoặc thiết kế COW |
| Nhiều reference properties, truyền qua nhiều lớp | Class wrapper có thể giảm retain/release |
| Nhiều reader, ít mutation | Struct với COW |
| Nhiều snapshot lớn được giữ và mutate | Đo COW cost, cân nhắc batch/persistent structure |
| Tái sử dụng object có lifecycle | Class, ví dụ UIKit cell reuse |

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

[Copy-on-Write](copy-on-write.md) giải thích thời điểm và chi phí sao chép backing storage.

## Từ phép gán đến chi phí thật trên thiết bị

Performance (hiệu năng) cần tách ít nhất ba phép đo: thời gian tạo object, thời gian đọc hoặc duyệt collection, và thời gian mutate khi có nhiều bản sao. Struct nhỏ chứa Int/Bool có thể được truyền rất rẻ; struct gồm nhiều reference hoặc buffer lớn có thể tốn retain/release và copy. Class có chi phí allocation và ARC, nhưng chia sẻ một object lớn không cần sao chép toàn bộ payload mỗi lần truyền. Khi đo, giữ cùng dữ liệu, Release build và cùng thiết bị; không đánh giá từ một lần chạy Playground.

## Kiểm tra kiến thức

### 1. Struct có luôn chạy nhanh hơn class không?

Không. Với dữ liệu nhỏ và truy cập tuần tự trong Array, struct thường có lợi về locality và ít allocation hơn. Với một object lớn cần nhiều nơi cùng quan sát, reference có thể tránh copying đắt đỏ. Swift optimizer còn có thể inline hoặc bỏ một số allocation/copy. Vì vậy hãy chọn semantics trước, rồi đo khối lượng công việc thật bằng Instruments và benchmark ở Release.

### 2. Struct luôn trên stack, class luôn trên heap phải không?

Không nên dùng quy tắc đó như bảo đảm. Struct có thể nằm trong storage của một class, trong Array buffer trên heap hoặc existential box; compiler có thể giữ một phần trong register. Class thường có heap allocation và reference, nhưng optimizer có quyền thay đổi phần triển khai. Value/reference semantics là quy ước ngôn ngữ; vùng nhớ cụ thể là chuyện triển khai.

### 3. MemoryLayout<MyClass>.size có cho biết toàn bộ RAM object không?

Không. Trên môi trường 64 bit, kích thước giá trị class thường là kích thước reference, không bao gồm instance heap, object header, buffer String/Array hoặc object được giữ. Dùng Allocations/Memory Graph để quan sát allocations thật; MemoryLayout hữu ích khi xem layout inline của value type, không phải tổng footprint.

### 4. Tại sao final class có thể tối ưu dispatch?

final ngăn subclass thay đổi phần triển khai nên compiler có thêm cơ hội direct dispatch và inline. Nhưng nó không xóa ARC, heap allocation hay các chi phí truy cập reference. Không thêm final chỉ để hy vọng nhanh, mà dùng khi thiết kế không cho kế thừa và profiler xác nhận bottleneck.

## Bài thực hành

So sánh một mảng value nhỏ với mảng object cùng dữ liệu trên thiết bị thật, Release build; đo thời gian, allocation và memory peak.

**Bài trước:** [Initialization, Inheritance và Deinitialization](initialization-inheritance.md)

**Bài tiếp theo:** [Copy-on-Write và tối ưu chi phí sao chép](copy-on-write.md)
