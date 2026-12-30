# Phần 4. Networking và giao tiếp backend

Khi mở danh sách Watch Faces, app gửi request tới server, nhận HTTP (giao thức trao đổi request và response) response và chuyển dữ liệu thành model để hiển thị. Một request thành công về mặt vận chuyển vẫn có thể chứa HTTP error hoặc JSON (định dạng dữ liệu văn bản có cấu trúc) sai quy ước. Từ pipeline (chuỗi bước xử lý) này, chúng ta mở rộng sang network monitoring, VPN (mạng riêng ảo) và đo tốc độ.

**Mục tiêu:** Thiết kế request/response, xử lý error, cancellation (yêu cầu hủy tác vụ), retry và pagination (phân trang dữ liệu); phân biệt HTTP, tầng kết nối và VPN.

## Lộ trình trong phần này

1. [HTTP Method, Status Code và Idempotency](http-method.md) — App không nên chọn GET/POST chỉ theo tên chức năng trên UI.
2. [REST API với URLSession, Alamofire và Moya](api-client.md) — Từ một URLRequest, app nhận bytes và response, kiểm tra HTTP status, decode DTO (đối tượng truyền dữ liệu) rồi chuyển sang Domain Model (mô hình nghiệp vụ).
3. [Network.framework và NetworkExtension (VPN)](network-vpn.md) — Network monitoring trả trạng thái đường kết nối, nhưng không bảo đảm API (giao diện giao tiếp giữa các thành phần/hệ thống) reachable.
4. [Speed Test: Download, Upload và Latency](speed-test.md) — Speed Test phải định nghĩa đang đo throughput hay latency.

## Thực hành cuối phần

Viết client lấy /faces, nhận 200/401/500 và JSON sai; mô phỏng mất mạng, timeout, pagination và cancellation; quan sát error được hiển thị đúng.

Chỉ chuyển sang phần kế tiếp khi có thể giải thích kết quả và lỗi thường gặp bằng lời của mình.
