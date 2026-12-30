# SOLID: năm nguyên tắc thiết kế

SOLID (năm nguyên tắc thiết kế phần mềm) là tên viết tắt của năm nguyên tắc thiết kế phần mềm giúp chương trình dễ hiểu, dễ kiểm thử và dễ mở rộng. Ví dụ, một ViewController vừa xây giao diện, gọi API (giao diện giao tiếp giữa các thành phần/hệ thống), xử lý dữ liệu và lưu database sẽ rất khó sửa. Từng nguyên tắc dưới đây giúp chúng ta nhận ra nên tách trách nhiệm ở đâu và vì sao.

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

Một controller có thể dùng nhiều method mà vẫn chỉ có trách nhiệm trình bày một màn hình. Tuy nhiên, nếu nó gọi API, parse JSON (định dạng dữ liệu văn bản có cấu trúc), lưu DB và render, mỗi thay đổi backend (máy chủ cung cấp dữ liệu và nghiệp vụ) hoặc storage lại buộc sửa UI. Hãy tách các trách nhiệm có lý do thay đổi riêng.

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

Remote source phụ trách HTTP/mapping, local store phụ trách persistence (lưu dữ liệu bền qua vòng đời tiến trình). SyncFaces điều phối đồng bộ; nó không phải class một method bắt buộc, mà là một trách nhiệm nghiệp vụ. Trong app thật, validate model trước save. Inject fake remote/local để test sync mà không cần mạng hoặc UI.

## 2. OCP – Open/Closed Principle

Nếu Gallery cần hỗ trợ nhiều loại preview (ảnh local và ảnh mạng), không nên để render service sửa switch lớn mỗi khi có một nguồn mới. Định nghĩa capability ổn định, sau đó thêm phần triển khai tại nơi phối hợp dependency.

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

Thêm FilePreviewSource hoặc NetworkPreviewSource conform quy ước không cần sửa PreviewLoader. Ví dụ code cần Foundation (framework cung cấp dịch vụ hệ thống cơ bản) import; các phần triển khai cần kiểm tra lỗi. OCP (nguyên tắc mở rộng mà hạn chế sửa code có sẵn) không có nghĩa tuyệt đối không sửa code; sửa bug hoặc thiết kế lại quy ước khi yêu cầu đổi là bình thường. Đừng thêm abstraction (trừu tượng hóa) chỉ vì giả định tương lai.

## 3. LSP – Liskov Substitution Principle

Giả sử Rectangle cho bên gọi đặt width và height độc lập rồi tính area. Nếu Square kế thừa Rectangle nhưng buộc hai chiều luôn bằng nhau, đặt height = 7 rồi width = 5 trả area = 25 thay vì 35 như bên gọi mong đợi. Quan hệ toán học is-a chưa đủ nếu behavior không thay thế được.

Tách quy ước chỉ mô tả điều chung thực sự cần: khả năng tính diện tích.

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

Trong iOS, một CacheRepository conform protocol cần tôn trọng quy ước fetch/save, không trả dữ liệu giả thành công khi thực tế lỗi. LSP (nguyên tắc thay thế kiểu con) không yêu cầu phần triển khai giống nhau; yêu cầu bên gọi được bảo toàn kỳ vọng, precondition/postcondition và error semantics hợp lệ.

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

Watch widget chỉ cần FaceReading; màn hình Edit dùng thêm FaceWriting. Tương tự, button chỉ tap không nên bị yêu cầu implement long press/double tap rỗng. Tuy nhiên, không tách mọi method thành một protocol nếu chúng thực sự là một quy ước gắn kết.

## 5. DIP – Dependency Inversion Principle

Business rule (quy tắc nghiệp vụ) không nên import SDK (bộ công cụ và thư viện phát triển) database, network hoặc UI chỉ để thực hiện một phép điều phối. High-level module và low-level phần triển khai phụ thuộc abstraction phù hợp; chi tiết triển khai tuân theo abstraction, không ngược lại.

```text
Mã nguồn: Feature/Domain -> FavoritesRepository (protocol)
                                    ^
                              Realm/CoreData implementation

Runtime: ViewModel -> UseCase -> concrete Repository được inject
```

Dependency Injection (cấp dependency từ bên ngoài) là cách đưa concrete object từ composition root vào UseCase/ViewModel. DIP là nguyên tắc về hướng dependency, DI là kỹ thuật cung cấp dependency; hai thuật ngữ không đồng nhất.

## Vận dụng trong MVVM + Clean Architecture

Một feature Favorites có View nhận action và render state, ViewModel điều phối nghiệp vụ, UseCase giữ rule, Repository abstraction mô tả quy ước còn Data phần triển khai làm API/cache. Áp dụng SOLID tại boundary cần thiết, không biến một screen nhỏ thành hàng chục lớp.

[Đọc tiếp Dependency Injection](dependency-injection.md) · [Architecture và Design Pattern](architecture-vs-design-pattern.md)

## SOLID: vận dụng

SRP là một lý do thay đổi (actor/stakeholder), không phải chỉ một method. OCP ưu tiên extension point phù hợp, không cấm sửa code khi bug/requirement đổi. LSP subtype phải giữ contract/invariant/precondition/postcondition, không chỉ compile. ISP protocol nhỏ theo client needs. DIP dependency source hướng abstraction; DI là kỹ thuật cung cấp dependency, không đồng nghĩa DIP.

## Nhận ra thay đổi nghiệp vụ có thể làm code vỡ ở đâu

SOLID không phải quy định một class bao nhiêu dòng hoặc mỗi class phải có protocol. Hãy nghĩ về lý do thay đổi: payment UI, validation order, backend API và analytics có các reason to change khác nhau. Tách đúng nơi để thay payment provider không sửa mọi ViewController, dùng protocol nhỏ tại boundary, đồng thời giữ quy ước có thể thay thế.

## Kiểm tra kiến thức

### 1. SRP với ViewController 1000 dòng?

Số dòng chỉ là tín hiệu. Nếu VC cùng giữ UI layout, parsing JSON, cache, refresh token và payment validation thì nhiều lý do thay đổi. Tách API/repository, use case hoặc session owner, giữ VC render UI và chuyển intent. Không tách thành extension rời chỉ để file ngắn nếu trách nhiệm vẫn không đổi.

### 2. DIP vs DI?

Dependency Inversion Principle yêu cầu high-level policy không phụ thuộc trực tiếp detail, cả hai dựa vào abstraction phù hợp. Dependency Injection là cách cung cấp dependency từ bên ngoài, ví dụ initializer nhận FavoritesRepository. DI giúp thực hiện DIP nhưng inject concrete class vẫn có thể coupling; protocol không bắt buộc ở mọi nơi.

### 3. LSP ví dụ vi phạm?

Nếu repository quy ước hứa fetch() trả danh sách hoặc throws, phần triển khai fake không được tự crash với input hợp lệ hoặc bỏ qua quy tắc lỗi. Subtype phải giữ precondition/postcondition của quy ước để bên gọi thay thế mà không biết kiểu cụ thể. Interface cùng signature không tự bảo đảm LSP.

### Câu hỏi ôn tập bổ sung

**OCP ví dụ?**

Payment/cache strategy protocol, thêm phần triển khai mới mà bên gọi không sửa switch liên tục; tránh abstraction khi chưa cần.

**ISP ví dụ?**

ReadOnlyRepository chỉ fetch, writer protocol riêng; view read-only không implement delete rỗng.

**Có phải SOLID luôn cần nhiều protocol?**

Không, cân bằng complexity, khả năng kiểm thử và khả năng thay đổi; tránh lớp chỉ forward.

## Bài thực hành

Chọn service đang có nhiều trách nhiệm, tách UI/data theo lý do thay đổi rồi viết fake repository; giải thích trade-off.

**Bài trước:** [Architecture, Design Pattern và Programming Paradigm](architecture-vs-design-pattern.md)

**Bài tiếp theo:** [Design Pattern: phân loại và cách lựa chọn](design-pattern/README.md)
