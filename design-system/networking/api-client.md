# REST API với URLSession, Alamofire và Moya

Để lấy danh sách mặt đồng hồ từ máy chủ, ứng dụng tạo một yêu cầu HTTP (giao thức trao đổi request và response), nhận phản hồi, kiểm tra lỗi rồi chuyển JSON (định dạng dữ liệu văn bản có cấu trúc) thành model Swift. URLSession (API Apple để thực hiện network transfer) là công cụ sẵn có của Apple; Alamofire (thư viện HTTP xây trên URLSession) và Moya (lớp trừu tượng API endpoint trên Alamofire) hỗ trợ tổ chức code gọi API (giao diện giao tiếp giữa các thành phần/hệ thống). Bài học giải thích quá trình này và cách phân biệt lỗi mạng, lỗi HTTP, lỗi dữ liệu và lỗi nghiệp vụ.

## Cách hoạt động

Pipeline (chuỗi bước xử lý) cần rõ ràng: build URLRequest → send → nhận (Data, URLResponse) hoặc transport (tầng vận chuyển dữ liệu) error → kiểm tra HTTP status → decode DTO (đối tượng truyền dữ liệu) → mapping Domain → update state. 200 không bảo đảm JSON đúng schema (cấu trúc và quy tắc dữ liệu), transport callback (hàm được gọi lại khi có sự kiện hoặc kết quả) không tự coi mọi HTTP error là lỗi. Các thư viện khác nhau chỉ tổ chức pipeline ở mức abstraction (trừu tượng hóa).

## Các khái niệm và cách sử dụng

URLSession là native API HTTP; Alamofire bổ sung request/validation/interceptor (thành phần can thiệp đường đi request/response); Moya xây abstraction TargetType trên Alamofire để mô tả endpoint (địa chỉ hoặc thao tác API), stub và plugin.

```swift
import Foundation

enum NetworkError: Error {
    case invalidResponse
    case status(Int)
}

struct APIClient {
    let session: URLSession

    func get<T: Decodable>(_ type: T.Type, url: URL) async throws -> T {
        let (data, response) = try await session.data(from: url)
        guard let http = response as? HTTPURLResponse else {
            throw NetworkError.invalidResponse
        }
        guard (200..<300).contains(http.statusCode) else {
            throw NetworkError.status(http.statusCode)
        }
        return try JSONDecoder().decode(type, from: data)
    }
}
```

### Cách hoạt động

* DataTask nhận data; DownloadTask ghi file tạm (move trước khi callback kết thúc); UploadTask gửi body/file. URLSessionConfiguration default/ephemeral/background (đang ở hậu cảnh); background transfer do system quản lý, không phải mọi async task đều chạy khi app suspend.
* URLSessionTaskMetrics tách DNS, TCP, TLS, request/response; timeout request khác resource timeout.
* Alamofire Session, RequestInterceptor (adapt/retry), validate(), responseDecodable. Moya TargetType có baseURL/path/method/task/headers; provider.request, filterSuccessfulStatusCodes, map/decodable; PluginType log đã redact, StubBehavior để test.
* HTTP transport error khác status 4xx/5xx và lỗi decode. 401 refresh token có single-flight để tránh nhiều refresh đồng thời; retry request tối đa một lần sau refresh.
* Retry có exponential backoff + jitter, tôn trọng Retry-After; retry request idempotent hoặc có idempotency key, không retry purchase mù quáng.
* Pagination cursor/page, isLoading, hasMore, deduplicate theo ID, reset khi query thay đổi, ignore phản hồi cũ không còn phù hợp.
* HTTPS kiểm tra certificate qua hệ thống; pinning chỉ khi có threat model và rotation/backup pins. Không bỏ trust validation.
* OAuth native dùng Authorization Code + PKCE, ASWebAuthenticationSession, state/nonce theo protocol; lưu token trong Keychain, không nhúng client secret.
* Deep link universal link cần Associated Domains + AASA; validate URL và route, không tin tham số thanh toán từ client.

### Ví dụ Moya (cần dependency Moya)

```swift
import Foundation
import Moya

enum ProductAPI: TargetType {
    case list(page: Int)
    var baseURL: URL { URL(string: "https://example.com")! }
    var path: String { "/products" }
    var method: Moya.Method { .get }
    var task: Moya.Task {
        switch self {
        case .list(let page):
            return .requestParameters(parameters: ["page": page],
                                      encoding: URLEncoding.queryString)
        }
    }
    var headers: [String: String]? { ["Accept": "application/json"] }
    var sampleData: Data { Data("[]".utf8) }
}
```

**Liên hệ:** DaPass/BIDU dùng Moya, Map4D Alamofire, FastVPN URLSession.

## Networking chuyên sâu

### HTTP pipeline, error mapping và request lifecycle

URLRequest (method, headers, body, cache policy) → URLSessionConfiguration (timeout, cookies, cache, delegate) → task → DNS/TCP/TLS/HTTP → status/body → decode → domain mapping. URLSession không coi HTTP 404/500 là transport error, phải validate status.

```swift
import Foundation

struct CreateOrder: Encodable { let productID: Int }
struct OrderDTO: Decodable { let id: String }

func createOrder(baseURL: URL, body: CreateOrder, token: String,
                 idempotencyKey: String) async throws -> OrderDTO {
    var request = URLRequest(url: baseURL.appendingPathComponent("orders"))
    request.httpMethod = "POST"
    request.setValue("application/json", forHTTPHeaderField: "Content-Type")
    request.setValue("Bearer " + token, forHTTPHeaderField: "Authorization")
    request.setValue(idempotencyKey, forHTTPHeaderField: "Idempotency-Key")
    request.httpBody = try JSONEncoder().encode(body)
    let (data, response) = try await URLSession.shared.data(for: request)
    guard let http = response as? HTTPURLResponse else {
        throw NetworkError.invalidResponse
    }
    guard (200..<300).contains(http.statusCode) else {
        throw NetworkError.status(http.statusCode)
    }
    return try JSONDecoder().decode(OrderDTO.self, from: data)
}
```

Idempotency-Key chỉ có ý nghĩa nếu backend hỗ trợ; giữ cùng key khi retry cùng operation. GET thường safe/idempotent, PUT/DELETE idempotent theo HTTP semantics, POST không mặc định. 204 không có body, không decode JSON rỗng. 429 dùng Retry-After, 401 refresh, 403 không retry auth vô hạn, 5xx có bounded retry cho operation an toàn.

### Alamofire: request, validation và interceptor

```swift
import Alamofire

struct Product: Decodable {
    let id: Int
    let name: String
}

func loadProducts(url: URL) async throws -> [Product] {
    try await AF.request(url, method: .get)
        .validate(statusCode: 200..<300)
        .serializingDecodable([Product].self)
        .value
}
```

Product là model Decodable theo response JSON giả định có `id` và `name`; đổi cho phù hợp API quy ước. Session tùy chỉnh giữ configuration/interceptor; RequestInterceptor.adapt gắn header, retry nhận response/error và gọi completion với retry/delay/doNotRetry. Authenticator/AuthenticationInterceptor có thể quản lý refresh theo SDK; xác minh version. Không gọi refresh thông qua cùng interceptor bị 401 lặp vô hạn. Dùng single-flight gate ở bài Swift Concurrency.

### Moya: Provider, plugin và stub

```swift
import Moya

let provider = MoyaProvider<ProductAPI>()
provider.request(.list(page: 1)) { result in
    switch result {
    case .success(let response):
        do {
            let products = try response
                .filterSuccessfulStatusCodes()
                .map([Product].self)
            print(products.count)
        } catch {
            // Map HTTP/decode error to UI state.
        }
    case .failure(let error):
        // Transport/provider error, redact logs.
        print(error.localizedDescription)
    }
}
```

Test dùng MoyaProvider<ProductAPI>(stubClosure: MoyaProvider.immediatelyStub), sampleData phù hợp schema, custom endpoint closure để stub status code. PluginType prepare/willSend/didReceive/process phù hợp logging/header/metrics, không log authorization. Moya không tự phân biệt lỗi nghiệp vụ và HTTP error nếu không validate.

### Pagination và caching

```text
Idle -> loading(cursor) -> append unique IDs -> nextCursor / exhausted
Error -> retry same cursor
New query -> reset items + generation, cancel old request
```

Cursor ổn định hơn offset khi data thay đổi, nhưng backend quyết định quy ước. Tránh load next nhiều lần khi cell onAppear lặp; giữ isLoading/hasMore. Cache-Control/ETag/If-None-Match và 304 khác cache local nghiệp vụ; URLCache tuân theo HTTP policy. Offline-first cần version/TTL/refresh, phân biệt stale content và fresh.

Luồng login, 401/refresh đồng thời và logout được giải thích đầy đủ ở [Authentication và Security](../ios-system-frameworks/authentication-security.md).

## Phân tách các tầng lỗi khi tải Gallery

Request có thể fail ở network transport (DNS, timeout), HTTP (401/500), decoding (JSON không đúng schema) hoặc business rule (server từ chối voucher dù 200). API client xử lý giao thức và decode, repository map dữ liệu/error nghiệp vụ, ViewModel chọn state/UI. Không gom tất cả thành 'Network error', bởi mỗi loại có hành động khác: retry, login, cập nhật app hoặc báo thiếu quyền.

## Kiểm tra kiến thức

### 1. HTTP 200 có chắc nghiệp vụ thành công?

Không. 200 chỉ biểu thị request thành công theo HTTP; body có thể chứa code nghiệp vụ thất bại hoặc dữ liệu sai schema. API quy ước phải định nghĩa success/error envelope; validate status, decode rồi map kết quả. Không cấp premium hay voucher chỉ dựa trên status 200 nếu backend chưa xác nhận entitlement/order.

### 2. Retry 401 thế nào?

Kiểm tra 401 theo quy ước có phải access expired. SessionManager thực hiện một refresh cho các request đồng thời; cập nhật credential mới, retry mỗi request tối đa theo policy, refresh endpoint không intercept lặp. Chỉ logout khi session bị từ chối rõ ràng; timeout/5xx không tự logout. POST payment chỉ retry nếu quy ước idempotency cho phép.

### 3. Background URLSession khác Task background?

Background URLSession cấu hình transfer do hệ thống quản lý, có cơ chế delegate/relaunch phù hợp và giới hạn loại transfer. Task { } là Swift concurrency task trong process, không cấp thêm thời gian background cho app. Khi app suspend/terminate, task thường không tiếp tục như mong muốn. Chọn API theo yêu cầu và system policy.

### Câu hỏi ôn tập bổ sung

**Moya khác Alamofire?**

Moya gom endpoint thành type, tái sử dụng provider/plugin/stub; Alamofire linh hoạt ở tầng request/session.

**NWPathMonitor báo satisfied có chắc API chạy?**

Không. Path satisfied chỉ cho biết có đường mạng phù hợp để thử; DNS, endpoint, TLS, captive portal hoặc backend vẫn có thể fail. Không chặn mọi request dựa trên monitor như source of truth; thử request và map error, monitor hỗ trợ trạng thái UX/retry.

**Request timeout và resource timeout?**

URLSession timeoutIntervalForRequest liên quan thời gian chờ dữ liệu thêm của request, còn timeoutIntervalForResource đặt giới hạn toàn transfer theo config. Chọn theo upload/download và nghiệp vụ; request dài có progress khác request treo. Xử lý cancellation, timeout error và idempotency khi retry.

**SSL pinning có thay ATS không?**

Không. ATS và system trust validation đặt nền tảng secure transport; pinning thêm constraint danh tính server theo threat model. Pin certificate/public key cần backup và rotation, xử lý hết hạn và fail an toàn. Không skip trust validation trong debug rồi vô tình ship configuration đó.

**Cache ETag/304 xử lý?**

If-None-Match, server 304 reuse cached representation; URLCache theo HTTP semantics, repository offline state riêng.

**API timeout nhưng server đã tạo order?**

Timeout chỉ nghĩa client chưa nhận được phản hồi theo thời hạn, không xác định server đã xử lý hay chưa. Gửi idempotency key từ lúc tạo checkout, query order trạng thái bằng key/ID rồi retry có giới hạn nếu quy ước cho phép. Không tạo order mới hoặc cấp hàng chỉ dựa vào timeout.

## Bài thực hành

- Stub 200, 204, 401, 429, malformed JSON bằng URLProtocol; test mapping và retry count.
- Dùng fake URLProtocol trả 200, 401 và JSON sai kiểu. Kiểm tra chuyển đổi lỗi và request cancellation.

**Bài trước:** [HTTP Method, Status Code và Idempotency](http-method.md)

**Bài tiếp theo:** [Network.framework và NetworkExtension (VPN)](network-vpn.md)
