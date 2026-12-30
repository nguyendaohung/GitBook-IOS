# Generics, Optional và Codable

Ba khái niệm này giải quyết ba vấn đề khác nhau. Generics giúp viết code dùng lại cho nhiều kiểu dữ liệu. Optional mô tả giá trị có thể không tồn tại. Codable giúp chuyển đổi object Swift thành dữ liệu hoặc ngược lại.

## 1. Generics là gì?

Giả sử cần một hàm trả phần tử đầu tiên của một mảng. Nếu viết hàm riêng cho Array<Int> và Array<String>, ta phải lặp cùng một đoạn code. Generic (tham số hóa kiểu dữ liệu) giúp viết một hàm chung:

```swift
func first<T>(_ items: [T]) -> T? {
    items.first
}

let number = first([1, 2, 3])
let text = first(["A", "B", "C"])

print(number as Any) // Optional(1)
print(text as Any) // Optional("A")
```

T là placeholder (ký hiệu đại diện kiểu). Khi gọi với [Int], T là Int; khi gọi với [String], T là String. Kết quả vẫn giữ đúng kiểu, không cần cast từ Any. Nếu mảng rỗng, first trả nil.

## 2. Generic type và constraint

```swift
struct Box<T> {
    let value: T
}
let intBox = Box(value: 10)
let stringBox = Box(value: "Hello")
print(intBox.value) // 10
print(stringBox.value) // Hello
```

Box là generic struct, có thể chứa dữ liệu nhiều kiểu nhưng mỗi instance có một kiểu T xác định. Array<Element>, Optional<Wrapped> cũng là generic types.

Nếu cần so sánh hai giá trị generic, không phải mọi T đều hỗ trợ ==. Dùng generic constraint (ràng buộc kiểu) để yêu cầu Equatable:

```swift
func areEqual<T: Equatable>(_ a: T, _ b: T) -> Bool {
    a == b
}

print(areEqual(2, 2)) // true
print(areEqual("A", "B")) // false
```

T: Equatable nghĩa là T phải đáp ứng protocol Equatable. Cả a và b có cùng kiểu T; không truyền một Int và một String vào ví dụ này. where dùng cho ràng buộc chi tiết hơn, chẳng hạn quan hệ giữa hai associated types.

## 3. Optional

```swift
let value: Int? = Int("123")
if let value {
    print(value) // 123
}
let invalid = Int("abc")
print(invalid as Any) // nil
```

Optional là một generic enum gồm .some(Wrapped) và .none. Int("abc") không chuyển đổi được nên trả Int? nil. Xem [Optional và Type Casting](optionals-type-casting.md) để học if let, guard let, ??, ?., map và flatMap. Không dùng force unwrap khi chưa chắc có dữ liệu.

## 4. Codable: encode và decode JSON

JSON là định dạng văn bản biểu diễn dữ liệu. Codable là tên kết hợp Encodable (có thể mã hóa thành dữ liệu) và Decodable (có thể giải mã từ dữ liệu).

```swift
import Foundation

struct Student: Codable {
    let name: String
    let age: Int
}

let json = """
{"name":"An","age":20}
"""

do {
    let data = Data(json.utf8)
    let student = try JSONDecoder().decode(Student.self, from: data)
    print(student.name, student.age) // An 20

    let encoded = try JSONEncoder().encode(student)
    print(String(decoding: encoded, as: UTF8.self))
} catch {
    print("Dữ liệu không hợp lệ:", error)
}
```

JSONDecoder đọc Data và tạo Student. JSONEncoder làm ngược lại. Dấu try là vì dữ liệu có thể thiếu trường hoặc sai kiểu, nên decode có thể throw. Thứ tự key khi encode JSON không được đảm bảo.

### CodingKeys và trường Optional

```swift
import Foundation

struct Student: Decodable {
    let id: Int
    let fullName: String
    let nickname: String?

    enum CodingKeys: String, CodingKey {
        case id = "student_id"
        case fullName = "full_name"
        case nickname
    }
}

let json = """
{"student_id":1,"full_name":"Nguyen An"}
"""

do {
    let student = try JSONDecoder().decode(Student.self, from: Data(json.utf8))
    print(student.fullName) // Nguyen An
    print(student.nickname as Any) // nil
} catch {
    print(error)
}
```

CodingKeys kết nối tên thuộc tính Swift với tên key JSON. nickname là Optional nên key thiếu hoặc null có thể thành nil. Nếu trường bắt buộc thiếu, hoặc trường có dữ liệu sai kiểu thì decode lỗi. Optional không tự biến một String sai kiểu thành Int. Khi cần phân biệt missing key và null, custom init(from:) dùng contains và decodeNil. Decoder còn có dateDecodingStrategy/keyDecodingStrategy nếu quy ước JSON yêu cầu.

## 5. Đọc thêm: kết hợp Generics và Codable

```swift
import Foundation

struct Envelope<T: Decodable>: Decodable {
    let data: T
}

struct Student: Decodable {
    let name: String
}

let json = """
{"data":{"name":"An"}}
"""

do {
    let result = try JSONDecoder().decode(
        Envelope<Student>.self, from: Data(json.utf8)
    )
    print(result.data.name) // An
} catch {
    print(error)
}
```

Envelope<T> diễn tả cấu trúc có data chứa nhiều kiểu khác nhau. T: Decodable đảm bảo T có thể giải mã. Nếu cần encode lại toàn bộ, sử dụng Codable phù hợp. Trong phần triển khai thực tế, kiểu trao đổi JSON (DTO) có thể khác kiểu dữ liệu nội bộ; chuyển đổi rõ ràng và không mặc định dữ liệu thiếu sang giá trị sai nghiệp vụ. Với Codable, đọc DecodingError và codingPath (đường dẫn trường lỗi) để tìm dữ liệu sai. Các case thường gặp là keyNotFound (thiếu key), valueNotFound (thiếu giá trị), typeMismatch (sai kiểu) và dataCorrupted (dữ liệu không đúng định dạng).

## 6. Đọc thêm: associatedtype, any và some

```swift
protocol Container {
    associatedtype Item
    func get() -> Item
}

struct IntContainer: Container {
    func get() -> Int { 5 }
}

func read<C: Container>(_ container: C) -> C.Item {
    container.get()
}

print(read(IntContainer())) // 5
```

associatedtype (kiểu liên quan) được quyết định bởi kiểu conform. Generic giữ quan hệ kiểu của C.Item với container. any Protocol (existential, giá trị bao gói một kiểu conform) hữu ích khi cần lưu nhiều kiểu khác nhau; một số thao tác có Self/associatedtype bị giới hạn. some Protocol (opaque type, kiểu cụ thể được ẩn) cho phép hàm chọn một kiểu cụ thể nhưng không lộ tên kiểu cho caller.

```swift
protocol Shape {
    func area() -> Double
}
struct Square: Shape {
    let side: Double
    func area() -> Double { side * side }
}
struct Circle: Shape {
    let radius: Double
    func area() -> Double { Double.pi * radius * radius }
}
func makeShape() -> some Shape { Square(side: 2) }

let shapes: [any Shape] = [Square(side: 2), Circle(radius: 1)]
print(makeShape().area()) // 4.0
print(shapes[0].area()) // 4.0
```

Nếu cần type erasure (che kiểu cụ thể nhưng giữ hành vi/kiểu liên quan), có thể tạo wrapper generic giữ closure:

```swift
struct AnyReader<Value> {
    private let read: () -> Value

    init(_ read: @escaping () -> Value) {
        self.read = read
    }

    func get() -> Value { read() }
}
let reader = AnyReader { 42 }
print(reader.get()) // 42
```

Đây là kiểu nâng cao; trước tiên cần nắm protocol, generic constraint và Optional. Xem [Protocol](protocols.md), [Any Object](any-object.md).

## Kiểm tra kiến thức

**Generic khác Any như thế nào?**

Generic giữ quan hệ kiểu, chẳng hạn first([Int]) trả Int?. Any có thể chứa kiểu bất kỳ, caller cần kiểm tra/cast lúc chạy. Dùng Generic khi thuật toán chung nhưng cần giữ type safety.

**Tại sao dùng T: Equatable?**

Để compiler biết == khả dụng đối với T. Nếu không có constraint, compiler không biết tất cả T đều so sánh bằng nhau được.

**Codable gồm gì?**

Encodable giúp encode, Decodable giúp decode. Codable kết hợp hai protocol. Nếu chỉ cần đọc JSON, Decodable có thể đủ.

**JSON thiếu key hoặc sai kiểu thì sao?**

Với trường bắt buộc, thiếu key hoặc sai kiểu thường gây DecodingError. Trường Optional có thể nhận nil khi key thiếu hoặc null, nhưng sai kiểu vẫn báo lỗi. Không chuyển mọi trường thành Optional để che lỗi schema. Khi cần phân biệt key thiếu và null, dùng custom decoding.

**any và some khác nhau?**

some ẩn một kiểu cụ thể do hàm chọn. any cho phép chứa một giá trị của kiểu conform bất kỳ. Generic T: Protocol giữ quan hệ kiểu giữa input và output.

**Bài tập:** Viết hàm generic last<T> trả phần tử cuối; tạo Box<T>. Decode JSON chứa Student hợp lệ, thiếu nickname Optional và tuổi sai kiểu; dùng do-catch quan sát lỗi.

[Tài liệu Swift – Generics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics/), [Encoding and Decoding Custom Types](https://developer.apple.com/documentation/foundation/archives_and_serialization/encoding_and_decoding_custom_types)

**Bài trước:** [Any Object](any-object.md)

**Bài tiếp theo:** [Frame VS Bounds](frame-vs-bounds.md)
