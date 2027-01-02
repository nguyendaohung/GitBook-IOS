# Error Handling: throws, do-catch, try, try? và try!

Error Handling (xử lý lỗi) là cơ chế giúp chương trình báo cho nơi gọi biết một thao tác không thể hoàn thành. Ví dụ phép chia không thể thực hiện nếu số chia bằng 0. Thay vì trả kết quả sai hoặc để chương trình crash, ta có thể trả về một lỗi có ý nghĩa.

Bắt đầu với phần 1–6 để nắm cú pháp Swift; phần 7–8 dành cho kiến thức nâng cao và tích hợp SDK. Phần 9–11 mô tả một lần tải dữ liệu thực tế qua các tầng MVVM/Clean Architecture, cách xử lý lỗi và viết test.

## 1. Error, throw và throws

```swift
enum DivisionError: Error {
    case divisionByZero
}

func divide(_ a: Double, by b: Double) throws -> Double {
    guard b != 0 else {
        throw DivisionError.divisionByZero
    }
    return a / b
}
```

Đọc hàm divide theo thứ tự:

1. DivisionError là enum tuân protocol Error, dùng để định nghĩa loại lỗi.
2. throws nằm trong khai báo hàm, thông báo rằng hàm có thể ném lỗi.
3. throw là lệnh thực sự ném lỗi tại vị trí số chia bằng 0. Khi chạy đến đây, hàm dừng, không thực hiện return a / b.
4. Nếu b khác 0, hàm trả Double như bình thường.

throws chỉ nói rằng lỗi có thể xảy ra. Không có nghĩa mỗi lần gọi hàm đều lỗi.

## 2. do-catch và try

Dùng tiếp hàm divide đã định nghĩa ở phần trên:

```swift
do {
    let result = try divide(8, by: 2)
    print(result)
} catch {
    print("Có lỗi:", error)
}
// 4.0
```

do chứa các lệnh có thể lỗi. try đặt trước lời gọi hàm throws. Nếu thành công, nhận giá trị và tiếp tục những lệnh còn lại trong do.

Thử thay số chia bằng 0:

```swift
do {
    let result = try divide(8, by: 0)
    print(result) // Không chạy
} catch DivisionError.divisionByZero {
    print("Không thể chia cho 0")
} catch {
    print("Lỗi khác:", error)
}

print("Tiếp tục chương trình")
// Không thể chia cho 0
// Tiếp tục chương trình
```

catch nhận lỗi được ném ra. Ta có thể viết nhiều catch để xử lý từng loại Error, đặt trường hợp cụ thể trước và catch tổng quát cuối.

```text
       try divide(...)
              |
         Có lỗi không?
          /        \
        Không       Có
          |          |
      Nhận kết quả  Nhảy đến catch
          |          |
          +----------+
               |
       Tiếp tục sau do-catch
```

Nếu hàm bên ngoài cũng throws, nó có thể dùng try để truyền lỗi cho caller (nơi gọi), không bắt buộc phải do-catch ngay chỗ đó:

```swift
func halfOf(_ a: Double, dividedBy b: Double) throws -> Double {
    try divide(a, by: b) / 2
}
```

Nên bắt lỗi ở nơi có đủ thông tin để quyết định cách xử lý. Nếu hàm chỉ thực hiện phép tính, việc chuyển lỗi lên cho bên gọi có thể phù hợp hơn tự in thông báo.

## 3. try, try? và try! giống và khác nhau

Cả ba dùng để gọi một biểu thức có thể throw. Các ví dụ dưới đây dùng lại hàm divide ở phần 1; khác nhau là cách xử lý khi có lỗi.

### try – giữ nguyên lỗi

```swift
do {
    let value = try divide(10, by: 0)
    print(value)
} catch {
    print(error) // divisionByZero
}
```

Dùng khi muốn biết nguyên nhân của thất bại hoặc chuyển lỗi lên hàm throws bên ngoài. Đây thường là lựa chọn mặc định.

### try? – chuyển lỗi thành nil

```swift
let a = try? divide(10, by: 2)
let b = try? divide(10, by: 0)

print(a as Any) // Optional(5.0)
print(b as Any) // nil
```

try? biến kết quả thành Optional. Nếu throw, Swift trả nil và không giữ thông tin nguyên nhân. Có thể dùng với if let hoặc ?? để xử lý nil. Chỉ dùng khi mọi lỗi đều được xử lý cùng một cách.

### try! – khẳng định rằng không có lỗi

```swift
let value = try! divide(10, by: 2)
print(value) // 5.0

// let invalid = try! divide(10, by: 0)
// Nếu chạy dòng trên, chương trình sẽ trap.
```

try! không trả Optional nếu hàm trả kiểu non-optional. Nếu thực sự có lỗi, chương trình trap (dừng do lỗi runtime), không chuyển lỗi sang catch. Chỉ cân nhắc khi điều kiện không thể lỗi đã được đảm bảo, chẳng hạn dữ liệu mẫu cố định trong bài học. Không dùng với dữ liệu động chưa kiểm tra.

| | Thành công | Thất bại |
| --- | --- | --- |
| try | Giá trị đúng kiểu trả về | Ném lỗi cho catch hoặc caller |
| try? | Optional chứa giá trị | nil |
| try! | Giá trị đúng kiểu trả về | Crash/trap |

Nếu hàm trả Optional sẵn, từ Swift 5 try? không tự tạo thêm lớp Optional tương ứng. Điều này khiến nil hợp lệ và lỗi đều có thể trở thành nil; nếu cần phân biệt, dùng try.

## 4. Result là gì? Khác throws như thế nào?

Result là enum trong Swift chứa một trong hai trường hợp: .success(value) hoặc .failure(error). Nó đóng gói thành công và thất bại thành một giá trị.

Dùng lại `DivisionError` ở phần 1 để so sánh cùng một nghiệp vụ:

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

Hàm divideResult không khai báo throws, do đó không cần try khi gọi. Cả thành công lẫn thất bại đều là return của hàm. Bên nhận dùng switch để tách giá trị hoặc lỗi.

So sánh với hàm ở phần 1:

| throws | Result |
| --- | --- |
| Thành công return Double, lỗi throw Error | Luôn return một Result<Double, DivisionError> |
| Lỗi đi theo luồng thực thi khác | Lỗi là một giá trị trong enum |
| try, do-catch hoặc chuyển lỗi lên | switch, lưu/truyền Result hoặc get() |
| Thường phù hợp khi gọi hàm trực tiếp, kể cả async throws | Phù hợp khi cần giữ kết quả, truyền qua callback hoặc xử lý sau |

Ví dụ truyền Result qua callback (hàm nhận kết quả):

```swift
func calculate(completion: (Result<Int, DivisionError>) -> Void) {
    completion(.success(5))
}

calculate { result in
    switch result {
    case .success(let number): print(number)
    case .failure(let error): print(error)
    }
}
```

Đoạn code minh họa sử dụng tiếp DivisionError ở trên. Callback không tự có nghĩa là chạy bất đồng bộ; nếu implementation giữ callback để gọi sau thì tham số cần @escaping.

Hai cách có thể chuyển qua nhau. Dùng get() để lấy giá trị success theo cú pháp throwing:

```swift
do {
    let number = try divideResult(10, by: 0).get()
    print(number)
} catch {
    print(error) // divisionByZero
}
```

Hoặc đặt lời gọi throwing trong `Result { try ... }` để nhận một Result. Với hàm `divide` ở phần 1:

```swift
let captured: Result<Double, Error> = Result {
    try divide(10, by: 0)
}
switch captured {
case .success(let value): print(value)
case .failure(let error): print(error) // divisionByZero
}
```

Đây là chuyển từ throws sang Result. Không cần dùng cả throws lẫn Result trong cùng hàm nếu một cách đã mô tả đầy đủ kết quả.

Trong dự án mới, APIClient/Repository thường dùng `async throws` để tạo một luồng gọi tuyến tính. SDK cũ trả completion có thể dùng `Result<Model, Error>` để caller xử lý một lần kết quả. Result cũng tiện khi cần lưu kết quả riêng của từng tác vụ; đừng nhầm Result với UI State, vì UI còn có idle, loading và dữ liệu cache.

## 5. Optional khác Error

```swift
let number = Int("abc")
print(number as Any) // nil
```

Int("abc") trả nil vì không chuyển chuỗi đó thành Int. Optional nói rằng dữ liệu có thể không tồn tại. Nếu cần biết lý do cụ thể, chẳng hạn rỗng hay sai định dạng, ta có thể viết hàm throws. Không phải mọi trường hợp nil đều là lỗi; một danh sách không có phần tử là tình huống bình thường.

## 6. defer – giải phóng tài nguyên khi rời scope

defer (thực hiện khi rời phạm vi) dùng cho công việc cần chạy trước khi hàm kết thúc, kể cả return hay throw thông thường. Ví dụ sau dùng lại DivisionError.

```swift
func example() throws {
    print("Bắt đầu")
    defer {
        print("Dọn dẹp")
    }
    throw DivisionError.divisionByZero
}

do {
    try example()
} catch {
    print("Xử lý lỗi")
}
// Bắt đầu
// Dọn dẹp
// Xử lý lỗi
```

Nhiều defer cùng scope chạy theo thứ tự ngược lúc đăng ký. Nếu throw trước khi đến defer thì block defer đó chưa được đăng ký. Không dựa vào defer khi process bị kill hoặc fatal trap.

Lưu ý: catch xử lý Error được throw, không bắt được các lỗi runtime như ép mở Optional nil, truy cập array ngoài phạm vi hoặc fatalError.

## 7. rethrows và Typed Throws

### rethrows – truyền lỗi từ closure

Giả sử ta viết một hàm nhận closure để xử lý dữ liệu. Có lúc closure chỉ tính toán bình thường; có lúc chính closure gọi hàm có thể throw. Nếu khai báo hàm bao ngoài là `throws`, nơi gọi luôn phải viết `try` dù closure không bao giờ lỗi. `rethrows` diễn đạt chính xác hơn: hàm có thể ném lỗi theo quy tắc phụ thuộc vào tham số hàm throwing, không tự ý ném một lỗi độc lập.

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

Trong lần gọi thứ nhất, closure không throw nên lời gọi không cần `try`. Trong lần thứ hai, closure gọi `divide` có thể throw nên cần `try`. Đây cũng là lý do các hàm xử lý collection như `map` hỗ trợ closure throwing: nếu phép biến đổi một phần tử thất bại, lỗi có thể được truyền ra ngoài.

Không dùng `rethrows` để khai báo một hàm có thể tự thất bại vì gọi API, đọc file hay kiểm tra dữ liệu. Những hàm đó thường phải dùng `throws`.

### Typed Throws – giới hạn kiểu lỗi từ Swift 6

Với `throws` thông thường, hàm có thể ném bất kỳ giá trị nào tuân `Error`. Từ Swift 6 có thể khai báo một kiểu lỗi cụ thể bằng `throws(ErrorType)`. Compiler kiểm tra rằng lỗi thoát khỏi hàm phải thuộc kiểu đã khai báo.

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

Ví dụ này phù hợp vì tập lỗi nhỏ, do ta kiểm soát. Nếu hàm gọi thêm JSONDecoder (có thể ném DecodingError) hoặc thư viện bên ngoài, không được để lỗi khác kiểu tự thoát qua `throws(AgeError)`; phải xử lý hoặc chuyển đổi sang một case phù hợp.

| Cú pháp | Khi nào chọn? |
| --- | --- |
| `throws` | Lựa chọn mặc định khi gọi nhiều thành phần hoặc chưa thể giới hạn tất cả lỗi. |
| `rethrows` | Viết helper nhận throwing closure và chỉ truyền lỗi theo quy tắc của closure đó. |
| `throws(AgeError)` | Swift 6, khi muốn biểu diễn tập lỗi hữu hạn và kiểm soát tốt contract. |
| `Result<Int, AgeError>` | Cần truyền hoặc lưu cả kết quả lẫn kiểu lỗi dưới dạng giá trị. |

Typed Throws không thay thế Result: một bên mô tả lỗi trên luồng thực thi, một bên là kiểu dữ liệu. Không cần áp dụng typed throws cho mọi API chỉ vì dự án đã dùng Swift 6.

## 8. Error, NSError, LocalizedError và CustomNSError

### Error với associated value

Một lỗi không chỉ cần tên. Đôi khi tầng xử lý cần biết thêm mốc giới hạn hoặc giá trị liên quan. Enum với associated value giúp giữ thông tin có kiểu thay vì trả một chuỗi chung.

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
```

Ví dụ sử dụng với Foundation:

```swift
import Foundation

let error: Error = UploadError.fileTooLarge(maxMB: 10)
print(error.localizedDescription)
// Tệp vượt quá giới hạn 10 MB.
```

Các đoạn trên dùng chung type UploadError. `LocalizedError` là protocol của Foundation giúp cung cấp thông tin lỗi và gợi ý khắc phục. Với dự án đa ngôn ngữ, đưa nội dung thông báo vào String Catalog hoặc dùng NSLocalizedString; tên protocol không có nghĩa Swift tự dịch chuỗi.

Không nên dùng nội dung `localizedDescription` để quyết định nghiệp vụ (ví dụ so sánh chuỗi chứa "timeout"). Chuỗi có thể thay đổi theo ngôn ngữ và phiên bản hệ điều hành. Kiểm kiểu lỗi, error code hoặc enum case để ra quyết định; dùng message đã được ứng dụng kiểm soát để hiển thị.

### NSError – làm việc với Foundation và Objective-C SDK

`NSError` chứa `domain` (nhóm lỗi), `code` (mã lỗi trong nhóm đó) và `userInfo` (thông tin bổ sung). Nhiều SDK Objective-C và Apple framework dùng kiểu lỗi này. Swift có cơ chế bridge giữa Error và NSError.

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

Cùng một code ở hai domain khác nhau có thể mang ý nghĩa khác nhau. Khi biết chắc kiểu lỗi là URLError, có thể kiểm trực tiếp `(error as? URLError)?.code == .timedOut`. Khi tích hợp SDK chỉ trả NSError, kiểm cả domain và code theo tài liệu SDK.

Nếu cần tương tác với API Objective-C hoặc quy ước mã lỗi ổn định do chính ứng dụng định nghĩa, có thể dùng CustomNSError:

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

let ns = StorageError.cannotRead as NSError
print(ns.domain, ns.code) // com.example.app.storage 1
```

Không tự dùng domain Apple cho lỗi của app. Không dựa vào NSError.userInfo hoặc error body chưa được lọc để đưa nguyên văn lên UI hay analytics: chúng có thể chứa URL, dữ liệu cá nhân hoặc thông tin nội bộ. Log tối thiểu loại lỗi, mã an toàn, tên thao tác và correlation ID khi có.

## 9. Error Propagation và Error Mapping trong dự án thực tế

### Một lỗi đi qua những tầng nào?

Hãy lấy một màn hình chi tiết sản phẩm trong app thương mại điện tử. Người dùng bấm vào sản phẩm có ID 42. Có thể mất mạng, sản phẩm đã bị gỡ, response không đúng schema hoặc dữ liệu tải thành công.

Nếu mỗi tầng tự hiện Alert, việc xử lý sẽ rối: APIClient không biết màn hình nào đang mở, Repository không biết phải điều hướng đi đâu, ViewModel lại nhận một chuỗi chung không biết có nên retry hay không.

```text
Gửi yêu cầu:
View → ViewModel → UseCase → Repository → APIClient → Backend

Trả kết quả/lỗi:
APIClient → Repository → UseCase → ViewModel → View

Ví dụ: mất mạng
APIClient ném APIError.transport(.notConnectedToInternet)
     ↓ Repository chuyển thành ProductError.offline
     ↓ UseCase truyền lỗi lên nếu không thể phục hồi
     ↓ ViewModel tạo state .failed(message, canRetry: true)
     ↓ View hiển thị thông báo và nút Thử lại
```

| Tầng | Trách nhiệm khi có lỗi |
| --- | --- |
| APIClient | Kiểm transport, response HTTP, status và decoding; biểu diễn lỗi kỹ thuật. |
| Repository | Chuyển lỗi từ data source/SDK thành kiểu lỗi có ý nghĩa với domain (Error Mapping). |
| UseCase | Kiểm điều kiện nghiệp vụ, truyền lỗi hoặc xử lý khi có giải pháp thật sự. |
| ViewModel | Chuyển lỗi thành UI State, thông báo và hành động tương ứng. |
| View/Coordinator | Hiển thị lỗi tại chỗ hoặc điều hướng khi phù hợp; không đọc raw HTTP body. |
| Backend | Kiểm quyền và nghiệp vụ, trả HTTP status, machine-readable error code và request ID theo API contract. |

Error Propagation là việc lỗi được truyền lên caller qua các lời gọi `try`/`throws`. Error Mapping là việc đổi một kiểu lỗi thành kiểu khác tại ranh giới giữa các tầng. Hai việc này không giống nhau: Repository có thể chỉ truyền lỗi, hoặc chuyển lỗi kỹ thuật sang lỗi domain; ViewModel mới quyết định UI.

Bài [REST API với URLSession, Alamofire và Moya](../networking/api-client.md) đã giải thích HTTP pipeline, status, decoding và interceptor; [MVVM](../design-patterns-architecture/architectures/mvvm.md) đã giải thích state ownership. Phần dưới đây chỉ tập trung nối các ranh giới lỗi lại với nhau để dễ áp dụng.

### 9.1. Thống nhất error contract với Backend

Ví dụ GET /products/42 nhận 200 kèm sản phẩm khi thành công. API này giả định response lỗi được trả theo status thích hợp và một JSON error envelope:

```json
{
  "code": "PRODUCT_UNAVAILABLE",
  "requestId": "req-123"
}
```

| HTTP status hoặc sự cố | Ý nghĩa trong API giả định | UI mong đợi |
| --- | --- | --- |
| Mất mạng / timeout | Thiết bị chưa nhận được phản hồi | Thông báo kết nối và cho thử lại. |
| 404 | Sản phẩm không tồn tại | Hiện thông báo và có thể quay về danh sách. |
| 409 + PRODUCT_UNAVAILABLE | Sản phẩm không còn được phép hiển thị trong luồng này | Hiện không khả dụng, không retry liên tục. |
| 403 | Không có quyền xem | Hiện thông báo thiếu quyền. |
| 5xx | Máy chủ không xử lý được | Thông báo tạm thời, retry theo policy. |
| 200 nhưng JSON sai kiểu | Client không đọc được dữ liệu | Thông báo dữ liệu không hợp lệ, kiểm schema. |

Các mã trên là hợp đồng **minh họa**, không phải mọi API đều dùng 409 cho sản phẩm không khả dụng. Backend và iOS cần thống nhất trường nào là mã máy đọc, trường nào là dữ liệu; nếu dự án dùng business error envelope trong 200, xử lý theo contract đó thay vì xem mọi 200 là thành công. Không dựa vào chuỗi message server để phân nhánh lỗi. Backend có thể tra log bằng requestId; app chỉ ghi các trường an toàn, không log token/body nhạy cảm.

### 9.2. APIClient – phân biệt lỗi kỹ thuật

Các đoạn code từ 9.2 đến 9.5 nối tiếp nhau, đặt trong module ứng dụng với Swift 5.7+ và iOS 15+ (ví dụ View dùng SwiftUI). Tách thành file theo tầng trong dự án thật; các type minh họa có thể dùng chung. Ví dụ dùng endpoint GET, bỏ qua phần gắn token và refresh (đã có ở Networking/Authentication) để tập trung vào xử lý lỗi. baseURL và quyền truy cập thật do dự án cung cấp.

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
            let body = try? JSONDecoder().decode(
                APIErrorBody.self, from: data
            )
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

**Tại sao viết như vậy?** `session.data(from:)` có thể throw ở tầng transport, nhưng 404 hay 500 không mặc nhiên làm nó throw. Vì vậy kiểm status trước khi decode sản phẩm. Lỗi parse envelope phụ dùng `try?` có chủ đích: status vẫn còn nên xử lý được; nếu dùng `try?` cho toàn bộ fetch product thì UI không phân biệt được offline, 404 hay schema sai. Cancellation được truyền như cancellation, không biến thành lỗi mạng thông thường. Các lỗi ngoài những case đã dự kiến vẫn có thể truyền lên Repository.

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
        do {
            let dto = try await remote.fetchProduct(id: id)
            try Task.checkCancellation()
            return Product(id: dto.id, name: dto.name)
        } catch is CancellationError {
            throw CancellationError()
        } catch let error as URLError where error.code == .cancelled {
            throw CancellationError()
        } catch let error as APIError {
            try Task.checkCancellation()
            if case .transport(.cancelled) = error {
                throw CancellationError()
            }
            throw map(error)
        } catch {
            try Task.checkCancellation()
            // Ghi loại lỗi an toàn vào diagnostics nếu cần.
            throw ProductError.unexpected
        }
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
            if (500..<600).contains(status) {
                return .serverUnavailable
            }
            return .unexpected

        case .invalidResponse, .invalidPayload:
            return .invalidData
        }
    }
}
```

Repository không trả NSError của SDK hay HTTP status lên màn hình. Nó cung cấp ProductError ổn định cho chức năng sản phẩm. Nhờ vậy nếu sau này đổi URLSession sang Moya, UseCase hoặc ViewModel không cần biết chi tiết framework.

Lưu ý không phải mọi lỗi đều cần đổi kiểu. Chỉ map khi chuyển đổi mang thêm ý nghĩa hoặc che giấu chi tiết implementation. Với lỗi chưa biết, giữ một case fallback và ghi diagnostics đã lọc ở nơi phù hợp. Nếu client cần giữ nguyên nguyên nhân để debug, có thể đính kèm thông tin an toàn hoặc dùng logging có cấu trúc thay vì biến toàn bộ lỗi thành string.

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

UseCase kiểm tra ID hợp lệ trước khi gọi data source. Nó không có lý do để bắt rồi ném lại cùng Error, vì không có cách phục hồi ở đây. Dùng `throws` để chuyển lỗi lên ViewModel là đủ. Nếu nghiệp vụ cho phép fallback (ví dụ sản phẩm đã cache), UseCase/Repository mới xử lý theo policy: dữ liệu cũ cần được đánh dấu rõ, không biến một giao dịch thất bại thành thành công giả.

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

ViewModel dùng `@MainActor` để cập nhật state UI. Khi mạng lỗi, nó tạo `.failed` thay vì tự hiện UIAlertController. Khi cancellation xảy ra, không hiện lỗi; nếu request A về muộn sau request B, generation ngăn A ghi đè state B. Generation không hủy công việc cũ; View hoặc caller vẫn phải quản lý cancellation theo vòng đời. Đây là mẫu tải toàn bộ màn hình đơn giản; khi refresh một danh sách đang có dữ liệu, nên giữ dữ liệu cũ và biểu diễn lỗi refresh riêng để không làm màn hình nhấp nháy.

Ví dụ View SwiftUI được parent sở hữu ViewModel (`@StateObject` ở nơi tạo), nhận qua `@ObservedObject`:

```swift
import SwiftUI

@MainActor
struct ProductView: View {
    @ObservedObject var model: ProductViewModel
    let productID: Int
    @State private var attempt = 0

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

Để lắp các tầng, ở nơi khởi tạo ViewModel (composition root) tiêm lần lượt `ProductAPI(baseURL: baseURL, session: .shared)` vào `ProductRepository`, Repository vào `GetProductUseCase` và UseCase vào `ProductViewModel`. Parent giữ ViewModel bằng `@StateObject`, truyền cho `ProductView`. `baseURL` là URL môi trường của dự án, không được lấy trực tiếp từ input tùy ý.

Khi View xuất hiện, `.task(id:)` gọi load. Bấm Thử lại hoặc đổi productID làm key thay đổi, SwiftUI hủy task cũ và tạo task mới; task cũng có thể bị hủy khi View không còn xuất hiện. View chỉ đọc State để quyết định hiển thị. ViewModel không biết View là SwiftUI hay UIKit; trong UIKit, binding state và hành động Retry do ViewController phối hợp.

## 10. Cancellation, Retry và Global Error Handling

`async throws` kết hợp hai khả năng độc lập: hàm có thể suspend trong khi chờ (async) và có thể ném lỗi (throws). Gọi bằng `try await` như trong ví dụ Repository. Nếu hàm gọi cũng `async throws`, lỗi tiếp tục được propagate; nếu đây là ranh giới UI, dùng do-catch. Không bắt buộc đổi sang Result chỉ vì thao tác bất đồng bộ.

### 10.1. Cancellation không phải lỗi nghiệp vụ

Người dùng đang tìm kiếm "ios" rồi gõ thành "ios swift". Kết quả cũ không còn cần nữa. App có thể hủy task; nếu hiện Alert "Không tải được dữ liệu" trong trường hợp này sẽ khiến người dùng tưởng hệ thống lỗi.

`Task.cancel()` yêu cầu hủy theo cơ chế cooperative (tác vụ cần tôn trọng việc hủy), không đảm bảo công việc lập tức dừng. `Task.checkCancellation()` throw CancellationError khi task đã hủy; URLSession cũng có thể báo URLError.cancelled. Trong code phần 9, tầng API và Repository giữ ý nghĩa cancellation, ViewModel bỏ qua lỗi hiển thị và kiểm generation. Không dùng `try?` để nuốt toàn bộ lỗi async; đặc biệt không mở lại dữ liệu hoặc điều hướng sau khi task/phiên đã hết hiệu lực.

Đọc [Async/Await](../multi-thread/async-await.md) và [Structured Concurrency](../multi-thread/structured-concurrency.md) để hiểu cơ chế task, actor, reentrancy và cách chuyển callback sang async. Cancellation phía client không khẳng định một POST ở Backend đã bị hủy hoặc đảo ngược.

### 10.2. Retry có giới hạn

Có những lỗi tạm thời mà gửi lại request đọc có thể giúp ích, như timeout hoặc mất kết nối giữa chừng. Nhưng retry liên tục khi không có mạng, khi server báo thiếu quyền hoặc khi JSON sai schema sẽ không giải quyết được vấn đề.

Ví dụ helper cho **GET đọc dữ liệu**: tối đa 3 lần gọi (lần gốc + 2 lần retry). Chỉ retry timeout và networkConnectionLost; chờ 0,5 giây, sau đó 1 giây. Sử dụng APIError ở phần 9.2.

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

// Ở API hoặc data source, trước khi Repository map APIError:
// let dto = try await retryRead { try await api.fetchProduct(id: 42) }
```

Helper này sử dụng `throws` để trả lỗi cuối cho caller và `Task.sleep` để không block thread. Tham số sleep giúp unit test không phải đợi thời gian thật. Không bọc mọi request bằng helper: retry production còn phụ thuộc operation có an toàn/idempotent không, giới hạn tổng thời gian, backoff + jitter (thời gian chờ ngẫu nhiên) và Retry-After do server trả. Đọc bài [Networking](../networking/api-client.md) để áp dụng 429/503, interceptor và idempotency đúng contract.

Hãy phân biệt ba tình huống:

| Tình huống | Cách xử lý |
| --- | --- |
| GET sản phẩm bị timeout | Retry giới hạn hoặc cho người dùng thử lại. |
| POST tạo đơn hàng/chuyển tiền bị timeout | Chưa biết Backend đã xử lý chưa; tra cứu lệnh gốc, chỉ retry theo idempotency contract. |
| Request bị cancel vì rời màn hình | Dừng việc cập nhật UI và không retry tự động. |

### 10.3. Global Error Handling – lỗi chung toàn app

Không nên tạo một ErrorManager nhận mọi Error rồi hiện Alert ở mọi nơi. Một lỗi form nhập liệu thuộc về màn hình đó, còn một phiên thực sự hết hiệu lực có thể cần xử lý ở cấp ứng dụng.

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

Một thiết kế hay gặp: APIClient/Repository cung cấp error có cấu trúc, SessionManager quản lý trạng thái phiên, Coordinator nhận sự kiện thay đổi phiên, ViewModel xử lý lỗi local. Tách các quyết định này giúp mười request trả lỗi đồng thời không hiện mười alert hoặc mở nhiều màn login. Lỗi HTTP 403 không tự tăng quyền bằng cách refresh token. Việc phát hiện kết nối, refresh rotation, single-flight, logout và quyền của Backend đã có ở [Authentication và Security](../ios-system-frameworks/authentication-security.md); không triển khai lại ở đây.

Nếu tích hợp Crashlytics hoặc SDK khác, chỉ báo lỗi bất ngờ có ích cho điều tra sau khi đã lọc dữ liệu. Lỗi người dùng hủy, validation thông thường hay thao tác offline dự kiến không phải crash. Tránh log token, request/response nguyên bản, nội dung nhạy cảm; không tự hiện raw message từ server.

## 11. Kiểm thử Error Handling

Mục tiêu test không chỉ là "hàm throw" mà phải kiểm **throw đúng lỗi**, lỗi chuyển qua tầng đúng và không thực hiện side effect sai. Dùng các type từ ví dụ trên, thêm fake (đối tượng thay thế) để giả lập API mà không gọi network.

Các đoạn sau đặt trong XCTest target. Thêm `@testable import TenModuleApp` với tên module thật. Ví dụ typed throws ở phần 7 cần Swift 6; các test dưới đây dùng `throws` thông thường.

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

Với hàm đồng bộ throwing, XCTest còn có XCTAssertThrowsError. Chẳng hạn dùng lại divide ở phần 1 (không cần gọi network):

```swift
func testDivisionByZero() {
    XCTAssertThrowsError(try divide(8, by: 0)) { error in
        guard let divisionError = error as? DivisionError,
              case .divisionByZero = divisionError else {
            XCTFail("Sai loại lỗi: \(error)")
            return
        }
    }
}
```

Đặt test này trong XCTestCase. Với hàm async, dùng do-catch như test404MapsToNotFound, vì XCTAssertThrowsError thông thường nhận biểu thức đồng bộ. Test số lần retry dùng fake actor và inject sleep rỗng, không cần sleep trên mạng thật:

```swift
actor FlakyRead {
    private(set) var calls = 0

    func run() throws -> Int {
        calls += 1
        if calls < 3 {
            throw APIError.transport(.timedOut)
        }
        return 42
    }
}

func testRetryRead() async throws {
    let fake = FlakyRead()
    let value = try await retryRead(sleep: { _ in }) {
        try await fake.run()
    }

    XCTAssertEqual(value, 42)
    let calls = await fake.calls
    XCTAssertEqual(calls, 3)
}
```

Đặt test thứ hai trong XCTestCase. Fake này thành công ở lần thứ ba; cần thêm trường hợp luôn fail để xác nhận helper trả lỗi cuối và không gọi lần thứ tư. Với use case thật, không cần test implementation private hay dựa vào thời gian mạng thật. Các case nên kiểm:

| Case | Kỳ vọng |
| --- | --- |
| 200 + JSON đúng | Product hợp lệ, state loaded. |
| 200 + JSON sai schema | invalidData, không báo thành công. |
| 404 / 403 / 409 + code đúng | Map đúng lỗi nghiệp vụ, không retry vô ích. |
| Timeout lặp lại | Dừng sau giới hạn retry. |
| Cancel trước hoặc trong khi tải | Không hiện Alert lỗi, không tự retry. |
| Response A về sau response B | Không ghi đè state mới. |
| 401 hoặc token refresh thất bại | Xử lý theo session contract; timeout không tự logout. |
| SDK báo lỗi có dữ liệu nhạy cảm | UI và log không đưa dữ liệu nhạy cảm ra ngoài. |

Đọc [Testing](../production/testing.md) để hiểu Fake/Stub, integration test bằng URLProtocol, test Swift Concurrency và Swift Testing. Ở đây chỉ tập trung vào hành vi khi có lỗi.


## Kiểm tra kiến thức

**throw khác throws như thế nào?**

throws nằm ở chữ ký hàm, thông báo khả năng ném lỗi. throw nằm trong thân hàm và thực sự ném ra Error, kết thúc luồng chạy bình thường ở vị trí đó.

**try có tự động xử lý lỗi không?**

Không. try chỉ đánh dấu lời gọi có thể throw. do-catch bắt lỗi nếu cần; hàm throws có thể dùng try để chuyển lỗi lên nơi gọi.

**try? có khác Optional bình thường không?**

Optional thể hiện có hoặc không có dữ liệu. try? là cách biến lỗi của một biểu thức throwing thành nil, làm mất thông tin nguyên nhân. Chỉ dùng khi không cần phân biệt các nguyên nhân.

**Khi nào dùng try! và khi nào tránh?**

Chỉ khi đã đảm bảo biểu thức không throw. Với input người dùng, dữ liệu file, network hoặc các thao tác có thể thất bại, ưu tiên try và xử lý Error. try! khi lỗi sẽ trap.

**Result và throws nên chọn cái nào?**

Dùng throws khi muốn lời gọi trực tiếp trả giá trị hoặc chuyển lỗi cho do-catch (kể cả async/await). Dùng Result khi muốn giữ kết quả thành một giá trị, truyền nó qua callback hoặc lưu để xử lý sau. Result thất bại không tự throw trừ khi gọi get() hoặc chủ động throw. Hai cơ chế đều biểu diễn lỗi nhưng khác cách luồng thực thi nhận lỗi.

**rethrows khác throws ra sao?**

rethrows biểu diễn helper phụ thuộc vào throwing closure, nên lời gọi với closure không throw không cần try. throws thông thường dùng cho hàm có thể tự thất bại hoặc truyền lỗi từ data source.

**Tại sao không dùng try? cho tất cả API?**

Vì lỗi khác nhau dẫn đến hành động khác nhau: mất mạng có thể retry; 404 cần báo không còn dữ liệu; 403 cần báo thiếu quyền. try? làm mất thông tin đó. Chỉ dùng khi chấp nhận mọi nguyên nhân lỗi đều trở thành nil, chẳng hạn parse envelope phụ trong khi vẫn giữ HTTP status.

**Tại sao cần Error Mapping ở Repository?**

APIClient biết HTTP status, URLError và decoding. Domain cần biết sản phẩm không tồn tại, lỗi mạng hay thiếu quyền. Repository chuyển đổi để UseCase/ViewModel không phụ thuộc thư viện HTTP; ViewModel chọn message và UI State, không so sánh chuỗi lỗi.

**Khi nào nên catch, khi nào chỉ propagate?**

Bắt lỗi ở nơi có đủ ngữ cảnh để phục hồi, map hoặc trình bày. Nếu chưa biết nên làm gì, dùng try trong hàm throws để chuyển lỗi. Không viết catch chỉ in lỗi rồi trả nil hoặc dữ liệu giả thành công.

**CancellationError có nên hiện Alert?**

Thường không, vì màn hình đổi hoặc người dùng chủ động hủy là hành vi bình thường. Giữ ý nghĩa cancellation, kiểm Task.isCancelled và request generation trước khi cập nhật UI.

**Global Error Handling có xử lý mọi lỗi không?**

Không. Global dành cho trạng thái toàn app, chẳng hạn Backend xác nhận phiên đã hết hiệu lực; lỗi của từng màn hình do ViewModel xử lý. Session Manager và Coordinator phối hợp, không hiện cùng một alert nhiều lần.

**API timeout có nên tự động retry tất cả request?**

Không. Với request đọc có thể retry giới hạn theo loại lỗi. Với thao tác ghi, timeout không chứng minh Backend chưa xử lý; tra cứu và retry theo idempotency contract. Không tự tạo lệnh mới khi chưa biết kết quả.

**Bài tập:** Viết enum ValidationError có case emptyName và invalidAge, viết hàm validate có throws. Gọi với dữ liệu hợp lệ và không hợp lệ bằng try/do-catch, try?, rồi viết phiên bản Result. Không cố chạy try! với dữ liệu lỗi ngoài môi trường thử nghiệm riêng.

**Bài tập nâng cao:** Mở rộng ví dụ Product để thêm lỗi 429 (có Retry-After theo contract). Viết fake cho trường hợp timeout luôn thất bại và kiểm số lần retry; kiểm lỗi cancellation không tạo UI Alert. Không thêm retry tự động cho API tạo đơn hàng.

**Tài liệu tham khảo:**

* [Swift – Error Handling (bao gồm typed throws)](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/errorhandling/) và [Rethrowing Functions and Methods](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/declarations/#Rethrowing-Functions-and-Methods)
* [Swift Result](https://developer.apple.com/documentation/swift/result)
* [Apple – LocalizedError](https://developer.apple.com/documentation/foundation/localizederror), [NSError](https://developer.apple.com/documentation/foundation/nserror) và [CustomNSError](https://developer.apple.com/documentation/foundation/customnserror)
* [Apple – CancellationError](https://developer.apple.com/documentation/swift/cancellationerror) và [URLError.cancelled](https://developer.apple.com/documentation/foundation/urlerror/cancelled)
* [Apple – XCTAssertThrowsError](https://developer.apple.com/documentation/xctest/xctassertthrowserror(_:_:file:line:_:))

**Bài trước:** [Optional và Type Casting](optionals-type-casting.md)

**Bài tiếp theo:** [Style convention](style-convention.md)
