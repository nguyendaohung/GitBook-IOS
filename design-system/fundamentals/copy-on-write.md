# Copy-on-Write và tối ưu chi phí sao chép

Copy-on-Write (COW – sao chép khi ghi) là cơ chế giúp Swift hạn chế việc sao chép một lượng dữ liệu lớn khi chưa thật sự cần. Ví dụ, chúng ta gán một mảng 10.000 phần tử cho biến khác. Nếu chỉ đọc mà không sửa, việc tạo ngay hai vùng nhớ chứa cùng dữ liệu có thể lãng phí. COW giúp trì hoãn chi phí đó nhưng vẫn giữ đặc tính của kiểu giá trị.

## Copy-on-Write (COW)

COW là kỹ thuật trì hoãn copy backing storage cho đến khi cần mutation trên storage đang chia sẻ. Array, Dictionary, Set, String và Data sử dụng COW hoặc các tối ưu storage tương ứng; chi tiết phụ thuộc implementation (ví dụ small String có thể lưu inline).

### Cách hoạt động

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

isKnownUniquelyReferenced trả true khi object được biết chỉ có một strong reference (tham chiếu mạnh); false thì không thể đảm bảo unique. Đây không phải API (giao diện giao tiếp giữa các thành phần/hệ thống) lấy retain count, cũng không phải synchronization (đồng bộ truy cập tài nguyên). Storage phải được encapsulate; nếu copy chứa nested mutable references, cần thiết kế copy để giữ đúng value semantics (ngữ nghĩa giá trị). Counter chỉ minh họa; Int đơn thuần không đáng thêm heap allocation (cấp phát bộ nhớ).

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

Mutation property của User thay đổi object chung, không thay thế Array element. Khi thay reference tại index, Array phải bảo toàn giá trị của a. COW nói về thời điểm copy storage; shallow/deep copy (sao chép cả đối tượng con) nói về phạm vi copy.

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

COW không thay thế lock (khóa đồng bộ), serial queue (hàng đợi thực thi từng việc) hay actor. Nhiều task cùng mutate một biến Array/struct có thể data race (truy cập đồng thời không đồng bộ vào dữ liệu có ghi); struct chứa class mutable cũng có thể chia sẻ state. Swift strict concurrency (nhiều công việc tiến triển trong cùng khoảng thời gian) có thể phát hiện nhiều trường hợp.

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

Actor bảo vệ mutable state; COW giúp snapshot Array giá trị có thể chia sẻ buffer trước khi mutation. Message ở ví dụ trên conform Sendable (contract kiểu dữ liệu truyền an toàn qua miền concurrency).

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

Thông thường địa chỉ trước mutation giống nhau và sau mutation khác nhau. Không lưu pointer ra ngoài closure (hàm có thể giữ dữ liệu của phạm vi bên ngoài); địa chỉ chỉ là quan sát phần triển khai, không phải quy ước của Swift.

COW không thay thế ARC. Nếu struct hoặc Array chứa class, reference bên trong vẫn cần ownership phù hợp. Đọc [ARC, Memory Leak và Retain Cycle](memory-leaks.md) để hiểu đồ thị nhiều object.

[Tham khảo Swift ARC](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/) · [isKnownUniquelyReferenced](https://developer.apple.com/documentation/swift/isknownuniquelyreferenced(_:))

## Hình dung lần mutation đầu tiên sau khi copy

COW (Copy-on-Write, sao chép khi ghi) trì hoãn việc tách backing storage (vùng lưu trữ thực) khi nhiều giá trị đang dùng chung dữ liệu. Giả sử Gallery tải một danh sách 10.000 mặt đồng hồ. Gán list sang biến draft không bắt buộc sao chép ngay toàn bộ buffer. Khi draft thay phần tử trong một buffer đang shared, Array phải bảo toàn giá trị của list gốc nên tách storage trước khi sửa. Nếu storage đã unique (chỉ một chủ sở hữu thích hợp) có thể sửa trực tiếp, nhưng tăng capacity vẫn có thể cấp phát mới.

## Kiểm tra kiến thức

### 1. COW khác phép deep copy ở điểm nào?

COW là chiến lược giữ ngữ nghĩa giá trị với chi phí copy trì hoãn. Deep copy tạo các object con độc lập theo một quy tắc rõ. Khi Array chứa class, COW tách buffer chứa các reference, nhưng object do reference trỏ tới vẫn có thể dùng chung. Vì vậy nếu sửa property của object, cả hai Array có thể thấy thay đổi.

### 2. Có phải mọi struct trong Swift đều tự động COW?

Không. Int hoặc struct vài field thường không cần buffer riêng; Array, Dictionary, String có các tối ưu storage do standard library cung cấp. Với custom struct chứa class Storage, phải tự đảm bảo người sửa có storage riêng (thường dùng isKnownUniquelyReferenced) trước mutation. Nếu quên kiểm tra uniqueness, hai giá trị struct có thể cùng thay mutable storage.

### 3. COW có khiến collection thread-safe không?

Không mặc định. Hai task cùng sửa một biến Array shared là concurrent mutable access và cần isolation. Nếu truyền giá trị Sendable phù hợp sang hai task và mỗi task sở hữu bản riêng, value semantics hữu ích nhưng không thay actor/lock khi có shared storage tùy biến. Uniqueness check không phải cơ chế synchronization.

### 4. Khi nào COW vẫn tốn bộ nhớ lớn?

Khi giữ nhiều bản sao của collection lớn rồi mutate liên tục, mỗi bản có thể tách buffer và tăng peak RAM. Append nhiều phần tử cũng có thể phải tăng capacity. Đo cả lúc copy lẫn mutation, giới hạn vòng đời của snapshot và tránh clone dữ liệu quá mức. reserveCapacity chỉ giảm một số reallocation, không loại bỏ COW khi storage đang shared.

## Bài thực hành

Tạo hai mảng lớn từ cùng một mảng, đo trước/sau append; lặp lại với mảng chứa class và giải thích vì sao phần tử vẫn có thể chia sẻ reference.

**Bài trước:** [Performance của Struct và Class](struct-performance.md)

**Bài tiếp theo:** [OOP: bốn tính chất và cách dùng trong Swift](oop.md)
