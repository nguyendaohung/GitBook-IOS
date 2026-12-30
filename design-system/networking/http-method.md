# HTTP METHOD

* **GET**: được sử dụng để lấy thông tin từ sever theo url đã cung cấp.&#x20;
* **HEAD**: giống với GET nhưng response trả về không có body, chỉ có header&#x20;
* **POST**: gửi thông tin tới sever thông qua các biểu mẫu http( đăng kí chả hạn..)&#x20;
* **PUT:** được sử dụng để cập nhật toàn bộ tài nguyên trên server.
* **PATCH**: chỉ cập nhật (thay đổi) một phần thông tin của tài nguyên đã có trên server.DELETE: xóa tài nguyên trên server. **CONNECT**: thiết lập một kết nối tới server theo URI.&#x20;
* **OPTIONS**: mô tả các tùy chọn giao tiếp cho resource.&#x20;
* **TRACE**: thực hiện một bài test loop - back theo đường dẫn đến resource.



* Phương thức `GET` được sử dụng khi bạn muốn lấy dữ liệu từ server. Yêu cầu `GET` gửi thông tin từ client tới server qua URL của request. Thông thường, các tham số truyền vào `GET` được thêm vào URL dưới dạng query string(dấu "?" trong url). Phương thức này thường được sử dụng để lấy dữ liệu một cách nhanh chóng và dễ dàng, tuy nhiên, nó có một giới hạn về kích thước của URL, do đó nó không thích hợp để gửi dữ liệu lớn.
* Phương thức `POST`, ngược lại, được sử dụng khi bạn muốn gửi dữ liệu từ client tới server để thực hiện một hành động cụ thể như tạo mới, cập nhật hoặc xóa dữ liệu. Yêu cầu `POST` gửi thông tin từ client tới server qua phần thân (body) của request. Phương thức này thường mang dữ liệu trong body. POST không mặc nhiên bảo mật hay chậm hơn GET; bảo mật đường truyền phụ thuộc HTTPS/TLS và cách server/client xử lý dữ liệu.
*   Trong Swift, `PATCH` và `PUT` là hai phương thức khác nhau được sử dụng để cập nhật tài nguyên trên server. Dưới đây là sự khác biệt giữa `PATCH` và `PUT`:

    1. Mục đích sử dụng:
    2. `PUT` được sử dụng để cập nhật toàn bộ tài nguyên trên server.
    3. `PATCH` được sử dụng để cập nhật một phần thông tin của tài nguyên trên server.
    4. Nội dung của yêu cầu:
    5. Trong yêu cầu `PUT`, toàn bộ nội dung (data) của tài nguyên mới cần được gửi đến server để thay thế toàn bộ thông tin của tài nguyên đã có trên server.
    6. Trong yêu cầu `PATCH`, chỉ những thông tin cần được cập nhật (thay đổi) trên tài nguyên đã có trên server mới được gửi đi.
    7. Tác động lên tài nguyên trên server:
    8. Yêu cầu `PUT` thay thế toàn bộ thông tin của tài nguyên đã có trên server bằng thông tin mới.
    9. Yêu cầu `PATCH` chỉ cập nhật (thay đổi) một phần thông tin của tài nguyên đã có trên server.
    10. Thứ tự thực hiện yêu cầu:
    11. Yêu cầu `PUT` biểu thị việc tạo hoặc thay thế trạng thái tài nguyên tại URI; không bắt buộc server xóa rồi tạo lại.
    12. Yêu cầu `PATCH` áp dụng thay đổi theo patch format mà API hỗ trợ; chi tiết thực thi do server quyết định.

    Vì vậy, khi sử dụng các phương thức `PUT` và `PATCH`, cần phải xác định rõ mục đích và nội dung của yêu cầu, để đảm bảo gửi đúng yêu cầu tới server và thực hiện chức năng mong muốn. Nếu muốn cập nhật toàn bộ thông tin của tài nguyên, thì nên sử dụng `PUT`, còn nếu chỉ muốn cập nhật một phần thông tin của tài nguyên thì nên sử dụng `PATCH`.

## Kiến thức bổ sung

### HTTP semantics, status code và retry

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

## Kiểm tra kiến thức

**Câu 1: DELETE gọi hai lần có thể 204 rồi 404, còn idempotent?**

Có thể vẫn idempotent: trạng thái đích sau một hoặc nhiều lần là resource đã không còn. Response code không bắt buộc giống nhau. Tuy nhiên business API có thể phát sinh side effect khác; contract phải định nghĩa. Không retry vô hạn chỉ vì HTTP method có semantics idempotent.

**Câu 2: 401 vs 403?**

401 thường yêu cầu authentication hợp lệ, có thể access token thiếu/hết hạn; client xem error contract để refresh một lần. 403 biểu thị server hiểu request nhưng từ chối quyền, refresh không nhất thiết giúp. Backend mới kiểm tra resource ownership. UI cần phân biệt session mất và không được cấp quyền.

**Câu 3: PUT vs PATCH?**

PUT thường thay thế representation ở URI đích, PATCH mô tả thay đổi một phần. Ví dụ PUT gửi toàn bộ settings, PATCH chỉ đổi favorite flag. PATCH không mặc định idempotent (increment counter có thể tăng nhiều lần). Thực hiện đúng API contract và version/concurrency policy.
