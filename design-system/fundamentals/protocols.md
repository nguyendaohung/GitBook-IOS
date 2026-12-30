# Protocol

Trong dự án iOS, màn hình danh sách Watch Faces cần lấy dữ liệu. Hôm nay dữ liệu được lấy từ API, nhưng khi viết unit test ta muốn thay bằng dữ liệu có sẵn để không phụ thuộc server. Nếu ViewModel trực tiếp khởi tạo API client cụ thể, việc thay đổi nguồn dữ liệu sẽ khó hơn. Protocol giải quyết bài toán này bằng cách quy định thành phần cần làm gì, còn cách thực hiện được giao cho từng implementation (phần triển khai cụ thể).

## 1. Protocol là gì?

Protocol là tập requirement (yêu cầu về thuộc tính, phương thức, initializer...) mà kiểu conform (tuân theo) phải đáp ứng. Protocol không tự tạo instance và không mặc định chứa state. Struct, class, enum và actor có thể conform nếu đáp ứng yêu cầu và các quy tắc isolation của Swift.

```swift
protocol FaceRepository {
    func fetchTitles() throws -> [String]
}

struct LocalFaceRepository: FaceRepository {
    func fetchTitles() throws -> [String] {
        ["Ocean", "Night"]
    }
}

struct EmptyFaceRepository: FaceRepository {
    func fetchTitles() throws -> [String] { [] }
}
```

Hai repository có cách thực thi khác nhau, nhưng đều phải cung cấp fetchTitles đúng signature (chữ ký hàm). Swift không bắt buộc repository phải là class.

## 2. Property, method và initializer requirements

```swift
protocol FavoriteItem {
    var id: String { get }
    var isFavorite: Bool { get set }
    mutating func toggleFavorite()
}

struct Face: FavoriteItem {
    let id: String
    var isFavorite = false

    mutating func toggleFavorite() {
        isFavorite.toggle()
    }
}

var face = Face(id: "f1")
face.toggleFavorite()
print(face.isFavorite) // true
```

* get: bên gọi thông qua protocol có thể đọc. Kiểu conform được phép dùng let hoặc var, hoặc computed property chỉ đọc.
* get set: bên gọi có thể đọc và ghi; implementation cần hỗ trợ setter.
* mutating: cho phép method của value type sửa self/thuộc tính. Class conform một mutating requirement không viết mutating ở phần triển khai. Nếu requirement không mutating thì struct không thể đáp ứng bằng mutating method tương ứng.
* static: type-level requirement (yêu cầu ở cấp kiểu); có thể được đáp ứng bằng static hoặc class trong class phù hợp.

Protocol có thể yêu cầu init:

```swift
protocol Identified {
    init(id: String)
}

struct FaceID: Identified {
    let id: String
}

class ReferenceFace: Identified {
    let id: String

    required init(id: String) {
        self.id = id
    }
}
```

Với class không final, required giúp subclass tiếp tục đáp ứng initializer requirement. Xem [Initialization](initialization-inheritance.md).

## 3. Protocol extension và default implementation

```swift
protocol FaceFormatter {
    func title(for name: String) -> String
}

extension FaceFormatter {
    func title(for name: String) -> String {
        "Face: \(name)"
    }
}

struct DefaultFormatter: FaceFormatter {}

struct PremiumFormatter: FaceFormatter {
    func title(for name: String) -> String {
        "Premium: \(name)"
    }
}

let standard: any FaceFormatter = DefaultFormatter()
let premium: any FaceFormatter = PremiumFormatter()
print(standard.title(for: "Ocean")) // Face: Ocean
print(premium.title(for: "Ocean"))  // Premium: Ocean
```

Ở đây FaceFormatter yêu cầu title(for:). Default implementation (triển khai mặc định) được viết trong extension; nếu conforming type có implementation riêng đáp ứng requirement, lời gọi qua protocol sử dụng implementation đó.

Cần phân biệt với method chỉ được khai báo trong extension:

```swift
protocol Reporter {
    func report()
}

extension Reporter {
    func report() { print("Default report") }
    func detail() { print("Default detail") }
}

struct ConsoleReporter: Reporter {
    func report() { print("Console report") }
    func detail() { print("Console detail") }
}

let concrete = ConsoleReporter()
let abstract: any Reporter = concrete
concrete.detail() // Console detail
abstract.report() // Console report
abstract.detail() // Default detail
```

report là requirement; detail chỉ có trong extension nên khi gọi thông qua kiểu any Reporter, Swift chọn implementation của extension. Đây là khác biệt thường gặp giữa requirement dispatch và extension-only member. Nếu cần đa hình qua protocol cho detail, hãy khai báo nó trong protocol. Với class inheritance, còn cần chú ý conformance được thiết lập ở đâu; không giả định mọi subclass sẽ override default witness (triển khai được chọn để đáp ứng requirement).

## 4. Protocol inheritance, composition và class-bound protocol

Một protocol có thể kế thừa nhiều protocol khác. Protocol composition (kết hợp nhiều giao thức) yêu cầu một kiểu đáp ứng tất cả khả năng cần thiết mà không phải kế thừa nhiều class.

```swift
protocol Downloadable {
    func download()
}
protocol Shareable {
    func share()
}

struct WatchFaceItem: Downloadable, Shareable {
    func download() { print("Download") }
    func share() { print("Share") }
}

func export(_ item: any Downloadable & Shareable) {
    item.download()
    item.share()
}

export(WatchFaceItem())
```

Khi cần delegate (đối tượng nhận sự kiện) không giữ strong reference tới màn hình, giới hạn protocol bằng AnyObject:

```swift
protocol GalleryDelegate: AnyObject {
    func didSelectFace(id: String)
}

final class Gallery {
    weak var delegate: (any GalleryDelegate)?

    func select(id: String) {
        delegate?.didSelectFace(id: id)
    }
}
```

AnyObject là class constraint (ràng buộc kiểu tham chiếu class), cho phép khai báo weak. Không giới hạn mọi protocol bằng AnyObject nếu không cần reference semantics.

## 5. Sử dụng trong MVVM và kiểm thử

Tiếp tục ví dụ FaceRepository ở phần 1:

```swift
struct GalleryViewModel {
    let repository: any FaceRepository

    func load() throws -> [String] {
        try repository.fetchTitles()
    }
}

let vm = GalleryViewModel(repository: LocalFaceRepository())
let emptyVM = GalleryViewModel(repository: EmptyFaceRepository())

do {
    print(try vm.load())      // ["Ocean", "Night"]
    print(try emptyVM.load()) // []
} catch {
    print("Không tải được dữ liệu")
}
```

Đây là Dependency Injection (truyền dependency từ bên ngoài) qua initializer. Trong dự án thực tế repository có thể dùng async throws cho network. ViewModel chỉ phụ thuộc contract (quy ước hành vi) nên dễ test success, empty, failure bằng fake repository mà không cần mạng.

```text
ViewModel ----> FaceRepository (protocol)
                       ^
                       |
             +---------+---------+
             |                   |
        API repository       Fake repository
```

Protocol không tự động làm code clean. Nếu một hàm chỉ được dùng ở một nơi và không cần thay thế/test qua abstraction, chưa chắc cần tạo protocol. Đọc thêm [POP](pop.md) và [Dependency Injection](../design-patterns-architecture/dependency-injection.md).

## 6. associatedtype, any, some và generic

Protocol có associatedtype (kiểu liên quan do kiểu conform quyết định), ví dụ Repository có Entity. Generic constraint T: Protocol giữ được quan hệ kiểu; any Protocol là existential (giá trị có thể bao kiểu conform bất kỳ), còn some Protocol là opaque type (ẩn một kiểu cụ thể do phần triển khai lựa chọn). Không phải mọi method có Self/associatedtype đều gọi trực tiếp được trên existential. Ví dụ và phân tích chi tiết ở [Generics, Optional và Codable](generics-codable.md) và [Any Object](any-object.md). Cú pháp any có từ Swift 5.6; khả năng existential với associated types được mở rộng từ Swift 5.7.

## Kiểm tra kiến thức

**Câu 1: Protocol khác class abstract như thế nào?**

Protocol mô tả hành vi cần có và nhiều kiểu không liên quan có thể conform. Một class cha có thể chứa stored state, initializer và logic dùng chung; subclass chỉ kế thừa một class cha. Swift không có từ khóa abstract class như một số ngôn ngữ. Khi chỉ cần contract, protocol phù hợp; nếu cần chia sẻ identity và lifecycle, class inheritance có thể thích hợp.

**Câu 2: Tại sao protocol không khai báo stored property mặc định?**

Protocol chỉ quy định interface (giao diện cần cung cấp), còn dữ liệu phải do từng kiểu conform quản lý. Ví dụ var id: String { get } không bắt buộc lưu id trong bộ nhớ; implementation có thể tính id từ dữ liệu khác. Default computed property có thể viết trong extension.

**Câu 3: Method có trong extension nhưng không khai báo trong protocol có override được không?**

Kiểu conform có thể định nghĩa method trùng tên, nhưng gọi qua any Protocol vẫn chọn extension-only implementation. Muốn thay đổi hành vi đa hình qua protocol, khai báo method như requirement rồi có thể cung cấp default implementation.

**Câu 4: Vì sao interface của repository giúp unit test dễ hơn?**

ViewModel không trực tiếp khởi tạo network client. Test truyền fake repository trả dữ liệu cố định hoặc throw lỗi; qua đó kiểm tra state success/failure độc lập với server. Quan trọng là kiểm tra hành vi của ViewModel chứ không chỉ kiểm tra protocol có tồn tại.

**Bài thực hành:** Tạo một FaceRepository có success, empty và failure implementations. Inject lần lượt vào ViewModel và kiểm tra kết quả; sau đó chuyển fetch thành async throws khi đã học [Swift Concurrency](../multi-thread/async-await.md).

[Tài liệu Swift – Protocols](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/)

**Bài trước:** [OOP](oop.md)

**Bài tiếp theo:** [Extension](extensions.md)
