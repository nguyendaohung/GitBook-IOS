# Generics, Optional và Codable

Giả sử ứng dụng có nhiều API (giao diện giao tiếp giữa các thành phần/hệ thống) trả danh sách mặt đồng hồ, sản phẩm và tài khoản. Cấu trúc phản hồi có thể giống nhau nhưng kiểu phần tử khác nhau. Generics giúp tái sử dụng code mà vẫn giữ kiểu dữ liệu rõ ràng; Optional (kiểu có thể chứa giá trị hoặc nil) giúp xử lý trường chưa có giá trị; Codable (giao thức hỗ trợ mã hóa và giải mã dữ liệu) giúp chuyển đổi dữ liệu JSON (định dạng dữ liệu văn bản có cấu trúc) sang model Swift.

Để hiểu cơ chế protocol từ đầu, đọc [Protocol](protocols.md) và [Extension](extensions.md). Phần [Optional và Type Casting](optionals-type-casting.md) giải thích chi tiết unwrap/cast; [Error Handling](error-handling.md) tập trung cơ chế throws.

## Các khái niệm và cách sử dụng

Generic (tham số hóa kiểu dữ liệu) giúp viết code dùng lại cho nhiều kiểu mà vẫn kiểm tra type tại compile time (thời điểm biên dịch). Protocol constraint (ràng buộc kiểu phải tuân giao thức) giới hạn hành vi cần thiết; associatedtype (kiểu liên quan do implementation xác định) biểu diễn kiểu phụ thuộc vào conforming type.

```swift
func first<T: Equatable>(_ items: [T], matching value: T) -> T? {
    items.first { $0 == value }
}

struct APIResponse<T: Decodable>: Decodable {
    let data: T
}

struct Product: Codable, Equatable, Hashable {
    let id: Int
    let name: String
}
```

* `some Protocol`: opaque type (kiểu cụ thể được ẩn với caller), một kiểu cụ thể cố định do hàm chọn.
* `any Protocol`: existential (kiểu bao gói một giá trị tuân protocol) chứa một giá trị conform protocol; có thể đổi kiểu cụ thể, nhưng có giới hạn với associated type.
* Generic `T: Protocol`: bên gọi chọn kiểu cụ thể, compiler giữ được quan hệ giữa các kiểu.
* Optional là enum có .some/.none; dùng guard let, if let, nil-coalescing thay vì force unwrap (ép mở Optional, có thể crash nếu nil). Optional chaining trả về optional.
* Equatable so sánh giá trị; Hashable dùng với Set/Dictionary, giá trị bằng nhau phải có hash nhất quán trong cùng execution. Comparable thêm thứ tự.
* Array/Dictionary/String có value semantics (ngữ nghĩa giá trị) và thường dùng copy-on-write: chỉ copy storage khi mutate và storage không còn unique. Struct chứa class vẫn có thể chia sẻ reference.

### Parse JSON và Error Handling

```swift
import Foundation

enum APIError: Error {
    case invalidResponse
    case status(Int)
}

func decodeProduct(_ data: Data) throws -> Product {
    try JSONDecoder().decode(APIResponse<Product>.self, from: data).data
}
```

* Codable = Encodable + Decodable; CodingKeys đổi tên field; decoder có date/key decoding strategy.
* Field bắt buộc thiếu hoặc sai type gây DecodingError; optional xử lý missing/null, không che lỗi type mismatch.
* SwiftyJSON thuận tiện khi JSON động; Codable tốt hơn cho quy ước ổn định và compile-time type safety.
* throws/try/catch truyền lỗi; Result phù hợp với callback, async throws phù hợp Swift Concurrency.
* Log codingPath khi decode fail, không log token hay dữ liệu riêng tư.

**Liên hệ:** DaPass/BIDU parse JSON; Map4D, Call ID và Watch Faces dùng model rõ ràng để mapping API sang domain.

## Những trường hợp cần lưu ý

### Generic constraint, associatedtype và type erasure

```swift
protocol Repository {
    associatedtype Entity: Identifiable
    func fetch() async throws -> [Entity]
}

struct LoadItems<R: Repository> {
    let repository: R

    func execute() async throws -> [R.Entity] {
        try await repository.fetch()
    }
}
```

Generic LoadItems giữ được quan hệ giữa Repository và Entity; compiler không cần cast. Khi cần lưu nhiều phần triển khai khác kiểu cụ thể, dùng protocol có primary associated type (Swift 5.7+) hoặc type erasure. Ví dụ:

```swift
struct AnyLoader<Item> {
    private let load: () async throws -> [Item]

    init(_ load: @escaping () async throws -> [Item]) {
        self.load = load
    }

    func fetch() async throws -> [Item] { try await load() }
}
```

Type erasure che kiểu cụ thể nhưng vẫn giữ Item. Đổi lại có thêm abstraction, có thể có dynamic dispatch. Không cần ép mọi service thành generic nếu protocol thường đủ.

### Codable: DTO khác Domain Model

```swift
import Foundation

struct UserDTO: Decodable {
    let userID: Int
    let displayName: String?
    let createdAt: Date

    enum CodingKeys: String, CodingKey {
        case userID = "user_id"
        case displayName = "display_name"
        case createdAt = "created_at"
    }
}

struct User {
    let id: Int
    let name: String

    init(dto: UserDTO) {
        id = dto.userID
        name = dto.displayName ?? "Unknown"
    }
}

func parseUser(_ data: Data) throws -> User {
    let decoder = JSONDecoder()
    decoder.dateDecodingStrategy = .iso8601
    return User(dto: try decoder.decode(UserDTO.self, from: data))
}
```

DTO phản ánh server quy ước; Domain dùng kiểu và invariant của nghiệp vụ. Không đưa default 0/empty vào mọi field để che API lỗi. Khi API đổi kiểu Int thành String, xác nhận quy ước hoặc custom decoder có test rõ ràng. Khi decode lỗi, đọc DecodingError.keyNotFound/typeMismatch/valueNotFound/dataCorrupted và codingPath.

### Value semantics và ARC

Array/Dictionary/String có value semantics và thường dùng COW. Struct chứa class vẫn có thể chia sẻ reference. Chi tiết cơ chế, chi phí sao chép và ví dụ retain cycle đã trình bày tại [Copy-on-Write](copy-on-write.md) và [ARC](memory-leaks.md); ở đây tập trung type safety và JSON quy ước.

## Từ JSON không đáng tin đến domain model

Server có thể trả JSON thiếu key, sai type hoặc schema mới. DTO (Data Transfer Object, kiểu dữ liệu trao đổi) dùng Codable để phản ánh quy ước JSON; domain model biểu diễn dữ liệu đã được kiểm tra để app sử dụng. Ví dụ API trả title optional nhưng UI yêu cầu title hợp lệ, repository có trách nhiệm map DTO hoặc báo lỗi phù hợp. Không biến tất cả trường thành Optional rồi ép ?. ở mọi view, vì sẽ làm mất thông tin lỗi ở boundary.

## Kiểm tra kiến thức

### 1. Generic khác Any?

Generic biểu diễn một kiểu chưa biết nhưng vẫn nhất quán và có constraint tại compile time. `func first<T>(_ items: [T]) -> T?` giữ kiểu đầu vào và đầu ra; bên gọi không cần ép kiểu. Với Any, hàm có thể nhận nhiều kiểu không liên quan nhưng phải kiểm tra runtime. Dùng Generic khi thuật toán giống nhau mà kiểu dữ liệu thay đổi, ví dụ API decode<T: Decodable>.

### 2. API thiếu field có nên dùng optional toàn bộ?

Không. Khai báo Optional khi quy ước thật sự cho phép thiếu/null. Với remoteID bắt buộc để xác định item, thiếu ID phải là lỗi decode hoặc validation, không tự tạo ID mới làm sai dữ liệu đồng bộ. Phân loại field bắt buộc và field tùy chọn, chuyển DTO sang domain tại repository rồi render state lỗi phù hợp.

### 3. Missing field và null decode khác gì?

Với decodeIfPresent, cả key không tồn tại và giá trị JSON null thường trả nil. Với decode bắt buộc, thiếu key và null tạo lỗi khác nhau. Nếu business cần phân biệt (PATCH: thiếu nghĩa giữ nguyên, null nghĩa xóa), dùng custom decoding kiểm tra contains và decodeNil. Không dùng Optional một mình để đại diện ba trạng thái đó.

### Câu hỏi ôn tập bổ sung

**Struct có luôn nằm trên stack?**

Không. Vị trí allocation phụ thuộc compiler, capture, boxing, storage; value semantics mới là đặc tính cần nhớ.

**any và some có thay thế nhau?**

Không. some Protocol ẩn một kiểu cụ thể nhưng giữ identity type ổn định theo quy ước, compiler biết quan hệ kiểu ở phía phần triển khai; any Protocol lưu một existential có phần triển khai thay đổi lúc chạy. Với View `some View`, framework cần một kiểu kết quả đã ẩn; với DI nhiều phần triển khai repository, any có thể phù hợp.

**Codable và SwiftyJSON chọn gì?**

API quy ước ổn định ưu tiên Codable; JSON động có thể dùng SwiftyJSON/JSONSerialization và validate tại boundary.

**Generic constraint có thể dùng where?**

Có. Constraint nội tuyến như T: Decodable biểu diễn yêu cầu đơn giản; where hữu ích khi liên hệ associatedtype hoặc hai tham số generic, ví dụ T.Element == U.Element. Compiler kiểm tra quan hệ đó, bên gọi không cần cast Any. Dùng để biểu diễn quy ước thật, không làm signature phức tạp vô ích.

**Hashable có dùng hashValue làm persistent ID?**

Không. Swift hash không cam kết cùng kết quả giữa process/run; collision cũng có thể xảy ra. Hashable hỗ trợ lookup/equality trong collection, không phải business identity. Dùng remote ID/UUID được lưu bền hoặc key nghiệp vụ, bảo đảm equality và hash nhất quán.

## Bài thực hành

- Decode JSON có field optional, date sai format, field bắt buộc thiếu; assert lỗi. Viết generic repository và fake repository để test.
- Decode ba JSON: hợp lệ, thiếu field optional và field bắt buộc sai kiểu. In codingPath lỗi rồi viết assert cho cả ba tình huống.

**Bài trước:** [Any Object](any-object.md)

**Bài tiếp theo:** [Frame VS Bounds](frame-vs-bounds.md)
