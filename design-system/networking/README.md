# Phần 4. Networking và giao tiếp backend

Khi mở danh sách Watch Faces, app gửi request tới server, nhận HTTP response và chuyển dữ liệu thành model để hiển thị. Một request thành công về mặt vận chuyển vẫn có thể chứa HTTP error hoặc JSON sai contract. Từ pipeline này, chúng ta mở rộng sang network monitoring, VPN và đo tốc độ.

**Mục tiêu:** Thiết kế request/response, xử lý error, cancellation, retry và pagination; phân biệt HTTP, tầng kết nối và VPN.

## Lộ trình trong phần này

1. [HTTP Method, Status Code và Idempotency](http-method.md) — App không nên chọn GET/POST chỉ theo tên chức năng trên UI.
2. [REST API với URLSession, Alamofire và Moya](api-client.md) — Từ một URLRequest, app nhận bytes và response, kiểm tra HTTP status, decode DTO rồi chuyển sang Domain Model.
3. [Network.framework và NetworkExtension (VPN)](network-vpn.md) — Network monitoring trả trạng thái đường kết nối, nhưng không bảo đảm API reachable.
4. [Speed Test: Download, Upload và Latency](speed-test.md) — Speed Test phải định nghĩa đang đo throughput hay latency.

## Thực hành cuối phần

Viết client lấy /faces, nhận 200/401/500 và JSON sai; mô phỏng mất mạng, timeout, pagination và cancellation; quan sát error được hiển thị đúng.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
