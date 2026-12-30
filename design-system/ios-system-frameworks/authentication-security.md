# Authentication và Security: từ Sign In tới phiên đăng nhập

Hãy hình dung người dùng vừa cài Watch Faces Gallery và bấm Sign in with Apple. App cần biết họ là ai để lấy danh sách yêu thích và quyền premium. Nhưng màn hình báo đăng nhập thành công không phải bằng chứng rằng người này được truy cập dữ liệu của một tài khoản bất kỳ. Ta phải phân biệt **authentication** (xác minh danh tính) với **authorization** (kiểm tra quyền đối với hành động hoặc dữ liệu cụ thể). Backend chịu trách nhiệm thực thi cả hai ở các API được bảo vệ.

## Từ nhà cung cấp danh tính đến server session

OAuth 2.0 là cơ chế cấp quyền cho ứng dụng truy cập tài nguyên. OpenID Connect (OIDC) bổ sung lớp xác thực danh tính bằng ID token. Với luồng OAuth/OIDC tương tác trên native app, dùng SDK chính thức hoặc trình duyệt xác thực hệ thống như ASWebAuthenticationSession, Authorization Code + PKCE, redirect URI đã đăng ký và các biện pháp bảo vệ theo tài liệu provider. Không tự dựng form thu mật khẩu của Google/Apple. PKCE gắn authorization code với verifier của client; state liên kết callback với request ban đầu; nonce (khi dùng OIDC) liên kết ID token với lần xác thực cụ thể. Những giá trị này không thay thế nhau.

```text
Người dùng     iOS app              Identity provider           Backend app
   | Chọn login   |                         |                        |
   |------------->| Auth request / challenge|                        |
   |              |------------------------>|                        |
   |              |<-- code, credential ----|                        |
   |              |---- credential + context ---------------------->|
   |              |                         |<-- verify/exchange ----|
   |              |                         |--- kết quả ----------->|
   |              |<-------- app access token + refresh token --------|
   |              |-------- API Authorization: Bearer access -------->|
   |              |<-------- dữ liệu đã kiểm tra quyền ----------------|
```

Backend xác minh credential theo provider: chữ ký bằng public key tin cậy, issuer, audience, hạn sử dụng và nonce khi áp dụng, rồi liên kết tài khoản với định danh ổn định do provider cấp (ví dụ issuer + subject). Khi flow yêu cầu, backend đổi authorization code một lần tại token endpoint; client secret/private key thuộc backend chứ không nhúng trong app. Email hoặc user ID gửi tùy ý từ client không đủ để chứng minh danh tính. Với Apple, tên/email có thể chỉ được cung cấp lần cấp quyền đầu tiên, vì vậy lưu dữ liệu cần thiết và không giả định lần sau luôn có.

Backend sau đó cấp **phiên của chính dịch vụ**. Access token của app dùng gọi API app, không phải Apple identity token hay Google access token. Refresh token dùng để lấy access token mới, không dùng thay access token cho API dữ liệu. Backend vẫn kiểm tra ownership/role của resource, chẳng hạn người A không thể đọc favorites của người B chỉ bằng cách đổi user ID trên URL.

### Minh họa nhận Apple credential trên iOS

Trong Xcode bật capability Sign in with Apple; dùng AuthenticationServices để thực hiện yêu cầu của người dùng. Đoạn dưới chỉ minh họa bước đóng gói credential sau khi hệ thống trả ASAuthorizationAppleIDCredential, không phải một flow hoàn chỉnh. Trước đó cần cấu hình request, state/nonce và challenge theo contract backend; xác minh callback tương ứng với lần yêu cầu, gửi qua HTTPS. Backend mới là nơi xác minh credential và quyết định tạo session.

```swift
import Foundation
import AuthenticationServices

struct AppleLoginPayload: Encodable {
    let identityToken: String
    let authorizationCode: String
}

enum AppleCredentialError: Error { case missingCredential }

func makePayload(from credential: ASAuthorizationAppleIDCredential) throws -> AppleLoginPayload {
    guard let tokenData = credential.identityToken,
          let codeData = credential.authorizationCode,
          let token = String(data: tokenData, encoding: .utf8),
          let code = String(data: codeData, encoding: .utf8),
          !token.isEmpty, !code.isEmpty else {
        throw AppleCredentialError.missingCredential
    }
    return AppleLoginPayload(identityToken: token, authorizationCode: code)
}
```

Không log payload, không nhét token vào URL/deep link và không lưu provider credential lâu hơn nhu cầu. Khi backend trả session, chỉ công bố state authenticated sau khi đã xử lý yêu cầu lưu credential an toàn thành công. Nếu login bị hủy, giữ trạng thái chưa đăng nhập; phân biệt hủy chủ động và lỗi mạng.

## Phiên đăng nhập khi mở lại ứng dụng

Một cách tổ chức phổ biến là giữ access token ngắn hạn trong memory, lưu refresh token trong Keychain với accessibility phù hợp. Nếu sản phẩm cần giữ access token qua lần mở app, dùng Keychain và vẫn kiểm tra expiry/session; không đặt token vào UserDefaults, App Group, crash report hay analytics. UserDefaults dành cho preferences, không phải credential store.

| Tình huống | iOS app | Backend |
| --- | --- | --- |
| Login lần đầu | Hoàn tất provider flow, nhận và lưu session | Xác minh credential, liên kết account, cấp token |
| Mở lại app | Đọc credential, refresh hoặc bootstrap session, hiển thị loading | Xác thực session và trả quyền/dữ liệu hiện tại |
| Access token hết hạn | Yêu cầu refresh một lần cho các request đang chờ | Kiểm tra refresh token, rotation/revoke theo chính sách |
| Không có mạng | Hiển thị offline/retry theo chính sách cache | Không cấp quyền mới khi chưa xác nhận |
| Session bị revoke/hết hạn | Xóa credential tương ứng, chuyển login khi lỗi xác thực được xác nhận | Từ chối refresh, hủy session |
| Logout | Hủy request, xóa credential/cache riêng tư, cập nhật UI | Thu hồi refresh token/session khi có kết nối |

Không coi lỗi timeout hay 5xx là lý do logout ngay. Chỉ kết thúc phiên khi có tín hiệu xác thực rõ theo API contract, chẳng hạn refresh token bị thu hồi. HTTP 403 thường là thiếu quyền, không phải cứ gặp 403 thì refresh. Một số hệ thống dùng access JWT có expiry, một số dùng opaque token; client không tự biến việc decode token thành xác minh chữ ký hoặc cấp quyền.

## Refresh token khi nhiều request cùng hết hạn

Giả sử màn hình Home gửi ba API đồng thời và cả ba trả 401 do token hết hạn. Nếu từng request tự refresh, rotation có thể khiến token cũ bị vô hiệu và làm các request còn lại thất bại dù người dùng hợp lệ. Thay vào đó, SessionManager sở hữu một tác vụ refresh (single-flight); các caller chờ cùng tác vụ. Nếu refresh thành công, cập nhật bộ credential trước khi cho phép retry; nếu thất bại, phân loại lỗi rồi quyết định retry hay kết thúc phiên.

```text
API A --401--+
API B --401--+--> SessionManager --> refresh (một tác vụ)
API C --401--+                       |
                            lưu session mới hoặc báo lỗi
                                     |
                       A/B/C chờ kết quả, retry có giới hạn
```

Đánh dấu request đã retry để tránh vòng lặp 401. Refresh endpoint phải đi qua client không tự intercept refresh. Không tự lặp POST thanh toán khi chưa có idempotency contract. Khi logout hoặc đổi account, tăng session generation và hủy tác vụ; mỗi kết quả refresh phải kiểm tra generation trước khi ghi token, tránh phiên cũ xuất hiện trở lại. Actor giúp bảo vệ mutable state nhưng có thể reenter tại await; xem [Swift Concurrency](../multi-thread/structured-concurrency.md). SessionManager cũng cần xử lý việc Keychain ghi refresh token mới thất bại, không đánh dấu phiên sẵn sàng khi chưa hoàn thành.

## Bảo mật theo từng lớp

**Khi lưu dữ liệu:** [Keychain và LocalAuthentication](../data-stroage/keychain-access.md) giải thích cách bảo vệ credential, chọn accessibility và Face ID. Face ID xác thực người dùng trên thiết bị; không tự xác nhận danh tính với server. Secure Enclave hỗ trợ bảo vệ một số khóa và thao tác mật mã, không phải nơi lưu tùy ý mọi chuỗi token. App Groups chia sẻ dữ liệu giữa targets, không thay Keychain.

**Khi truyền dữ liệu:** HTTPS/TLS với system trust validation và ATS là nền tảng. Certificate/public key pinning có thể thêm ràng buộc theo threat model, nhưng phải thiết kế backup/rotation, xử lý hết hạn chứng chỉ và kiểm thử; không tắt kiểm tra certificate khi pin mismatch. Client không được tin mọi server certificate để tránh lỗi môi trường dev.

**Khi truy cập tài nguyên:** Backend kiểm tra quyền trên mọi request, validate input, rate limit và quản lý vòng đời token. Không hardcode merchant secret hay private API key trong app bundle. App Attest/DeviceCheck có thể hỗ trợ đánh giá tính toàn vẹn hoặc chống lạm dụng ở một số mô hình, nhưng không thay authentication/authorization.

**Khi đăng xuất:** Hủy task đang dùng phiên, xóa token, dọn dữ liệu riêng tư theo chính sách. Khi offline, local logout vẫn phải bảo vệ người dùng trên thiết bị; không tuyên bố đã revoke server nếu request chưa thành công. Nếu yêu cầu nghiệp vụ cần thu hồi từ xa, thiết kế vòng đời và expiry phía server.

## Bài thực hành

Vẽ flow Sign in with Apple và refresh token cho Watch Faces. Xác định rõ API login, refresh, revoke và favorites; mỗi API nhận gì, ai kiểm tra và khi nào app cập nhật state. Test lần đầu login, login bị hủy, bootstrap offline, 3 request 401 đồng thời, refresh rotation, logout trong lúc refresh, truy cập resource người khác, Keychain write failure và token không xuất hiện trong log. Không dùng credential thật trong fixture.

Tài liệu: [AuthenticationServices](https://developer.apple.com/documentation/authenticationservices), [Sign in with Apple REST API](https://developer.apple.com/documentation/signinwithapplerestapi), [RFC 8252 — OAuth 2.0 for Native Apps](https://www.rfc-editor.org/rfc/rfc8252), [Keychain Services](https://developer.apple.com/documentation/security/keychain-services).

**Bài trước:** [Message Filter Extension và App Groups](message-filter.md)

**Bài tiếp theo:** [External Payment và QR Code](payment-qr.md)
