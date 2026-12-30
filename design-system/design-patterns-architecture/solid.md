# SOLID: năm nguyên tắc thiết kế

Giả sử một ViewController vừa tải danh sách, parse JSON, cache ảnh, xử lý quảng cáo và render UI. Thay đổi một yêu cầu khiến nhiều phần bị ảnh hưởng. SOLID cung cấp những câu hỏi để chia lại trách nhiệm và giảm coupling; không có nghĩa mỗi method phải thành class mới.

## Năm nguyên tắc nhìn từ một feature

| Nguyên tắc | Câu hỏi thiết kế |
| --- | --- |
| SRP – Single Responsibility | Type/module có một nhóm trách nhiệm nhất quán hay nhiều lý do độc lập để thay đổi? |
| OCP – Open/Closed | Thêm behavior mới có thể giữ ổn định code đang sử dụng không? |
| LSP – Liskov Substitution | Implementation thay thế có giữ contract và kỳ vọng của caller không? |
| ISP – Interface Segregation | Caller có bị phụ thuộc các method/property không sử dụng không? |
| DIP – Dependency Inversion | Tầng nghiệp vụ có phụ thuộc trực tiếp chi tiết API/database không? |

Đây là nguyên tắc thiết kế, không phải yêu cầu compiler. Áp dụng khi nó thực sự làm code dễ hiểu, dễ thay đổi, dễ test hơn.

## 1. SRP – Single Responsibility Principle

Một controller có thể dùng nhiều method mà vẫn chỉ có trách nhiệm trình bày một màn hình. Tuy nhiên, nếu nó gọi API, parse JSON, lưu DB và render, mỗi thay đổi backend hoặc storage lại buộc sửa UI. Hãy tách các responsibility có lý do thay đổi riêng.

```swift
protocol FaceRemoteSource {
    func fetchNames() async throws -> [String]
}
protocol FaceLocalStore {
    func save(_ names: [String]) async throws
}

struct SyncFaces {
    let remote: any FaceRemoteSource
    let local: any FaceLocalStore

    func execute() async throws {
        let names = try await remote.fetchNames()
        try await local.save(names)
    }
}
```

Remote source phụ trách HTTP/mapping, local store phụ trách persistence. SyncFaces điều phối đồng bộ; nó không phải class một method bắt buộc, mà là một trách nhiệm nghiệp vụ. Trong app thật, validate model trước save. Inject fake remote/local để test sync mà không cần mạng hoặc UI.

## 2. OCP – Open/Closed Principle

Nếu Gallery cần hỗ trợ nhiều loại preview (ảnh local và ảnh mạng), không nên để render service sửa switch lớn mỗi khi có một nguồn mới. Định nghĩa capability ổn định, sau đó thêm implementation tại nơi phối hợp dependency.

```swift
import Foundation

protocol PreviewSource {
    func load() async throws -> Data
}

struct PreviewLoader {
    let source: any PreviewSource
    func load() async throws -> Data {
        try await source.load()
    }
}
```

Thêm FilePreviewSource hoặc NetworkPreviewSource conform contract không cần sửa PreviewLoader. Ví dụ code cần Foundation import; các implementation cần kiểm tra lỗi. OCP không có nghĩa tuyệt đối không sửa code; sửa bug hoặc thiết kế lại contract khi yêu cầu đổi là bình thường. Đừng thêm abstraction chỉ vì giả định tương lai.

## 3. LSP – Liskov Substitution Principle

Giả sử Rectangle cho caller đặt width và height độc lập rồi tính area. Nếu Square kế thừa Rectangle nhưng buộc hai chiều luôn bằng nhau, đặt height = 7 rồi width = 5 trả area = 25 thay vì 35 như caller mong đợi. Quan hệ toán học is-a chưa đủ nếu behavior không thay thế được.

Tách contract chỉ mô tả điều chung thực sự cần: khả năng tính diện tích.

```swift
protocol AreaComputing { var area: Int { get } }

struct Rectangle: AreaComputing {
    let width: Int
    let height: Int
    var area: Int { width * height }
}
struct Square: AreaComputing {
    let edge: Int
    var area: Int { edge * edge }
}
```

Trong iOS, một CacheRepository conform protocol cần tôn trọng contract fetch/save, không trả dữ liệu giả thành công khi thực tế lỗi. LSP không yêu cầu implementation giống nhau; yêu cầu caller được bảo toàn kỳ vọng, precondition/postcondition và error semantics hợp lệ.

## 4. ISP – Interface Segregation Principle

Protocol quá rộng có thể buộc một consumer chỉ cần đọc dữ liệu phải implement save, delete, sync không dùng. Tách capability để type chỉ phụ thuộc vào hành vi cần thiết.

```swift
protocol FaceReading {
    func loadIDs() async throws -> [String]
}
protocol FaceWriting {
    func add(id: String) async throws
    func remove(id: String) async throws
}
```

Watch widget chỉ cần FaceReading; màn hình Edit dùng thêm FaceWriting. Tương tự, button chỉ tap không nên bị yêu cầu implement long press/double tap rỗng. Tuy nhiên, không tách mọi method thành một protocol nếu chúng thực sự là một contract gắn kết.

## 5. DIP – Dependency Inversion Principle

Business rule không nên import SDK database, network hoặc UI chỉ để thực hiện một phép điều phối. High-level module và low-level implementation phụ thuộc abstraction phù hợp; chi tiết triển khai tuân theo abstraction, không ngược lại.

```text
Mã nguồn: Feature/Domain -> FavoritesRepository (protocol)
                                    ^
                              Realm/CoreData implementation

Runtime: ViewModel -> UseCase -> concrete Repository được inject
```

Dependency Injection là cách đưa concrete object từ composition root vào UseCase/ViewModel. DIP là nguyên tắc về hướng dependency, DI là kỹ thuật cung cấp dependency; hai thuật ngữ không đồng nhất.

## Vận dụng trong MVVM + Clean Architecture

Một feature Favorites có View nhận action và render state, ViewModel điều phối nghiệp vụ, UseCase giữ rule, Repository abstraction mô tả contract còn Data implementation làm API/cache. Áp dụng SOLID tại boundary cần thiết, không biến một screen nhỏ thành hàng chục lớp.

[Đọc tiếp Dependency Injection](dependency-injection.md) · [Architecture và Design Pattern](architecture-vs-design-pattern.md)

## SOLID: vận dụng

SRP là một lý do thay đổi (actor/stakeholder), không phải chỉ một method. OCP ưu tiên extension point phù hợp, không cấm sửa code khi bug/requirement đổi. LSP subtype phải giữ contract/invariant/precondition/postcondition, không chỉ compile. ISP protocol nhỏ theo client needs. DIP dependency source hướng abstraction; DI là kỹ thuật cung cấp dependency, không đồng nghĩa DIP.

## Kiểm tra kiến thức

**SRP với ViewController 1000 dòng?**

Tách presentation/state, API/repository, navigation và reusable view theo lý do thay đổi; không chia file tùy tiện.

**OCP ví dụ?**

Payment/cache strategy protocol, thêm implementation mới mà caller không sửa switch liên tục; tránh abstraction khi chưa cần.

**LSP ví dụ vi phạm?**

Subtype làm method hợp lệ của base throw vì không hỗ trợ hành vi; tách protocol/contract đúng.

**ISP ví dụ?**

ReadOnlyRepository chỉ fetch, writer protocol riêng; view read-only không implement delete rỗng.

**DIP vs DI?**

DIP là nguyên tắc high/low-level phụ thuộc abstraction; DI inject concrete implementation qua initializer để thực hiện.

**Có phải SOLID luôn cần nhiều protocol?**

Không, cân bằng complexity, testability và khả năng thay đổi; tránh lớp chỉ forward.

## Bài thực hành

Chọn service đang có nhiều trách nhiệm, tách UI/data theo lý do thay đổi rồi viết fake repository; giải thích trade-off.

**Bài trước:** [Architecture, Design Pattern và Programming Paradigm](architecture-vs-design-pattern.md)

**Bài tiếp theo:** [Design Pattern: phân loại và cách lựa chọn](design-pattern/README.md)
