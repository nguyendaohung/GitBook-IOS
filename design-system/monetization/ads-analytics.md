# Ads, Analytics và Attribution

Quảng cáo cung cấp một hình thức kiếm tiền, Analytics (thu thập và phân tích sự kiện sử dụng) giúp đo hành vi sử dụng, còn Attribution (gắn kết quả với nguồn acquisition/campaign) giúp xác định nguồn người dùng đến ứng dụng. Ví dụ, ứng dụng miễn phí có thể hiển thị quảng cáo và chỉ loại quảng cáo khi quyền premium được xác nhận. Bài học giải thích từng loại sự kiện, cách đo và quyền riêng tư.

## Cách hoạt động

Ad lifecycle (vòng đời) có thể idle/loading/ready/showing/failure; chỉ show tại điểm phù hợp nếu verified entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh) và consent cho phép. Analytics schema (cấu trúc và quy tắc dữ liệu) xác định tên event, parameters được phép và cách dedup. Attribution xử lý campaign trong giới hạn privacy; không đo bằng cách đưa PII hoặc token vào event.

## Các khái niệm và cách sử dụng

Ads: banner, interstitial (điểm chuyển tự nhiên), rewarded (user opt-in, reward sau callback hợp lệ), native. Analytics ghi event để phân tích hành vi; attribution nối install/conversion với campaign trong giới hạn privacy. CV không ghi vendor SDK (bộ công cụ và thư viện phát triển), ví dụ AdMob/Firebase/AppsFlyer chỉ là công nghệ tham khảo.

### Flow và state

* SDK init sau config/consent phù hợp; load → ready → present → impression/click → dismiss/fail. Reload sau full-screen ad, không giữ controller cũ, chỉ present trên main actor khi view visible.
* Frequency cap, no-fill là bình thường, timeout/fallback (phương án dự phòng), offline; premium entitlement quyết định ads, không spam lúc app launch.
* Rewarded: reward callback khác dismiss; cấp reward idempotent (không phát sinh hiệu ứng lặp ngoài ý muốn), server-side (xử lý ở phía backend) verification nếu cần, không cấp từ click.
* Analytics event schema: name, properties, timestamp, session/user ID theo consent; tránh PII, số điện thoại/SMS, token, ảnh. Dedup event purchase theo transaction ID. Funnel (chuỗi bước chuyển đổi của người dùng) onboarding → paywall (màn hình giới thiệu gói trả phí) → purchase → retention; phân biệt revenue và conversion.
* Attribution: campaign/source, install vs re-engagement, ATT (App Tracking Transparency, quyền liên quan tracking) nếu tracking theo định nghĩa Apple; không fingerprint để bypass. SKAdNetwork/AdAttributionKit hỗ trợ attribution privacy-preserving, dữ liệu aggregated/delayed, không đảm bảo user-level mapping.
* Consent, ATT, privacy manifest và App Store privacy labels là các yêu cầu khác nhau; kiểm tra SDK/version, data collection và vùng pháp lý.

```swift
protocol AnalyticsTracking {
    func track(_ name: String, properties: [String: String])
}

struct PaywallTracker {
    let analytics: any AnalyticsTracking

    func shown(source: String) {
        analytics.track("paywall_view", properties: ["source": source])
    }
}
```

Inject adapter thay vì gọi vendor SDK khắp codebase, test event name/properties và purchase dedup.

**Liên hệ:** Call ID/FastVPN ads, analytics, attribution; Watch Faces subscription.

## Ads và Analytics chuyên sâu

### Ad format và state

| Format | Khi dùng | Lỗi thường gặp |
| --- | --- | --- |
| Banner | Vùng ổn định không che content | Layout nhảy, refresh quá nhiều |
| Interstitial | Điểm chuyển tự nhiên | Present khi screen chưa visible, spam |
| Rewarded | User opt-in đổi reward | Grant khi dismiss thay vì earned |
| Native | Content tích hợp layout | Thiếu ad label/privacy |

```text
idle -> loading -> ready -> presenting -> dismissed -> idle
             -> failed/no-fill -> bounded retry/fallback
```

Check entitlement/consent lại trước present vì premium có thể đổi trong lúc load. Chỉ một full-screen ad tại một thời điểm, main actor, visible VC. No-fill bình thường, không retry loop; frequency cap và test ad unit. Rewarded server verification nếu reward có giá trị, dedup event ID.

```swift
enum AdState { case idle, loading, ready, presenting }

@MainActor
final class AdGate {
    private(set) var state: AdState = .idle
    var isPremium = false

    func beginLoad() -> Bool {
        guard !isPremium, state == .idle else { return false }
        state = .loading
        return true
    }

    func loaded() { state = isPremium ? .idle : .ready }

    func beginPresentation() -> Bool {
        guard !isPremium, state == .ready else { return false }
        state = .presenting
        return true
    }

    func finished() { state = .idle }
}
```

Vendor-neutral gate; SDK adapter thực hiện load/present/callback. Khi premium/logout đổi, invalidate loaded ad, handle stale callbacks bằng generation.

### Analytics schema và funnel

onboarding_view → onboarding_complete → paywall_view → purchase_start → purchase_success/cancel/error → renewal/retention. Event name/properties có schema/version, source/placement/productID hợp lệ; purchase_success sau verified transaction, dedup transaction ID (không gửi receipt/token). Impression theo SDK callback, không đếm load là impression. Offline queue bounded size, retry/consent/timestamp; không log PII/SMS/ảnh/phone.

### Attribution và privacy

Attribution đo install/re-engagement nguồn campaign. Last-touch, window, aggregation và delay khiến provider chênh lệch. ATT tracking khác first-party analytics; không fingerprint/bypass denied. SKAdNetwork/AdAttributionKit privacy-preserving, không guarantee user-level mapping. Privacy labels, manifest, consent/ATT và region policy là các layer riêng; audit SDK version/behavior.

## Từ event quảng cáo tới đo lường doanh thu

Ad SDK load creative theo format/config, app show khi placement hợp lệ và scene phù hợp. Callback completion/reward khác callback dismiss. Analytics ghi event schema có purpose rõ như paywall_view, purchase_started, entitlement_granted; attribution liên kết acquisition với campaign theo consent/platform. Không coi số event revenue client là báo cáo tiền thanh toán chính thức.

## Kiểm tra kiến thức

### 1. ATT denied có chạy ads được không?

Có thể có quảng cáo không tracking tùy SDK/config và policy. ATT điều chỉnh tracking theo định nghĩa Apple, không đồng nghĩa mọi quảng cáo hoặc first-party measurement bị cấm. Cấu hình SDK phù hợp consent, tránh workaround fingerprinting và khai báo privacy đúng.

### 2. Rewarded ad đóng màn hình có cấp reward?

Không cấp chỉ vì dismiss. Dùng callback reward hoặc server-side verification theo integration, lưu reward/idempotency phù hợp; nếu người dùng đóng trước điều kiện hoàn thành thì không mặc định cấp. Tách adLoaded, shown, rewardEarned, dismissed, failed để test.

### 3. Analytics revenue khác store report?

Analytics event phản ánh dữ liệu client/backend gửi và có thể thiếu duplicate hoặc khác cách quy đổi/thuế. Báo cáo App Store/gateway là nguồn đối soát tài chính theo quy ước. Dùng transaction ID dedup, không gửi token/PII và thiết kế funnel riêng cho business metrics.

### Câu hỏi ôn tập bổ sung

**Interstitial không load?**

Kiểm tra no-fill/network/consent/test ad unit, fallback UI, retry bounded.

**Analytics khác attribution?**

Hành vi trong app vs nguồn acquisition/conversion, dữ liệu privacy khác nhau.

**Ad load success nhưng không show?**

Expired, screen not active, concurrent presentation, premium/consent hoặc SDK error.

**User mua premium khi ad đang loading?**

Recheck entitlement/consent trước present, invalidate loaded ad và guard stale callback; không show full-screen ad sau premium.

**Analytics event nào không nên ghi?**

Token/receipt, SMS/phone/photo/PII không cần thiết. Dùng schema, sanitized IDs, consent, bounded queue và transaction dedup.

## Bài thực hành

- Test AdGate premium đổi khi load, duplicate tap, reward dedup; fake analytics assert schema/event.
- Thiết kế event view_face, tap_purchase và purchase_verified, phân biệt event click với purchase đã xác minh; test premium/consent.

**Phần tiếp theo:** [Phần 11. Testing, Performance và Release](../production/README.md)

**Bài trước:** [StoreKit 1/2: In-App Purchase, Subscription và Entitlement](storekit.md)

**Bài tiếp theo:** [Testing, Performance và Release](../production/README.md)
