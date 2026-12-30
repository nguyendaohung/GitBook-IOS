# HTTP Method, Status Code và Idempotency

App không nên chọn GET/POST chỉ theo tên chức năng trên UI. HTTP method mô tả contract của thao tác với resource, status code biểu diễn kết quả và idempotency liên quan đến việc retry an toàn. Backend là phía quyết định tính nhất quán của dữ liệu.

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

Ví dụ Favorites: GET /faces để đọc, POST /favorites để thêm, PATCH /favorites/{id} để cập nhật một trường và DELETE /favorites/{id} để bỏ yêu thích. Nếu API dùng PUT, client gửi representation mà endpoint yêu cầu.

GET và POST không khác nhau ở việc tự bảo mật. HTTPS/TLS bảo vệ dữ liệu truyền tải; query URL dễ xuất hiện trong log/history hơn body, nhưng body vẫn cần được xử lý cẩn thận. Không gửi credential qua query, không giả định POST luôn chậm hơn GET. Retry phải dựa vào contract và idempotency.

## HTTP semantics, status code và retry

| Method | Safe | Idempotent theo HTTP | Ý nghĩa |
| --- | --- | --- | --- |
| GET/HEAD | Có | Có | Đọc representation / metadata |
| POST | Không | Không mặc định | Tạo/xử lý action |
| PUT | Không | Có | Tạo/thay representation tại URI |
| PATCH | Không | Không mặc định | Partial modification |
| DELETE | Không | Có | Xóa resource theo semantics |

Idempotent nghĩa nhiều request giống nhau có intended effect như một request, không nghĩa response/status giống nhau. PUT không bắt buộc server thực hiện delete rồi create. PATCH có thể idempotent tùy patch operation. GET/POST đều cần HTTPS; body không tự bảo mật hơn query, URL dễ xuất hiện logs/history nên không gửi secret qua query. Không khẳng định POST luôn chậm hơn GET.

```swift
var request = URLRequest(url: URL(string: "https://example.com/items/1")!)
request.httpMethod = "PATCH"
request.setValue("application/json", forHTTPHeaderField: "Content-Type")
request.httpBody = try JSONEncoder().encode(["title": "New"])
```

Status: 2xx success HTTP (204 no body), 304 not modified, 400 invalid, 401 unauthenticated/refresh, 403 forbidden, 404 missing, 409 conflict, 429 rate limit, 5xx server. URLSession transport success không đồng nghĩa HTTP/business success. Retry transient request idempotent, hoặc POST có server idempotency key; backoff/jitter, Retry-After. Không retry charge mù quáng.

## Kiểm tra kiến thức

**PUT vs PATCH?**

PUT thay representation tại URI, PATCH partial changes theo patch semantics.

**DELETE gọi hai lần có thể 204 rồi 404, còn idempotent?**

Có, intended state resource deleted không đổi.

**401 vs 403?**

401 thiếu/invalid authentication; 403 server từ chối authorization, không tự refresh vô hạn.

**GET an toàn hơn POST?**

Safe HTTP nghĩa read-only intended semantics, không phải security. HTTPS/authorization và input validation cần cho cả hai.

**204 decode JSON?**

Không, response không body; xử lý riêng.

## Bài thực hành

Viết bảng contract cho lấy face, lưu favorite, xóa favorite và cập nhật tên; nêu status và chính sách retry cho từng endpoint.

**Đề cương phần:** [Phần 4. Networking và giao tiếp backend](README.md)

**Bài tiếp theo:** [REST API với URLSession, Alamofire và Moya](api-client.md)
