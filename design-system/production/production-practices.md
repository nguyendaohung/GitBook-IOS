# Localization, Accessibility, Security và AI-assisted Development

Một ứng dụng chạy đúng chức năng vẫn cần dễ sử dụng, hỗ trợ ngôn ngữ khác nhau, bảo mật và tôn trọng quyền riêng tư. Bài học cung cấp các quy tắc cần kiểm tra trước khi phát hành và khi dùng công cụ AI hỗ trợ lập trình. Mục tiêu là hạn chế lỗi về trải nghiệm, dữ liệu và quy trình.

## Localization và accessibility

String Catalog (.xcstrings) quản lý translation/pluralization; legacy .strings/.stringsdict nếu target (đơn vị sản phẩm build) cần. Không nối câu từ nhiều literal vì ngữ pháp khác nhau. Dùng format localized number/date/currency, locale/time zone rõ ràng. Key có context, translator comment; fallback (phương án dự phòng) language. Test text dài, RTL, Dynamic Type (cơ chế chữ theo cỡ người dùng chọn), VoiceOver (trình đọc màn hình Apple), contrast.

```swift
import Foundation

func remainingItems(_ count: Int) -> String {
    String(localized: "You have \(count) items",
           comment: "Number of items remaining")
}
```

Configure plural variants trong String Catalog; ví dụ không tự xử lý plural bằng if count == 1 cho mọi ngôn ngữ. Giá StoreKit (framework cung cấp giao dịch In-App Purchase) dùng Product.displayPrice, không format currency bằng hardcoded USD.

```swift
import SwiftUI

struct StatusRow: View {
    let connected: Bool
    var body: some View {
        Label(connected ? "Connected" : "Disconnected",
              systemImage: connected ? "checkmark.circle" : "xmark.circle")
            .accessibilityLabel(connected ? "VPN connected" : "VPN disconnected")
    }
}
```

Không dựa chỉ màu xanh/đỏ cho state. UIKit (framework giao diện truyền thống của iOS) dùng accessibilityLabel/value/traits, preferredFont(forTextStyle:), adjustsFontForContentSizeCategory.

## Security và Privacy

Khi phát hành, hãy đối chiếu luồng session ở [Authentication và Security](../ios-system-frameworks/authentication-security.md). Client không đáng tin: backend (máy chủ cung cấp dữ liệu và nghiệp vụ) authorize từng resource, validate order/amount/entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh), idempotency (tính lặp yêu cầu mà không gây thêm hiệu ứng nghiệp vụ), rate limit. HTTPS/ATS (App Transport Security, chính sách an toàn kết nối), trust validation mặc định; pinning thêm ràng buộc khi threat model cần và rotation/backup pins. Không disable certificate check để fix dev. Keychain (dịch vụ lưu credential an toàn của hệ thống) cho token, App Groups (container dùng chung giữa các target được cấp quyền) file protection cho shared data, không lưu SMS/phone/photo không cần thiết. Secure logging redact secrets; avoid clipboard/token deep link. Dependency audit, privacy manifest, ATT/consent và App Store labels khác nhau.

## AI-assisted workflow có kiểm soát

Đưa context tối thiểu: deployment target, architecture, rule style, acceptance criteria, test cases. Yêu cầu AI giải thích trade-off, không gửi secret/client data/code không được phép. Review generated code, xác minh Apple API/version, compile, run tests, profile. Kiểm tra hallucinated API, race, retain cycle, license/security. Không dùng AI output thay bằng chứng kinh nghiệm.

## Review theo hậu quả nếu thay đổi sai

Một PR có localization, analytics và gọi API. Xem text với ngôn ngữ dài, VoiceOver/Dynamic Type; kiểm tra không log token/PII, không bỏ certificate validation; xác minh SDK/API availability, test. Khi dùng AI, cung cấp phạm vi task, quy ước, deployment target và fixture synthetic; reviewer vẫn chịu trách nhiệm diff, correctness, security và license.

## Kiểm tra kiến thức

### 1. String(localized:) có tự xử lý plural mọi ngôn ngữ?

Không chỉ gọi API rồi dùng literal singular/plural tiếng Anh. Cần cấu hình plural variants trong String Catalog hoặc stringsdict theo ngôn ngữ, dùng interpolation/format đúng, test số 0/1/n và RTL. Không nối mảnh câu theo thứ tự tiếng Việt vì ngữ pháp khác nhau.

### 2. Privacy manifest vs ATT?

Privacy manifest mô tả data collection/required-reason API theo yêu cầu platform; ATT là permission liên quan tracking theo định nghĩa Apple. Còn privacy labels và consent nghĩa vụ riêng. Không coi đã có manifest là được tracking; kiểm tra SDK, purpose, consent, retention và báo cáo chính xác.

### 3. AI tạo API không tồn tại xử lý?

Không copy và merge ngay. Kiểm tra documentation/SDK installed, availability, signature và compiler; nếu API chỉ có ở version cao, thêm guard hoặc chọn API compatible. Viết test trọng tâm và review security/concurrency/perf. Không gửi secret hoặc code khách hàng vào service chưa được phép.

### Câu hỏi ôn tập bổ sung

**Tại sao không hardcode API secret?**

App binary, bundle config và request có thể bị phân tích. Secret ký request/merchant/private key phải nằm trên backend hoặc CI secret store, client dùng credential ngắn hạn và scope phù hợp. Obfuscation hoặc xcconfig không biến secret client thành bí mật server; không log token/PII.

**ATT denied có nghĩa không analytics?**

Không đồng nhất; tracking theo Apple definition cần permission, first-party analytics vẫn phải tuân privacy/consent.

## Bài thực hành

- Review một API client có log token/skip trust và sửa; localize screen với plural/RTL, test VoiceOver.
- Review một PR gồm localization, API call và log; phát hiện lộ dữ liệu, hardcoded layout/locale, thiếu kiểm thử và ghi lại tiêu chí chấp nhận.

**Phần tiếp theo:** [Phần 12. Mở rộng: Cross-platform](../cross-platform/README.md)

**Bài trước:** [Dependencies, Signing, CI/CD và App Store Release](release.md)

**Bài tiếp theo:** [Mở rộng: Cross-platform](../cross-platform/README.md)
