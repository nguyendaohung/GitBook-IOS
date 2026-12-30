# StoreKit 1/2: In-App Purchase, Subscription và Entitlement

Khi người dùng mua premium, một purchase result không tự bảo đảm quyền truy cập lâu dài. Transaction cần verify, delivery cần idempotent, entitlement cần cập nhật theo expiry/revocation và restore. App phối hợp với StoreKit và backend tùy nguồn quyền quyết định.

## Cơ chế hoạt động

Purchase flow: load product → user purchase → xử lý kết quả verified/pending/cancelled/unverified → deliver entitlement idempotent → finish sau delivery. Khi mở lại app, đọc entitlement hiện tại và listen transaction updates; backend nếu dùng cần xác minh transaction, theo dõi lifecycle và cập nhật quyền. Tiền và giao dịch StoreKit được xử lý qua hệ thống Apple theo hình thức IAP.

## Các khái niệm cần nắm

StoreKit bán digital content/services. Consumable dùng hết, non-consumable mua một lần, auto-renewable tự gia hạn, non-renewing có thời hạn do app quản lý. StoreKit 1 dùng SKProductsRequest/SKPaymentQueue observer/receipt; StoreKit 2 (iOS 15+) dùng Product, Transaction, async/await, signed transaction verification.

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

Ví dụ dành cho hai sản phẩm premium do StoreKit quản lý: non-consumable và auto-renewable subscription. Thay product ID bằng ID trên App Store Connect. `currentEntitlements` không chứa consumable và còn có thể trả non-renewing subscription đã hết hạn; vì vậy không lấy mọi ID được verify làm quyền premium. Với auto-renewable, dựa vào entitlement và subscription status của StoreKit, không tự so sánh ngày hết hạn để vô tình loại người đang trong grace period. Kết quả pending/cancelled không cấp quyền. Đoạn code là mô hình quyền cục bộ đơn giản; nếu backend cấp quyền, chỉ finish sau khi backend xác nhận delivery idempotent. Không lưu một cờ `isPremium = true` vĩnh viễn trong UserDefaults.

### Subscription lifecycle

* Product.products(for:), displayPrice theo locale/kỳ hạn; trial/offer eligibility không đoán.
* Subscription group, upgrade/downgrade, expiration, billing retry, grace period (nếu cấu hình), cancel renew không đồng nghĩa mất quyền ngay, revocation/refund.
* currentEntitlements và subscription status/renewal info; server dùng App Store Server API/Notifications V2, verify JWS, dedup transaction/notification, reconcile out-of-order; không tin client boolean.
* Restore user-initiated AppStore.sync; currentEntitlements cập nhật bình thường, không bắt mua lại khi reinstall.
* StoreKit 1 observer đăng ký sớm, purchased/restored/failed/deferred, finishTransaction sau delivery; receipt verification backend theo flow cũ.
* Test Xcode StoreKit Configuration, sandbox, TestFlight: purchase, cancel, pending, renewal, expiry, refund, offline, reinstall. Không dùng production receipt trong môi trường test.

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

Đây là mẫu listener riêng cho kiến trúc có một hàm delivery dùng chung. Khi triển khai thực tế, cả `Product.purchase()` và `Transaction.updates` phải đi qua cùng pipeline idempotent, không dùng hai cơ chế cấp quyền độc lập. Khởi động listener sớm theo app lifetime. deliver idempotent theo transaction ID + persisted ledger/server, verify product ID/revocation/expiry/upgrade, cập nhật entitlement; chỉ finish sau delivery. Pending/Ask to Buy không cấp quyền. Consumable cần balance ledger, currentEntitlements không thay consumable tracking.

### Subscription state

```text
purchase -> active -> renewal -> active
                  -> cancel auto-renew -> active đến expiry
                  -> billing retry / grace -> recover / expire
                  -> refund/revocation -> mất quyền theo verified state
```

Upgrade/downgrade/crossgrade theo subscription group/store rules. Không tự tính expiration bằng ngày mua + 30 ngày. Trial/intro eligibility theo StoreKit; Product.displayPrice theo locale. currentEntitlements + subscription status/renewal info; server authoritative với backend service, verify JWS từ App Store Server Notifications V2, dedup notification UUID/transaction ID, reconcile out-of-order và query Server API.

### Restore, offline, lỗi

Restore button user chủ động gọi AppStore.sync, refresh entitlement; không sync mỗi launch gây prompt. Offline dùng verified local state theo policy/expiry, reconnect reconcile. UserCancelled là expected outcome, pending show processing, unverified không cấp quyền. Paywall ghi kỳ hạn/giá/renewal/terms/privacy/restore.

### Test matrix

Xcode StoreKit config local, sandbox end-to-end, TestFlight sandbox. Test success/cancel/pending, crash trước finish, duplicate, renewal/expiry/refund, grace/billing retry, reinstall, account switch, network fail, server out-of-order.


## Kiểm tra kiến thức

**Vì sao finish sau delivery?**

Đảm bảo không mất quyền nếu app crash; xử lý transaction ID idempotent khi redelivery.

**User tắt auto-renew có mất premium?**

Không, còn hiệu lực tới expiration, trừ revocation hoặc điều kiện khác.

**Restore khác purchase?**

Restore đồng bộ quyền đã mua, không tạo giao dịch tính tiền mới.

**Crash sau deliver trước finish?**

Transaction có thể redeliver, idempotent ledger tránh cấp hai lần.

**StoreKit vs VNPay?**

Digital goods theo App Store rules; hàng hóa/dịch vụ ngoài app dùng gateway phù hợp, kiểm tra guideline/region.

**currentEntitlements vs Transaction.updates?**

CurrentEntitlements snapshot quyền hiện tại; updates event giao dịch mới/thay đổi khi app chạy. Start listener sớm và reconcile.

**Pending và unverified xử lý gì?**

Pending chờ approval/payment, chưa grant; unverified không cấp quyền, log/error phù hợp. Verify before deliver/finish.

**Consumable dùng currentEntitlements đủ không?**

Không, consumable cần persisted/server ledger, transaction ID dedup và balance; finish sau delivery.

**Renewal event server đến lệch thứ tự?**

Verify JWS, dedup notification/transaction IDs, reconcile authoritative status qua App Store Server API; không overwrite entitlement theo arrival order.

## Bài thực hành

- StoreKit config subscription + non-consumable, paywall/listener, test restore/refund/expiry và duplicate delivery.
- Lập bảng state purchased/pending/unverified/cancelled/expired/revoked, test StoreKit configuration/Sandbox và xử lý restore.

**Đề cương phần:** [Phần 10. Monetization, In-App Purchase và Analytics](README.md)

**Bài tiếp theo:** [Ads, Analytics và Attribution](ads-analytics.md)
