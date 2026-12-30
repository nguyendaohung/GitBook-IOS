# HTTP Method, Status Code và Idempotency

HTTP (giao thức trao đổi request và response) là giao thức giao tiếp giữa ứng dụng và máy chủ. Khi gọi API (giao diện giao tiếp giữa các thành phần/hệ thống), chúng ta thường chọn GET, POST, PUT, PATCH hoặc DELETE. Mỗi Method có ý nghĩa khác nhau và máy chủ phản hồi bằng Status Code. Hiểu các quy tắc này giúp xử lý lỗi và gửi lại yêu cầu mà không gây thao tác nghiệp vụ trùng lặp.

## Các method thường dùng

| Method | Tình huống điển hình |
| --- | --- |
| GET | Lấy danh sách/chi tiết, query qua URL khi phù hợp |
| HEAD | Metadata tương tự GET nhưng không trả response body |
| POST | Tạo resource hoặc thực hiện action nghiệp vụ |
| PUT | Tạo/thay representation ở URI xác định |
| PATCH | Thay đổi một phần representation |
| DELETE | Yêu cầu xóa resource |
| OPTIONS | Khả năng giao tiếp được hỗ trợ |
| CONNECT | Thiết lập tunnel theo HTTP semantics |
| TRACE | Diagnostic loopback (thường không dùng trong app) |

Ví dụ Favorites: GET /faces để đọc, POST /favorites để thêm, PATCH /favorites/{id} để cập nhật một trường và DELETE /favorites/{id} để bỏ yêu thích. Nếu API dùng PUT, client gửi representation mà endpoint (địa chỉ hoặc thao tác API) yêu cầu.

GET và POST không khác nhau ở việc tự bảo mật. HTTPS/TLS (giao thức bảo vệ dữ liệu khi truyền) bảo vệ dữ liệu truyền tải; query URL dễ xuất hiện trong log/history hơn body, nhưng body vẫn cần được xử lý cẩn thận. Không gửi credential (thông tin chứng thực) qua query, không giả định POST luôn chậm hơn GET. Retry phải dựa vào quy ước và idempotency (tính lặp yêu cầu mà không gây thêm hiệu ứng nghiệp vụ).

## HTTP semantics, status code và retry

| Method | Safe | Idempotent theo HTTP | Ý nghĩa |
| --- | --- | --- | --- |
| GET/HEAD | Có | Có | Đọc representation / metadata |
| POST | Không | Không mặc định | Tạo/xử lý action |
| PUT | Không | Có | Tạo/thay representation tại URI |
| PATCH | Không | Không mặc định | Partial modification |
| DELETE | Không | Có | Xóa resource theo semantics |

Idempotent (không phát sinh hiệu ứng lặp ngoài ý muốn) nghĩa nhiều request giống nhau có intended effect như một request, không nghĩa response/status giống nhau. PUT không bắt buộc server thực hiện delete rồi create. PATCH có thể idempotent tùy patch operation. GET/POST đều cần HTTPS (HTTP qua TLS); body không tự bảo mật hơn query, URL dễ xuất hiện logs/history nên không gửi secret qua query. Không khẳng định POST luôn chậm hơn GET.

```swift
var request = URLRequest(url: URL(string: "https://example.com/items/1")!)
request.httpMethod = "PATCH"
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = try JSONEncoder().encode(["title": "New"])
```

Status: 2xx success HTTP (204 no body), 304 not modified, 400 invalid, 401 unauthenticated/refresh, 403 forbidden, 404 missing, 409 conflict (xung đột thay đổi), 429 rate limit, 5xx server. URLSession transport success không đồng nghĩa HTTP/business success. Retry transient request idempotent, hoặc POST có server idempotency key; backoff/jitter, Retry-After. Không retry charge mù quáng.

## Semantics của request ảnh hưởng retry

HTTP method không chỉ là tên action. GET đọc resource theo semantics an toàn, PUT thay thế trạng thái theo quy ước, PATCH cập nhật phần, POST thường tạo hoặc thực hiện hành động; idempotency (tính lặp không làm thay đổi kết quả mong muốn ngoài lần đầu) là yếu tố rất quan trọng khi timeout. Backend và client cần thống nhất quy ước, không suy luận business thành công từ status đơn độc.

## Kiểm tra kiến thức

### 1. DELETE gọi hai lần có thể 204 rồi 404, còn idempotent?

Có thể vẫn idempotent: trạng thái đích sau một hoặc nhiều lần là resource đã không còn. Response code không bắt buộc giống nhau. Tuy nhiên business API có thể phát sinh side effect khác; quy ước phải định nghĩa. Không retry vô hạn chỉ vì HTTP method có semantics idempotent.

### 2. 401 vs 403?

401 thường yêu cầu authentication hợp lệ, có thể access token thiếu/hết hạn; client xem error quy ước để refresh một lần. 403 biểu thị server hiểu request nhưng từ chối quyền, refresh không nhất thiết giúp. Backend mới kiểm tra resource ownership. UI cần phân biệt session mất và không được cấp quyền.

### 3. PUT vs PATCH?

PUT thường thay thế representation ở URI đích, PATCH mô tả thay đổi một phần. Ví dụ PUT gửi toàn bộ settings, PATCH chỉ đổi favorite flag. PATCH không mặc định idempotent (increment counter có thể tăng nhiều lần). Thực hiện đúng API quy ước và version/concurrency policy.

### Câu hỏi ôn tập bổ sung

**GET an toàn hơn POST?**

Safe HTTP nghĩa read-only intended semantics, không phải security. HTTPS/authorization và input validation cần cho cả hai.

**204 decode JSON?**

204 No Content nghĩa không có response body theo HTTP semantics. API client không nên cố decode JSON model và báo malformed. Dùng EmptyResponse/Void hoặc route-specific success mapping theo quy ước; nếu endpoint bắt buộc trả model thì 204 là protocol mismatch cần xử lý.

## Bài thực hành

Viết bảng quy ước cho lấy face, lưu favorite, xóa favorite và cập nhật tên; nêu status và chính sách retry cho từng endpoint.

**Đề cương phần:** [Phần 4. Networking và giao tiếp backend](README.md)

**Bài tiếp theo:** [REST API với URLSession, Alamofire và Moya](api-client.md)
