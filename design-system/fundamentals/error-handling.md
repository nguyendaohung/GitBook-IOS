# Error Handling: throws, do-catch, try, try? và try!

Error Handling giúp một thao tác báo thất bại cho nơi gọi để chương trình có thể xử lý phù hợp, thay vì trả dữ liệu sai hoặc crash. Trong iOS, request API, đọc file, decode JSON và xác thực người dùng đều có thể thất bại.

Phần 1–6 giải thích cú pháp; phần 7–8 dành cho kiến thức nâng cao. Phần 9–11 áp dụng vào MVVM/Clean Architecture và kiểm thử. Ví dụ phần 1–8 có thể chạy trong Playground (các ví dụ chia số sau dùng lại divide/DivisionError ở phần 1).

## 1. Error, throw và throws

```swift
enum DivisionError: Error, Equatable {
    case divisionByZero
}

func divide(_ a: Double, by b: Double) throws -> Double {
    guard b != 0 else {
        throw DivisionError.divisionByZero
    }
    return a / b
}
```

| Từ khóa | Ý nghĩa |
| --- | --- |
| `Error` | Protocol mà kiểu lỗi cần tuân theo. Enum là cách thông dụng để mô tả các lỗi khác nhau. |
| `throws` | Khai báo hàm **có thể** ném lỗi; không có nghĩa lần nào gọi cũng thất bại. |
| `throw` | Ném một lỗi cụ thể và kết thúc luồng chạy bình thường của hàm tại vị trí đó. |

Ví dụ `divide(8, by: 2)` tính được 4; nếu số chia bằng 0, hàm ném `DivisionError.divisionByZero` và bỏ qua `return a / b`. Trong dự án, dùng custom error khi caller cần biết nguyên nhân cụ thể, chẳng hạn mật khẩu rỗng, file không đọc được hoặc API từ chối.

## 2. do-catch và try

`try` đánh dấu biểu thức có thể throw; **không tự xử lý lỗi**. `do-catch` là nơi bắt lỗi và quyết định nên làm gì.

```swift
for divisor in [2.0, 0.0] {
    do {
        let value = try divide(8, by: divisor)
        print(value) // Chỉ chạy nếu thành công
    } catch DivisionError.divisionByZero {
        print("Không thể chia cho 0")
    } catch {
        print("Lỗi khác:", error)
    }
    print("Tiếp tục")
}
// 4.0
// Tiếp tục
// Không thể chia cho 0
// Tiếp tục
```

```text
try divide(...)
  ├─ Thành công → tiếp tục phần còn lại trong do
  └─ Throw      → bỏ qua phần còn lại, chạy catch phù hợp
                      ↓
              Tiếp tục sau do-catch
```

Nếu cần nhiều `catch`, đặt các trường hợp cụ thể trước và catch tổng quát sau. Khi một hàm chưa có đủ thông tin để xử lý, truyền lỗi cho caller bằng `throws`:

```swift
func halfOf(_ a: Double, dividedBy b: Double) throws -> Double {
    try divide(a, by: b) / 2
}
```

Ví dụ Repository nhận lỗi từ APIClient: nếu không thể phục hồi hoặc chuyển thành lỗi nghiệp vụ, cứ truyền lên UseCase/ViewModel. Không bắt lỗi chỉ để in hoặc trả dữ liệu giả thành công. Lỗi runtime như force unwrap nil, truy cập mảng ngoài phạm vi, `fatalError` hay `try!` thất bại không phải Error throwing mà do-catch có thể bắt.

## 3. try, try? và try! giống và khác nhau

Cả ba gọi một biểu thức throwing; điểm khác nhau là điều xảy ra khi biểu thức thất bại.

| Cú pháp | Khi thành công | Khi thất bại | Dùng trong dự án |
| --- | --- | --- | --- |
| `try` | Giá trị đúng kiểu trả về | Truyền Error đến catch hoặc caller | Mặc định cho API, decode JSON, lưu database, xử lý thanh toán. |
| `try?` | Optional chứa kết quả; giữ Optional nếu đã có | nil, mất nguyên nhân lỗi | Đọc cache tùy chọn hoặc parse phần dữ liệu phụ có fallback an toàn. |
| `try!` | Giá trị đúng kiểu trả về | Runtime trap (crash) | Hiếm khi dùng; chỉ khi điều kiện không lỗi được bảo đảm. |

### try – giữ nguyên lỗi

Tải hồ sơ người dùng, giải mã JSON hoặc lưu database: dùng `try` hay `try await` để caller biết nguyên nhân thất bại, như mất mạng, hết phiên hoặc dữ liệu sai schema. Phần 2 đã minh họa do-catch và propagation.

### try? – chuyển lỗi thành nil

```swift
let a = try? divide(10, by: 2) // Optional(5.0)
let b = try? divide(10, by: 0) // nil
let fallback = b ?? 0         // 0 (minh họa Optional)
```

Đọc ảnh cache là ví dụ phù hợp: cache không có hoặc bị hỏng đều có thể tải lại ảnh. Không dùng fallback 0 khi lỗi tải số dư hay thao tác nghiệp vụ.

### try! – khẳng định rằng không có lỗi

```swift
// Input cố định, chỉ để minh họa cú pháp:
let fixedValue = try! divide(10, by: 2) // 5.0
// try! divide(10, by: 0) sẽ crash nếu được chạy.
```

Tránh try! với network, file hoặc dữ liệu động. Ngay cả với fixture cố định trong test, thường ưu tiên hàm test throws để test báo lỗi rõ ràng thay vì làm crash process.

Nếu hàm đã trả Optional, từ Swift 5 `try?` không bọc thêm lớp Optional. Vì nil hợp lệ và lỗi throwing đều có thể trở thành nil, dùng `try` khi cần phân biệt hai trường hợp.

## 4. Result là gì? Khác throws như thế nào?

`Result<Success, Failure>` lưu một trong hai giá trị: `.success(value)` hoặc `.failure(error)`. Kiểu Failure tuân Error. Khác throws, lỗi trong Result là một **giá trị**, không tự chuyển luồng thực thi.

```swift
func divideResult(_ a: Double, by b: Double)
    -> Result<Double, DivisionError> {
    guard b != 0 else {
        return .failure(.divisionByZero)
    }
    return .success(a / b)
}

let result = divideResult(10, by: 2)

switch result {
case .success(let value):
    print(value) // 5.0
case .failure(let error):
    print(error)
}
```

| throws / async throws | Result |
| --- | --- |
| Gọi bằng try hoặc try await, dùng do-catch nếu xử lý tại chỗ. | Nhận Result rồi switch, lưu lại hoặc gọi get(). |
| Ưu tiên hàm đồng bộ/async trả một giá trị (APIClient, Repository, UseCase). | Phù hợp với callback SDK cũ, lưu kết quả từng tác vụ hoặc truyền kết quả sang thành phần khác. |
| Khi throw, các lệnh tiếp theo trong scope không chạy bình thường. | .failure không tự throw; phải xử lý hoặc chuyển đổi. |

Ví dụ callback nhận Result (dùng lại hàm divideResult; callback dưới đây gọi đồng bộ để dễ quan sát cả hai nhánh):

```swift
func divideWithCompletion(
    _ a: Double,
    by b: Double,
    completion: (Result<Double, DivisionError>) -> Void
) {
    completion(divideResult(a, by: b))
}

divideWithCompletion(8, by: 0) { result in
    switch result {
    case .success(let value): print(value)
    case .failure(let error): print(error) // divisionByZero
    }
}
```

Với callback thực sự được giữ để gọi sau, tham số cần `@escaping`. Với API dùng async/await mới, thường chọn async throws. Chuyển callback sang async đã có ví dụ continuation trong [Async/Await](../multi-thread/async-await.md); cần đảm bảo callback kết thúc đúng một lần.

Chuyển đổi giữa hai cách:

```swift
// throws → Result
let captured: Result<Double, Error> = Result {
    try divide(10, by: 0)
}

// Result → throws (get() trả success hoặc throw failure)
do {
    let value = try captured.get()
    print(value)
} catch {
    print(error) // divisionByZero
}
```

Không cần vừa throws vừa trả Result nếu một cơ chế đã mô tả đủ kết quả. Ngoài ra Result không thay cho UI State vì giao diện còn có loading, idle hoặc dữ liệu cache.

## 5. Optional khác Error

`Int("abc")` trả nil. Optional nói rằng **có thể không có giá trị**, không chỉ rõ vì sao. Ví dụ ảnh đại diện không được thiết lập là Optional hợp lệ, không nhất thiết phải throw. Nếu đăng ký tài khoản cần báo chính xác email rỗng, sai định dạng hay đã tồn tại, dùng một kiểu lỗi có case tương ứng. Lựa chọn dựa vào ý nghĩa nghiệp vụ, không phải cứ nil là lỗi.

## 6. defer – giải phóng tài nguyên khi rời scope

`defer` chạy khi rời scope đã đăng ký, kể cả return hoặc throw thông thường. Ví dụ đọc tệp nhỏ:

```swift
import Foundation

func readSmallFile(at url: URL) throws -> Data {
    let handle = try FileHandle(forReadingFrom: url)
    defer {
        // Chỉ đọc: cố đóng handle; không che lỗi đọc nếu có.
        try? handle.close()
    }
    return try handle.readToEnd() ?? Data()
}
```

Nếu mở file thất bại, defer chưa được đăng ký. Sau khi mở thành công, handle được đóng dù đọc thành công hay throw. Với thao tác ghi cần xác nhận lỗi close/flush, xử lý rõ ràng thay vì nuốt lỗi bằng try?. Ví dụ dùng cho file nhỏ, không thực hiện I/O nặng trên MainActor. Nhiều defer cùng scope chạy theo thứ tự ngược lúc đăng ký; không dựa vào defer khi process bị kill hoặc runtime trap.

## 7. rethrows và Typed Throws

### rethrows – truyền lỗi từ closure

Dùng khi viết helper nhận throwing closure và chỉ có thể throw theo quy tắc phụ thuộc vào lỗi của closure đó. Caller không cần try nếu closure không throw.

```swift
func transform<T, U>(
    _ value: T,
    using operation: (T) throws -> U
) rethrows -> U {
    try operation(value)
}

let doubled = transform(5) { $0 * 2 }
print(doubled) // 10, không cần try

do {
    // Dùng lại divide ở phần 1.
    let answer = try transform(10.0) { value in
        try divide(value, by: 0)
    }
    print(answer)
} catch {
    print(error) // divisionByZero
}
```

Ứng dụng thường gặp là helper transform/map một tập dữ liệu. Nếu bản thân helper có thể tự thất bại vì gọi API, đọc file hoặc kiểm tra dữ liệu độc lập với closure, dùng throws thay vì rethrows.

### Typed Throws – giới hạn kiểu lỗi từ Swift 6

`throws(AgeError)` cho compiler biết hàm chỉ được ném AgeError.

```swift
enum AgeError: Error, Equatable {
    case invalidFormat
    case outOfRange
}

func parseAge(_ input: String) throws(AgeError) -> Int {
    guard let age = Int(input) else {
        throw .invalidFormat
    }
    guard (0...130).contains(age) else {
        throw .outOfRange
    }
    return age
}

do {
    let age = try parseAge("abc")
    print(age)
} catch {
    print(error) // invalidFormat
}
```

Dùng cho một contract nhỏ, hữu hạn, ví dụ bộ kiểm tra tuổi hoặc hàm tính toán nội bộ. Với APIClient gọi URLSession, JSONDecoder và SDK, throws thông thường là lựa chọn linh hoạt; typed throws yêu cầu map mọi lỗi ra ngoài về kiểu đã khai báo. Cần Swift 6/toolchain phù hợp cho ví dụ này; các ví dụ khác dùng throws thông thường. Result có Failure cụ thể vẫn phù hợp khi phải lưu chính giá trị kết quả.

## 8. Error, NSError, LocalizedError và CustomNSError

### Error với associated value

Enum Error có thể chứa thêm dữ liệu liên quan. `LocalizedError` cung cấp thông báo thân thiện thông qua Foundation, không tự dịch ngôn ngữ.

```swift
import Foundation

enum UploadError: LocalizedError {
    case fileTooLarge(maxMB: Int)
    case unsupportedFormat

    var errorDescription: String? {
        switch self {
        case .fileTooLarge(let maxMB):
            return "Tệp vượt quá giới hạn \(maxMB) MB."
        case .unsupportedFormat:
            return "Định dạng tệp không được hỗ trợ."
        }
    }

    var recoverySuggestion: String? {
        switch self {
        case .fileTooLarge:
            return "Chọn tệp nhỏ hơn."
        case .unsupportedFormat:
            return "Chọn tệp có định dạng được hỗ trợ."
        }
    }
}

let uploadError: Error = UploadError.fileTooLarge(maxMB: 10)
print(uploadError.localizedDescription) // Tệp vượt quá giới hạn 10 MB.
```

Dùng LocalizedError khi lỗi cần thông báo/gợi ý khắc phục. App đa ngôn ngữ đưa message vào String Catalog hoặc NSLocalizedString. Luồng nghiệp vụ phân nhánh theo enum case hoặc code, không so chuỗi localizedDescription vì chuỗi thay đổi theo ngôn ngữ.

### NSError – làm việc với Foundation và Objective-C SDK

NSError biểu diễn lỗi bằng domain (nhóm), code (mã) và userInfo (dữ liệu phụ). Kiểu Error có thể bridge sang NSError. Ví dụ SDK trả lỗi URLSession:

```swift
import Foundation

let urlError = URLError(.timedOut)
let nsError = urlError as NSError

print(nsError.domain) // NSURLErrorDomain
print(nsError.code)   // -1001

func isTimeout(_ error: Error) -> Bool {
    let ns = error as NSError
    return ns.domain == NSURLErrorDomain
        && ns.code == URLError.Code.timedOut.rawValue
}
```

Phải kiểm cả domain lẫn code nếu nhận NSError; cùng code khác domain có thể có ý nghĩa khác. Khi biết lỗi là URLError, dùng `(error as? URLError)?.code == .timedOut`. Dùng CustomNSError nếu cần mã/domain ổn định khi giao tiếp Objective-C:

```swift
import Foundation

enum StorageError: Int, CustomNSError {
    case cannotRead = 1
    case cannotWrite = 2

    static var errorDomain: String {
        "com.example.app.storage"
    }

    var errorCode: Int { rawValue }
}

let storageNSError = StorageError.cannotRead as NSError
print(storageNSError.domain, storageNSError.code) // com.example.app.storage 1
```

Không tự hiện raw userInfo/body lên UI hoặc log token, URL chứa secret, thông tin khách. Chỉ ghi loại lỗi, mã an toàn và request ID khi cần điều tra.

## 9. Error Propagation và Error Mapping trong dự án thực tế

### Một lỗi đi qua những tầng nào?

Ví dụ màn hình chi tiết sản phẩm trong app thương mại điện tử.

```text
Request: View → ViewModel → UseCase → Repository → APIClient → Backend
Response/lỗi: APIClient → Repository → UseCase → ViewModel → View

Mất mạng: APIError.transport(.notConnectedToInternet)
    ↓ Repository: ProductError.offline
    ↓ UseCase: truyền lỗi
    ↓ ViewModel: .failed(message, canRetry: true)
    ↓ View: thông báo + Thử lại
```

| Tầng | Trách nhiệm |
| --- | --- |
| Backend | Kiểm quyền và nghiệp vụ; trả status, machine-readable code và request ID. |
| APIClient | Phân loại transport, HTTP status và decoding. |
| Repository | Map lỗi kỹ thuật thành lỗi domain (nghiệp vụ). |
| UseCase | Kiểm điều kiện nghiệp vụ; xử lý nếu có cách phục hồi, nếu không truyền lỗi. |
| ViewModel | Chuyển lỗi thành UI State và hành động phù hợp. |
| View/Coordinator | Render state hoặc điều hướng; không xử lý raw HTTP response. |

**Propagation** là truyền Error qua try/throws; **Mapping** là chuyển kiểu lỗi ở ranh giới tầng. Lỗi 404 có thể được map thành ProductError.notFound, trong khi UseCase chỉ truyền lỗi đó lên ViewModel. Không để từng tầng tự hiện alert.

Đọc [Networking](../networking/api-client.md) và [MVVM](../design-patterns-architecture/architectures/mvvm.md) nếu cần học toàn bộ pipeline và state ownership.

### 9.1. Thống nhất error contract với Backend

GET /products/42 giả định 200 + JSON sản phẩm khi thành công; 409 khi sản phẩm không còn khả dụng, với envelope sau:

```json
{
  "code": "PRODUCT_UNAVAILABLE",
  "requestId": "req-123"
}
```

Đây là contract minh họa. 404 là không tìm thấy; 403 là thiếu quyền; 500/502/503/504 có thể là lỗi tạm thời tùy service; 200 với JSON sai schema là lỗi dữ liệu. Nếu Backend quy định business error trong HTTP 200, phải decode success/error envelope theo contract. Không so sánh chuỗi message của server để phân nhánh.

### 9.2. APIClient – phân biệt lỗi kỹ thuật

Các đoạn 9.2–9.5 và 10.2 là một ví dụ nối tiếp, đặt trong cùng module (Swift 5.7+; iOS 15+). Tách file theo tầng nếu triển khai thật. API GET đọc sản phẩm, không triển khai auth/refresh tại đây.

```swift
import Foundation

struct ProductDTO: Decodable, Sendable {
    let id: Int
    let name: String
}

struct APIErrorBody: Decodable {
    let code: String
}

enum APIError: Error {
    case transport(URLError.Code)
    case invalidResponse
    case http(status: Int, code: String?)
    case invalidPayload
}

protocol ProductRemote: Sendable {
    func fetchProduct(id: Int) async throws -> ProductDTO
}

struct ProductAPI: ProductRemote {
    let baseURL: URL
    let session: URLSession

    func fetchProduct(id: Int) async throws -> ProductDTO {
        let url = baseURL
            .appendingPathComponent("products")
            .appendingPathComponent(String(id))

        let result: (Data, URLResponse)
        do {
            result = try await session.data(from: url)
        } catch let error as URLError {
            if error.code == .cancelled || Task.isCancelled {
                throw CancellationError()
            }
            throw APIError.transport(error.code)
        }
        try Task.checkCancellation()

        let (data, response) = result
        guard let http = response as? HTTPURLResponse else {
            throw APIError.invalidResponse
        }
        guard (200..<300).contains(http.statusCode) else {
            // Chỉ dùng try? cho envelope lỗi phụ:
            // không parse được vẫn giữ HTTP status để xử lý.
            let body = try? JSONDecoder().decode(APIErrorBody.self, from: data)
            throw APIError.http(
                status: http.statusCode, code: body?.code
            )
        }

        do {
            return try JSONDecoder().decode(ProductDTO.self, from: data)
        } catch is DecodingError {
            throw APIError.invalidPayload
        }
    }
}
```

URLSession có thể throw lỗi transport; HTTP 404/500 cần kiểm status riêng. `try?` chỉ dùng với error envelope phụ để vẫn giữ status nếu body không parse được. Endpoint này luôn cần JSON sản phẩm khi thành công; 204 với body rỗng sẽ thành invalidPayload. Cancellation không phải lỗi mạng thông thường.

### 9.3. Repository – chuyển lỗi kỹ thuật thành lỗi domain

```swift
struct Product: Sendable, Equatable {
    let id: Int
    let name: String
}

enum ProductError: Error, Equatable {
    case invalidID
    case offline
    case timeout
    case notFound
    case unavailable
    case forbidden
    case serverUnavailable
    case invalidData
    case unexpected
}

struct ProductRepository: Sendable {
    let remote: any ProductRemote

    func getProduct(id: Int) async throws -> Product {
        let dto: ProductDTO
        do {
            dto = try await remote.fetchProduct(id: id)
        } catch {
            if Task.isCancelled || error is CancellationError ||
                (error as? URLError)?.code == .cancelled {
                throw CancellationError()
            }
            if let apiError = error as? APIError {
                if case .transport(.cancelled) = apiError {
                    throw CancellationError()
                }
                throw map(apiError)
            }
            // Ghi diagnostics đã lọc nếu cần.
            throw ProductError.unexpected
        }
        try Task.checkCancellation()
        guard dto.id == id else { throw ProductError.invalidData }
        return Product(id: dto.id, name: dto.name)
    }

    private func map(_ error: APIError) -> ProductError {
        switch error {
        case .transport(let code):
            switch code {
            case .notConnectedToInternet, .networkConnectionLost:
                return .offline
            case .timedOut:
                return .timeout
            default:
                return .unexpected
            }

        case .http(let status, let code):
            if status == 403 { return .forbidden }
            if status == 404 { return .notFound }
            if status == 409 && code == "PRODUCT_UNAVAILABLE" {
                return .unavailable
            }
            if [500, 502, 503, 504].contains(status) {
                return .serverUnavailable
            }
            return .unexpected

        case .invalidResponse, .invalidPayload:
            return .invalidData
        }
    }
}
```

Repository đổi APIError sang ProductError để phần nghiệp vụ không phụ thuộc HTTP framework; DTO phải có ID khớp yêu cầu. Nếu gặp lỗi chưa biết, fallback sang unexpected và ghi diagnostics phù hợp đã lọc. Giữ ý nghĩa cancellation; không catch rồi map mọi thứ thành lỗi mạng.

### 9.4. UseCase – chỉ bắt lỗi khi có mục đích

```swift
struct GetProductUseCase: Sendable {
    let repository: ProductRepository

    func execute(id: Int) async throws -> Product {
        guard id > 0 else {
            throw ProductError.invalidID
        }
        return try await repository.getProduct(id: id)
    }
}
```

UseCase kiểm ID trước khi gọi Repository. Không cần catch chỉ để throw lại lỗi cũ. Chỉ phục hồi nếu nghiệp vụ cho phép, ví dụ dùng cache được đánh dấu là dữ liệu cũ. Không biến lỗi thành thành công giả.

### 9.5. ViewModel – biểu diễn lỗi dưới dạng UI State

```swift
import Combine
import Foundation

@MainActor
final class ProductViewModel: ObservableObject {
    enum State: Equatable {
        case idle
        case loading
        case loaded(Product)
        case failed(message: String, canRetry: Bool)
    }

    @Published private(set) var state: State = .idle
    private let useCase: GetProductUseCase
    private var generation = UUID()

    init(useCase: GetProductUseCase) {
        self.useCase = useCase
    }

    func load(id: Int) async {
        guard !Task.isCancelled else { return }
        let current = UUID()
        generation = current
        state = .loading

        do {
            let product = try await useCase.execute(id: id)
            try Task.checkCancellation()
            guard current == generation else { return }
            state = .loaded(product)
        } catch {
            guard current == generation else { return }
            if Task.isCancelled || error is CancellationError {
                state = .idle
                return
            }

            let domainError = error as? ProductError ?? .unexpected
            state = presentation(for: domainError)
        }
    }

    private func presentation(for error: ProductError) -> State {
        switch error {
        case .offline:
            return .failed(message: "Kiểm tra kết nối mạng.",
                           canRetry: true)
        case .timeout, .serverUnavailable:
            return .failed(message: "Tạm thời không tải được sản phẩm.",
                           canRetry: true)
        case .notFound, .unavailable:
            return .failed(message: "Sản phẩm không còn khả dụng.",
                           canRetry: false)
        case .forbidden:
            return .failed(message: "Bạn không có quyền xem.",
                           canRetry: false)
        case .invalidID, .invalidData, .unexpected:
            return .failed(message: "Không thể hiển thị sản phẩm.",
                           canRetry: false)
        }
    }
}
```

`@MainActor` bảo vệ cập nhật state UI. Mỗi lần load gắn generation để bỏ qua phản hồi cũ. Khi task bị cancel không hiện Alert; request mới vẫn có state riêng. Generation không tự hủy request cũ; caller phải quản lý vòng đời task.

View SwiftUI chỉ render State và tạo lại task khi Retry hoặc đổi sản phẩm:

```swift
import SwiftUI

@MainActor
struct ProductView: View {
    @ObservedObject var model: ProductViewModel
    let productID: Int
    @State private var attempt = 0

    init(model: ProductViewModel, productID: Int) {
        self._model = ObservedObject(wrappedValue: model)
        self.productID = productID
    }

    private struct LoadKey: Equatable {
        let id: Int
        let attempt: Int
    }

    var body: some View {
        Group {
            switch model.state {
            case .idle:
                Text("Chưa tải dữ liệu")
            case .loading:
                ProgressView()
            case .loaded(let product):
                Text(product.name)
            case .failed(let message, let canRetry):
                VStack {
                    Text(message)
                    if canRetry {
                        Button("Thử lại") { attempt += 1 }
                    }
                }
            }
        }
        .task(id: LoadKey(id: productID, attempt: attempt)) {
            await model.load(id: productID)
        }
    }
}
```

Ở parent, tạo ProductAPI với baseURL đã cấu hình và URLSession, tiêm vào ProductRepository → GetProductUseCase → ProductViewModel (sở hữu bằng `@StateObject`); truyền ViewModel vào ProductView. `.task(id:)` quản lý cancellation khi key đổi hoặc View rời màn hình. UIKit có thể triển khai cùng state bằng binding trong ViewController. Với danh sách đang refresh, có thể giữ dữ liệu cũ và state lỗi refresh riêng.

## 10. Cancellation, Retry và Global Error Handling

`async throws` kết hợp hai khả năng độc lập: thao tác có thể suspend và có thể throw. Gọi bằng `try await`; hàm async throws bao ngoài có thể truyền lỗi, còn ViewModel thường catch để cập nhật State.

### 10.1. Cancellation không phải lỗi nghiệp vụ

Khi người dùng rời màn hình hoặc đổi query tìm kiếm, gọi cancel phù hợp với vòng đời task. Hủy là cooperative: task phải tôn trọng yêu cầu; `Task.checkCancellation()` throw CancellationError, URLSession có thể trả URLError.cancelled. Ví dụ phần 9 giữ cả hai dấu hiệu và kiểm generation trước khi render. Hủy client không đồng nghĩa một giao dịch đã gửi tới Backend được đảo ngược.

Đọc [Async/Await](../multi-thread/async-await.md) và [Structured Concurrency](../multi-thread/structured-concurrency.md) để hiểu vòng đời task, actor và cách hủy callback.

### 10.2. Retry có giới hạn

Ví dụ helper dùng trước khi Repository map APIError, **chỉ cho GET đọc an toàn**. Tối đa 3 lần gọi (1 lần gốc + 2 lần retry), chỉ retry timeout/đứt kết nối giữa chừng, chờ 0,5 rồi 1 giây.

```swift
func retryRead<T: Sendable>(
    sleep: @Sendable (UInt64) async throws -> Void = {
        try await Task.sleep(nanoseconds: $0)
    },
    operation: @Sendable () async throws -> T
) async throws -> T {
    let delays: [UInt64] = [500_000_000, 1_000_000_000]
    var retryCount = 0

    while true {
        try Task.checkCancellation()
        do {
            let value = try await operation()
            try Task.checkCancellation()
            return value
        } catch {
            try Task.checkCancellation()
            guard retryCount < delays.count,
                  let apiError = error as? APIError,
                  case .transport(let code) = apiError,
                  code == .timedOut || code == .networkConnectionLost
            else {
                throw error
            }

            let delay = delays[retryCount]
            retryCount += 1
            try await sleep(delay)
        }
    }
}
```

Ví dụ gọi trong data source: `let dto = try await retryRead { try await api.fetchProduct(id: 42) }` với api là ProductAPI đã khởi tạo. sleep có thể được thay bằng fake khi test, và Task.sleep không block thread. Không retry nếu task hủy, decode sai hoặc thiếu quyền.

| Tình huống thực tế | Cách xử lý |
| --- | --- |
| GET timeout | Retry giới hạn hoặc cho người dùng thử lại. |
| Mất mạng hoàn toàn | Chờ kết nối hoặc nút Retry, không gọi liên tục. |
| 403 / 404 / JSON sai | Không tự retry vì không giải quyết nguyên nhân. |
| POST tạo đơn hàng/chuyển tiền timeout | Tra cứu lệnh gốc; chỉ retry theo idempotency contract, không tự tạo lệnh mới. |

Production còn cần tổng thời gian retry, backoff + jitter và Retry-After với 429/503 theo contract; xem [Networking](../networking/api-client.md). Mẫu trên không xử lý 429/503 tự động.

### 10.3. Global Error Handling – lỗi chung toàn app

Lỗi form, lỗi sản phẩm hoặc mất mạng thuộc màn hình đang xử lý. Chỉ đưa trạng thái thực sự ảnh hưởng toàn ứng dụng tới thành phần chung.

```text
API lỗi → phân loại tại tầng phù hợp
  ├─ Thiếu quyền, 404, dữ liệu sai → ViewModel hiện state tại màn hình
  ├─ Mất mạng → state offline/retry; banner chung nếu thực sự cần
  └─ Auth failure theo contract → SessionManager
       ├─ Access token hết hạn → phối hợp refresh token / retry an toàn
       ├─ Refresh lỗi tạm thời (timeout/5xx) → phục hồi theo policy
       └─ Backend xác nhận phiên bị thu hồi/hết hiệu lực
            → dọn phiên đúng account → event sessionEnded
            → Root Coordinator / root View điều hướng một lần
```

SessionManager xử lý refresh/phiên; Root Coordinator điều hướng một lần khi Backend xác nhận phiên đã kết thúc. Không logout chỉ vì refresh bị timeout/5xx; không refresh để tự tăng quyền khi nhận 403. Xem [Authentication và Security](../ios-system-frameworks/authentication-security.md) về refresh rotation, single-flight và logout. Không tạo một global Alert cho mọi Error.

## 11. Kiểm thử Error Handling

Test cần kiểm **đúng loại lỗi và đúng hành vi**. Dùng fake remote, không gọi API thật. Các code sau đặt trong XCTest target; import module app thật trong Xcode bằng `@testable import TenModuleApp` (thay tên module).

```swift
import Foundation
import XCTest

struct StubProductRemote: ProductRemote {
    let result: Result<ProductDTO, APIError>

    func fetchProduct(id: Int) async throws -> ProductDTO {
        try result.get()
    }
}

struct CancelledProductRemote: ProductRemote {
    func fetchProduct(id: Int) async throws -> ProductDTO {
        throw CancellationError()
    }
}

final class ProductErrorTests: XCTestCase {
    func testDivisionByZero() {
        XCTAssertThrowsError(try divide(8, by: 0)) { error in
            XCTAssertEqual(
                error as? DivisionError, DivisionError.divisionByZero
            )
        }
    }

    func test404MapsToNotFound() async {
        let remote = StubProductRemote(
            result: .failure(.http(status: 404, code: nil))
        )
        let repository = ProductRepository(remote: remote)

        do {
            _ = try await repository.getProduct(id: 42)
            XCTFail("Expected ProductError.notFound")
        } catch {
            XCTAssertEqual(error as? ProductError, ProductError.notFound)
        }
    }

    @MainActor
    func testOfflineAllowsRetry() async {
        let remote = StubProductRemote(
            result: .failure(.transport(.notConnectedToInternet))
        )
        let model = ProductViewModel(
            useCase: GetProductUseCase(
                repository: ProductRepository(remote: remote)
            )
        )

        await model.load(id: 42)
        XCTAssertEqual(model.state, .failed(
            message: "Kiểm tra kết nối mạng.", canRetry: true
        ))
    }

    @MainActor
    func testCancellationDoesNotShowError() async {
        let model = ProductViewModel(
            useCase: GetProductUseCase(
                repository: ProductRepository(
                    remote: CancelledProductRemote()
                )
            )
        )
        await model.load(id: 42)
        XCTAssertEqual(model.state, .idle)
    }
}
```

XCTAssertThrowsError dùng cho hàm đồng bộ. Hàm async dùng do-catch trong test và XCTFail nếu đáng lẽ phải fail nhưng lại thành công. Test cancellation dùng fake kiểm việc truyền lỗi không hiện state failed; kiểm hủy task thực sự, stale request và lifecycle bằng test riêng có dữ liệu điều khiển.

Test retry dùng fake actor, thay sleep bằng closure rỗng để không phụ thuộc thời gian thật:

```swift
actor FlakyRead {
    private(set) var calls = 0
    let failuresBeforeSuccess: Int

    init(failuresBeforeSuccess: Int) {
        self.failuresBeforeSuccess = failuresBeforeSuccess
    }

    func run() throws -> Int {
        calls += 1
        if calls <= failuresBeforeSuccess {
            throw APIError.transport(.timedOut)
        }
        return 42
    }
}

final class RetryReadTests: XCTestCase {
    func testSuccessOnThirdAttempt() async throws {
        let fake = FlakyRead(failuresBeforeSuccess: 2)
        let value = try await retryRead(sleep: { _ in }) {
            try await fake.run()
        }
        XCTAssertEqual(value, 42)
        let calls = await fake.calls
        XCTAssertEqual(calls, 3)
    }

    func testStopsAfterThirdFailure() async {
        let fake = FlakyRead(failuresBeforeSuccess: 10)
        do {
            _ = try await retryRead(sleep: { _ in }) {
                try await fake.run()
            }
            XCTFail("Expected timeout")
        } catch {
            guard let apiError = error as? APIError,
                  case .transport(.timedOut) = apiError else {
                XCTFail("Expected APIError.transport(.timedOut)")
                return
            }
        }
        let calls = await fake.calls
        XCTAssertEqual(calls, 3)
    }
}
```

Hai test xác nhận lần thứ ba có thể thành công, nhưng nếu tiếp tục timeout thì không có lần thứ tư.

| Ca cần kiểm thêm | Kỳ vọng |
| --- | --- |
| 200 JSON đúng/sai schema | loaded / invalidData. |
| 403 và 409 với mã đã quy ước | Map đúng, không retry vô ích. |
| Mất mạng / cancel | Cho thử lại nếu phù hợp; cancel không Alert. |
| Phản hồi A về sau B | Không ghi đè state B. |
| Timeout sau khi Backend tạo lệnh | Tra cứu trạng thái, không tạo trùng. |
| Token bị revoke / refresh tạm lỗi | Xử lý khác nhau theo contract. |

Xem [Testing](../production/testing.md) để học integration test API bằng URLProtocol, Fake/Stub và Swift Testing.

## Kiểm tra kiến thức

**Một request GET trả 404, dùng try hay try? Vì sao?**

Chọn try và map notFound để UI báo không có sản phẩm; try? làm mất nguyên nhân. Nếu chỉ đọc một phần cache phụ có fallback an toàn thì try? mới phù hợp.

**SDK cũ trả Result, nhưng UseCase dùng async throws thì làm sao?**

result.get() chuyển một Result có sẵn sang throwing; với callback thật, dùng checked throwing continuation đúng một lần theo bài Async/Await. Không viết switch lặp ở mọi tầng.

**Repository đã catch rồi, UseCase có cần catch không?**

Chỉ khi có thêm quyết định nghiệp vụ hoặc khả năng phục hồi. Nếu không, dùng try trong hàm throws để truyền nguyên ProductError tới tầng xử lý UI.

**Refresh token timeout có nên logout ngay không?**

Không. Timeout chưa chứng minh phiên bị thu hồi. SessionManager thực hiện recovery theo contract; chỉ chuyển về login khi phiên không còn hợp lệ hoặc policy yêu cầu re-auth.

**Bài thực hành:** Viết ValidationError với emptyName và invalidAge, biểu diễn cùng nghiệp vụ bằng throws và Result. Thử input hợp lệ, lỗi, try? và xác định trường hợp try! bị trap (không chạy trap trong app). Sau đó bổ sung test stale response hoặc 429 cho ví dụ Product theo hợp đồng Backend.

**Tài liệu tham khảo:**

* [Swift – Error Handling](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/errorhandling/) và [Rethrowing Functions and Methods](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/declarations/#Rethrowing-Functions-and-Methods)
* [Swift Result](https://developer.apple.com/documentation/swift/result)
* [Apple – LocalizedError](https://developer.apple.com/documentation/foundation/localizederror), [NSError](https://developer.apple.com/documentation/foundation/nserror), [CustomNSError](https://developer.apple.com/documentation/foundation/customnserror)
* [Apple – FileHandle](https://developer.apple.com/documentation/foundation/filehandle), [CancellationError](https://developer.apple.com/documentation/swift/cancellationerror), [URLError.cancelled](https://developer.apple.com/documentation/foundation/urlerror/cancelled)
* [Apple – XCTest](https://developer.apple.com/documentation/xctest)

**Bài trước:** [Optional và Type Casting](optionals-type-casting.md)

**Bài tiếp theo:** [Style convention](style-convention.md)
