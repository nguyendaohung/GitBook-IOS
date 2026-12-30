# Localization, Accessibility, Security và AI-assisted Development

Khi app phát hành, correctness còn gồm bản địa hóa, bảo mật, quyền riêng tư, accessibility và cách review thay đổi do AI hỗ trợ. Cần tách rule của hệ điều hành, hệ thống backend và trách nhiệm developer; không bỏ qua test chỉ vì code compile.

## Localization và accessibility

String Catalog (.xcstrings) quản lý translation/pluralization; legacy .strings/.stringsdict nếu target cần. Không nối câu từ nhiều literal vì ngữ pháp khác nhau. Dùng format localized number/date/currency, locale/time zone rõ ràng. Key có context, translator comment; fallback language. Test text dài, RTL, Dynamic Type, VoiceOver, contrast.

```swift
import Foundation

func remainingItems(_ count: Int) -> String {
    String(localized: "You have \(count) items",
           comment: "Number of items remaining")
}
```

Configure plural variants trong String Catalog; ví dụ không tự xử lý plural bằng if count == 1 cho mọi ngôn ngữ. Giá StoreKit dùng Product.displayPrice, không format currency bằng hardcoded USD.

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

Không dựa chỉ màu xanh/đỏ cho state. UIKit dùng accessibilityLabel/value/traits, preferredFont(forTextStyle:), adjustsFontForContentSizeCategory.

## Security và Privacy

Khi phát hành, hãy đối chiếu luồng session ở [Authentication và Security](../ios-system-frameworks/authentication-security.md). Client không đáng tin: backend authorize từng resource, validate order/amount/entitlement, idempotency, rate limit. HTTPS/ATS, trust validation mặc định; pinning thêm ràng buộc khi threat model cần và rotation/backup pins. Không disable certificate check để fix dev. Keychain cho token, App Groups file protection cho shared data, không lưu SMS/phone/photo không cần thiết. Secure logging redact secrets; avoid clipboard/token deep link. Dependency audit, privacy manifest, ATT/consent và App Store labels khác nhau.

## AI-assisted workflow có kiểm soát

Đưa context tối thiểu: deployment target, architecture, rule style, acceptance criteria, test cases. Yêu cầu AI giải thích trade-off, không gửi secret/client data/code không được phép. Review generated code, xác minh Apple API/version, compile, run tests, profile. Kiểm tra hallucinated API, race, retain cycle, license/security. Không dùng AI output thay bằng chứng kinh nghiệm.


## Kiểm tra kiến thức

**Tại sao không hardcode API secret?**

App binary có thể inspect; secret ở backend/CI secret store, client dùng short-lived credentials.

**ATT denied có nghĩa không analytics?**

Không đồng nhất; tracking theo Apple definition cần permission, first-party analytics vẫn phải tuân privacy/consent.

**String(localized:) có tự xử lý plural mọi ngôn ngữ?**

Cần String Catalog/stringsdict plural variants và context; format locale, test translations/RTL.

**Privacy manifest vs ATT?**

Manifest mô tả data/required-reason APIs theo requirements; ATT permission cho tracking theo Apple definition; labels/consent là layer riêng.

**AI tạo API không tồn tại xử lý?**

Đối chiếu docs/SDK version, compile/test, review concurrency/security/license, không gửi secret/user data ngoài policy.

## Bài thực hành

- Review một API client có log token/skip trust và sửa; localize screen với plural/RTL, test VoiceOver.
- Review một PR gồm localization, API call và log; phát hiện lộ dữ liệu, hardcoded layout/locale, thiếu kiểm thử và ghi lại tiêu chí chấp nhận.

**Bài trước:** [Dependencies, Signing, CI/CD và App Store Release](release.md)

**Phần tiếp theo:** [Phần 12. Mở rộng: Cross-platform](../cross-platform/README.md)
