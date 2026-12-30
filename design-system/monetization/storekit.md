# StoreKit 1/2: In-App Purchase, Subscription và Entitlement

In-App Purchase (IAP – mua hàng trong ứng dụng) cho phép người dùng mua sản phẩm số hoặc gói đăng ký qua hệ thống của Apple. StoreKit (framework cung cấp giao dịch In-App Purchase) là framework hỗ trợ tải sản phẩm, thực hiện giao dịch và kiểm tra quyền sử dụng. Chúng ta cần phân biệt người dùng đã thực hiện giao dịch với việc ứng dụng đã cấp đúng quyền premium.

## Cách hoạt động

Khi người dùng bấm nút mua Premium, ứng dụng và StoreKit thực hiện theo từng bước sau:

1. Ứng dụng tải thông tin sản phẩm và hiển thị giá do StoreKit cung cấp.
2. Người dùng xác nhận mua. StoreKit trả về kết quả: thành công có thể xác minh, giao dịch chưa xác minh, đang chờ hoặc người dùng hủy.
3. Nếu giao dịch hợp lệ, cấp đúng quyền (Entitlement) cho người dùng. Backend (máy chủ cung cấp dữ liệu và nghiệp vụ) xác nhận và lưu giao dịch nếu quyền thuộc về dịch vụ máy chủ.
4. Chỉ gọi `finish()` sau khi cấp quyền thành công. Nếu giao dịch được gửi lại, nhận diện bằng transaction ID để không cấp hai lần.
5. Khi mở lại ứng dụng, đọc quyền hiện tại và theo dõi giao dịch mới qua `Transaction.updates`.

Apple xử lý giao dịch và thanh toán theo hệ thống IAP; ứng dụng chịu trách nhiệm hiển thị trạng thái và hệ thống cấp quyền chịu trách nhiệm xác nhận quyền.

## Các khái niệm và cách sử dụng

StoreKit bán nội dung hoặc dịch vụ số theo quy định của App Store. Có bốn loại sản phẩm cần phân biệt:

- **Consumable:** sản phẩm tiêu hao, ví dụ mua 100 lượt sử dụng rồi dùng dần.
- **Non-consumable:** sản phẩm mua một lần, ví dụ mở khóa vĩnh viễn một tính năng theo chính sách giao dịch.
- **Auto-renewable subscription:** gói thuê bao tự động gia hạn nếu đủ điều kiện, ví dụ Premium hàng tháng.
- **Non-renewing subscription:** gói có thời hạn không tự gia hạn; ứng dụng hoặc máy chủ quản lý quyền theo thời gian và giao dịch.

StoreKit 1 sử dụng SKProductsRequest, SKPaymentQueue và receipt. StoreKit 2 (iOS 15 trở lên) cung cấp Product, Transaction, async/await và xác minh giao dịch có chữ ký.

### Purchase flow

```swift
import StoreKit

enum PurchaseOutcome { case active, pending, cancelled }
enum PurchaseError: Error { case unverified, unsupportedProduct, entitlementUnavailable }

@MainActor
final class PremiumStore {
    private let premiumIDs: Set<String> = ["com.example.faces.premium",
                                           "com.example.faces.monthly"]
    private(set) var activeIDs = Set<String>()

    func refresh() async {
        var ids = Set<String>()
        for await result in Transaction.currentEntitlements {
            guard case .verified(let transaction) = result,
                  premiumIDs.contains(transaction.productID),
                  transaction.revocationDate == nil,
                  !transaction.isUpgraded,
                  transaction.productType == .nonConsumable ||
                  transaction.productType == .autoRenewable else { continue }
            ids.insert(transaction.productID)
        }
        activeIDs = ids
    }

    func purchase(_ product: Product) async throws -> PurchaseOutcome {
        guard premiumIDs.contains(product.id),
              product.type == .nonConsumable ||
              product.type == .autoRenewable else {
            throw PurchaseError.unsupportedProduct
        }
        switch try await product.purchase() {
        case .success(let result):
            guard case .verified(let transaction) = result else {
                throw PurchaseError.unverified
            }
            await refresh()
            guard activeIDs.contains(transaction.productID) else {
                throw PurchaseError.entitlementUnavailable
            }
            await transaction.finish()
            return .active
        case .pending: return .pending
        case .userCancelled: return .cancelled
        @unknown default: throw PurchaseError.unsupportedProduct
        }
    }

    func restore() async throws {
        try await AppStore.sync()
        await refresh()
    }
}
```

Ví dụ dành cho hai sản phẩm premium do StoreKit quản lý: non-consumable (sản phẩm mua một lần) và auto-renewable subscription (gói đăng ký tự động gia hạn). Thay product ID bằng ID trên App Store Connect. `currentEntitlements` không chứa consumable (sản phẩm tiêu hao) và còn có thể trả non-renewing subscription (gói có hạn nhưng không tự gia hạn) đã hết hạn; vì vậy không lấy mọi ID được verify làm quyền premium. Với auto-renewable, dựa vào entitlement và subscription status của StoreKit, không tự so sánh ngày hết hạn để vô tình loại người đang trong grace period (thời gian ân hạn theo chính sách). Kết quả pending/cancelled không cấp quyền. Đoạn code là mô hình quyền cục bộ đơn giản; nếu backend cấp quyền, chỉ finish sau khi backend xác nhận delivery idempotent (không phát sinh hiệu ứng lặp ngoài ý muốn). Không lưu một cờ `isPremium = true` vĩnh viễn trong UserDefaults (kho thiết lập nhỏ dạng key-value).

### Subscription lifecycle

* Product.products(for:), displayPrice theo locale/kỳ hạn; trial/offer eligibility không đoán.
* Subscription group, upgrade/downgrade, expiration, billing retry, grace period (nếu cấu hình), cancel renew không đồng nghĩa mất quyền ngay, revocation/refund (hoàn tiền).
* currentEntitlements và subscription status/renewal (gia hạn) info; server dùng App Store Server API/Notifications V2, verify JWS (JSON Web Signature, dữ liệu được ký), dedup transaction/notification, reconcile out-of-order; không tin client boolean.
* Restore user-initiated AppStore.sync; currentEntitlements cập nhật bình thường, không bắt mua lại khi reinstall.
* StoreKit 1 observer (bên nhận sự kiện) đăng ký sớm, purchased/restored/failed/deferred, finishTransaction sau delivery; receipt verification backend theo flow cũ.
* Test Xcode StoreKit Configuration (tập tham số cấu hình), sandbox (phạm vi dữ liệu/quyền riêng của app), TestFlight: purchase, cancel, pending, renewal, expiry, refund, offline, reinstall. Không dùng production receipt trong môi trường test.

**Liên hệ:** Call ID, FastVPN, Watch Faces; CV chưa xác định StoreKit version.

[StoreKit](https://developer.apple.com/documentation/storekit)

## StoreKit chuyên sâu

### StoreKit 1 vs StoreKit 2

| Chức năng | StoreKit 1 | StoreKit 2 |
| --- | --- | --- |
| Load product | SKProductsRequest delegate | Product.products(for:) async |
| Buy | SKPaymentQueue.add | Product.purchase() |
| Observe | SKPaymentTransactionObserver | Transaction.updates |
| Verification | Receipt/backend | VerificationResult signed transaction |
| Restore | restoreCompletedTransactions | AppStore.sync + currentEntitlements |
| Finish | finishTransaction | Transaction.finish() |

StoreKit 2 iOS 15+. Entitlement là quyền sử dụng hiện tại, transaction là giao dịch, renewal status là thông tin kỳ gia hạn. Auto-renew off không đồng nghĩa expired.

### Transaction listener

```swift
import StoreKit

@MainActor
final class PurchaseObserver {
    private var task: Task<Void, Never>?

    func start(deliver: @escaping @MainActor (Transaction) async -> Bool) {
        guard task == nil else { return }
        task = Task {
            for await result in Transaction.updates {
                guard !Task.isCancelled else { break }
                guard case .verified(let transaction) = result else { continue }
                if await deliver(transaction) {
                    await transaction.finish()
                }
            }
        }
    }

    func stop() {
        task?.cancel()
        task = nil
    }

    func products(ids: Set<String>) async throws -> [Product] {
        try await Product.products(for: ids)
    }
}
```

Đây là mẫu listener riêng cho kiến trúc có một hàm delivery dùng chung. Khi triển khai thực tế, cả `Product.purchase()` và `Transaction.updates` phải đi qua cùng pipeline idempotent, không dùng hai cơ chế cấp quyền độc lập. Khởi động listener sớm theo app vòng đời. deliver idempotent theo transaction ID + persisted ledger/server, verify product ID/revocation/expiry/upgrade, cập nhật entitlement; chỉ finish sau delivery. Pending/Ask to Buy không cấp quyền. Consumable cần balance ledger, currentEntitlements không thay consumable tracking.

### Subscription state

```text
purchase -> active -> renewal -> active
                  -> cancel auto-renew -> active đến expiry
                  -> billing retry / grace -> recover / expire
                  -> refund/revocation -> mất quyền theo verified state
```

Upgrade/downgrade/crossgrade theo subscription group/store rules. Không tự tính expiration bằng ngày mua + 30 ngày. Trial/intro eligibility theo StoreKit; Product.displayPrice theo locale. currentEntitlements + subscription status/renewal info; server authoritative với backend service, verify JWS từ App Store Server Notifications V2, dedup notification UUID/transaction ID, reconcile out-of-order và query Server API.

### Restore, offline, lỗi

Restore button người dùng chủ động gọi AppStore.sync, refresh entitlement; không sync mỗi launch gây prompt. Offline dùng verified local state theo policy/expiry, reconnect reconcile. UserCancelled là expected outcome, pending show processing, unverified không cấp quyền. Paywall ghi kỳ hạn/giá/renewal/terms/privacy/restore.

### Test matrix

Xcode StoreKit config local, sandbox end-to-end, TestFlight sandbox. Test success/cancel/pending, crash trước finish, duplicate, renewal/expiry/refund, grace/billing retry, reinstall, account switch, network fail, server out-of-order.

## Từ transaction đã mua đến quyền sử dụng

Người dùng mua monthly premium. StoreKit trả purchase result; app verify transaction, xác định product và entitlement. Với local unlock, cập nhật quyền đúng; với server service, delivery idempotent trên backend rồi finish. Khi app restart, đọc currentEntitlements và listen updates; subscription renewal/refund/revocation có thể đổi quyền ngoài màn hình paywall. Tắt auto-renew chỉ thay renewal preference, không mặc định mất quyền ngay.

## Kiểm tra kiến thức

### 1. Vì sao finish sau delivery?

finish xác nhận app đã xử lý transaction. Nếu finish trước khi cấp quyền hoặc cộng balance và app crash, việc giao dịch hoàn tất nhưng người dùng chưa nhận hàng gây lỗi. Deliver/persist idempotent theo transaction ID, xác nhận success, rồi finish. Nếu crash sau delivery trước finish, redelivery không được cấp hai lần.

### 2. currentEntitlements vs Transaction.updates?

currentEntitlements là nguồn đọc entitlement hiện tại theo semantics StoreKit, phù hợp bootstrap/refresh; updates là stream thay đổi/giao dịch được gửi trong vòng đời listener. Dùng listener sớm và reconcile quyền thay vì chỉ đặt isPremium sau purchase. Consumable không được track bằng currentEntitlements; ledger/transaction history theo quy ước là cần thiết.

### 3. User tắt auto-renew có mất premium?

Không tự động ngay; người dùng thường còn quyền kỳ đã thanh toán đến hết kỳ, tùy trạng thái revocation/grace/expiry và StoreKit/server state. App hiển thị rõ ngày/renewal state dựa trên dữ liệu tin cậy. Không tự cộng 30 ngày từ purchase hoặc để isPremium true mãi.

### 4. Backend có vai trò gì trong IAP?

Apple xử lý storefront/payment và signed transaction; backend xác minh giao dịch theo Apple server API/JWS, liên kết account theo chính sách, cấp quyền service, lưu transaction ID idempotent và nhận Server Notifications. Backend hòa giải renewal/refund/revoke, client fetch entitlement. Không giao entitlement server chỉ vì client gửi boolean purchase success.

### 5. Consumable dùng currentEntitlements đủ không?

Không. Ví dụ mua 100 credits là hàng tiêu hao; cần ledger bền vững, cộng balance đúng một lần theo transaction ID và xử lý tiêu dùng idempotent. currentEntitlements không trả consumable như quyền premium dài hạn. Finish sau delivery thành công; restore subscription/non-consumable khác khôi phục balance riêng của backend.

### Câu hỏi ôn tập bổ sung

**Restore khác purchase?**

Purchase khởi tạo mua sản phẩm, có thể phát sinh charge. Restore/đồng bộ quyền cũ giúp người dùng lấy lại non-consumable/subscription còn hiệu lực qua account Store theo quy ước, không yêu cầu mua lần mới. AppStore.sync nên gắn hành động người dùng khi cần, refresh currentEntitlements và reconcile backend; không tự restore consumable như quyền lâu dài.

**Crash sau deliver trước finish?**

Transaction có thể được gửi lại vì chưa finish. Nếu delivery có persisted ledger theo transaction ID, backend/local store nhận biết đã cấp quyền và không cấp lại; sau xác nhận thì finish. Nếu không idempotent, crash giữa hai bước có thể làm cộng credit trùng. Test crash/retry trong StoreKit configuration/sandbox.

**StoreKit vs VNPay?**

StoreKit xử lý mua hàng in-app theo các App Store rules áp dụng cho digital content/service. VNPay hoặc gateway xử lý payment theo flow bên ngoài và điều kiện hàng hóa/dịch vụ/region. Chọn theo product category và guideline, không dùng gateway để lách rule; backend xác minh giao dịch và quyền riêng theo provider.

**Pending và unverified xử lý gì?**

Pending nghĩa giao dịch còn chờ approval/payment; chưa cấp entitlement, hiển thị trạng thái và listen updates. Unverified nghĩa verification không thành công; không grant quyền và không báo purchase success. Log lỗi đã redact, reconcile theo source tin cậy; cancel người dùng chủ động khác failure.

**Renewal event server đến lệch thứ tự?**

Verify JWS, dedup notification/transaction IDs, reconcile authoritative status qua App Store Server API; không overwrite entitlement theo arrival order.

## Bài thực hành

- StoreKit config subscription + non-consumable, paywall/listener, test restore/refund/expiry và duplicate delivery.
- Lập bảng state purchased/pending/unverified/cancelled/expired/revoked, test StoreKit configuration/Sandbox và xử lý restore.

**Đề cương phần:** [Phần 10. Monetization, In-App Purchase và Analytics](README.md)

**Bài trước:** [Monetization, In-App Purchase và Analytics](README.md)

**Bài tiếp theo:** [Ads, Analytics và Attribution](ads-analytics.md)
