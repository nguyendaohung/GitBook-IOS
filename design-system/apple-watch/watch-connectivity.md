# WatchConnectivity và WCSession

WatchConnectivity (framework trao đổi dữ liệu iPhone và Watch) là framework trao đổi dữ liệu giữa ứng dụng iPhone và ứng dụng Apple Watch. Ví dụ, khi người dùng lưu một mặt đồng hồ trên iPhone, Watch cần nhận thông tin mới. Do hai thiết bị không phải lúc nào cũng liên lạc trực tiếp, chúng ta cần chọn phương thức phù hợp cho từng loại dữ liệu.

## Cách hoạt động

Bắt đầu từ việc kích hoạt WCSession ở từng phía. Activation hoàn tất không bảo đảm peer reachable. Sau đó chọn phương thức gửi: snapshot chỉ cần bản mới nhất, event/file cần queue, interactive message cần peer reachable. Khi nhận dữ liệu hãy reconcile version/ID trước khi cập nhật UI.

## Các khái niệm và cách sử dụng

WatchConnectivity chuyển dữ liệu giữa companion iOS/watchOS app. WCSession.default, delegate (giao thức hoặc đối tượng nhận sự kiện thay mặt thành phần khác), activate(); isSupported kiểm tra support. Activation asynchronous (bất đồng bộ); reachable không đồng nghĩa paired/installed.

| API | Mục đích |
| --- | --- |
| sendMessage | Interactive khi counterpart reachable, reply/error |
| updateApplicationContext | Latest state, ghi đè context chưa giao |
| transferUserInfo | Queue dictionary, giao bất đồng bộ |
| transferFile | Queue file + metadata, giao bất đồng bộ |

```swift
import Foundation
import WatchConnectivity

enum WatchSyncError: Error { case notActivated }

final class WatchSync: NSObject, WCSessionDelegate {
    func activate() {
        guard WCSession.isSupported() else { return }
        let session = WCSession.default
        session.delegate = self
        session.activate()
    }

    func syncFavorites(_ ids: [String]) throws {
        let session = WCSession.default
        guard session.activationState == .activated else { throw WatchSyncError.notActivated }
        try session.updateApplicationContext(["favorites": ids])
    }

    // MARK: - WCSessionDelegate
    func session(_ session: WCSession,
                 activationDidCompleteWith activationState: WCSessionActivationState,
                 error: Error?) {
        // Publish activation state / retry queued state.
    }

    func session(_ session: WCSession,
                 didReceiveApplicationContext applicationContext: [String: Any]) {
        guard let ids = applicationContext["favorites"] as? [String] else { return }
        // Apply snapshot; UI update on main actor.
        print(ids.count)
    }

    #if os(iOS)
    func sessionDidBecomeInactive(_ session: WCSession) {}
    func sessionDidDeactivate(_ session: WCSession) {
        session.activate()
    }
    #endif
}
```

Giữ instance sống theo lifecycle (vòng đời); delegate callback (hàm được gọi lại khi có sự kiện hoặc kết quả) không mặc định main. iOS kiểm tra isPaired/isWatchAppInstalled, xử lý đổi watch.

### Đồng bộ thực tế

* Context cho latest favorites/settings; userInfo cho event có ID/dedup; file cho asset lớn. Không gửi ảnh lớn qua sendMessage.
* File nhận ở URL tạm: move/copy trong didReceive file trước system cleanup; validate size/type, không tin path metadata.
* Không giả định transfer giao ngay hoặc đúng thứ tự giữa các loại; version/schema/timestamp, conflict policy (server-authoritative hoặc local merge).
* Subscription entitlement (quyền sử dụng sản phẩm hoặc capability theo ngữ cảnh) xác minh StoreKit/server; sync state chỉ cho UI, không tin message làm proof purchase.
* Test iPhone + watch thật, airplane mode, paired nhưng app không cài, reachable false, đổi watch, duplicate transfer.

**Liên hệ:** Watch Faces – content sync.

[WatchConnectivity](https://developer.apple.com/documentation/watchconnectivity)

## WatchConnectivity chuyên sâu

### Session lifecycle và interactive message

Activation asynchronous; iOS có thể inactive/deactivated khi đổi watch, phải activate lại. isPaired/isWatchAppInstalled chỉ iOS; reachable có thể đổi bất kỳ lúc nào. Background (đang ở hậu cảnh) transfer không cần reachable nhưng không đảm bảo deadline.

```swift
import WatchConnectivity

func sendSelection(id: String,
                   onReply: @escaping ([String: Any]) -> Void,
                   onError: @escaping (Error) -> Void) {
    let session = WCSession.default
    guard session.activationState == .activated, session.isReachable else {
        onError(NSError(domain: "WatchSync", code: 1))
        return
    }
    session.sendMessage(["type": "select", "id": id],
                        replyHandler: onReply, errorHandler: onError)
}
```

Reachability (khả năng liên lạc tại thời điểm hiện tại) có thể đổi sau guard; luôn xử lý errorHandler. Receiver implement didReceiveMessage với replyHandler, reply đúng một lần. Nếu action cần giao sau, queue userInfo với event ID; không gửi cả hai đường mà thiếu dedup.

### Latest snapshot vs event queue

```swift
import Foundation
import WatchConnectivity

struct FavoritesSnapshot: Codable {
    let version: Int
    let ids: [String]
}

func updateFavorites(_ snapshot: FavoritesSnapshot) throws {
    let session = WCSession.default
    guard session.activationState == .activated else {
        throw WatchSyncError.notActivated
    }
    let data = try JSONEncoder().encode(snapshot)
    try session.updateApplicationContext(["snapshot": data])
}

// Dùng trong didReceiveApplicationContext thay cho schema "favorites" ở ví dụ đầu.
func decodeFavorites(_ context: [String: Any]) throws -> FavoritesSnapshot? {
    guard let data = context["snapshot"] as? Data else { return nil }
    return try JSONDecoder().decode(FavoritesSnapshot.self, from: data)
}
```

Đây là phiên bản thay thế schema (cấu trúc và quy tắc dữ liệu) `favorites` trong ví dụ đầu; phải nâng cấp cả sender lẫn receiver cùng schema, không gửi `snapshot` rồi đọc `favorites`. Dictionary dùng property-list compatible types, Data Codable (giao thức hỗ trợ mã hóa và giải mã dữ liệu) có schema rõ. Receiver decode/validate và ignore stale version. Version chỉ đủ nếu có authority thống nhất; multi-writer cần conflict policy, ví dụ server revision/merge. Application context latest state, không dùng cho event increment. transferUserInfo phù hợp event có UUID, persist dedup/idempotent (không phát sinh hiệu ứng lặp ngoài ý muốn) apply.

### File transfer

```swift
func queueImageFile(url: URL, assetID: String) {
    WCSession.default.transferFile(url, metadata: ["assetID": assetID])
}
```

Receiver didReceive file phải copy/move khỏi temporary URL trước callback return, validate file size/type, map metadata ID sang safe path. Không dùng path do metadata cung cấp tùy ý. didFinish fileTransfer:error theo dõi lỗi/retry; outstanding transfers/cancel theo vòng đời. Downsample trước khi transfer để giảm memory/storage/pin. Delegate callback không mặc định main, chuyển UI update về main actor.

### So sánh REST và WCSession

WCSession sync giữa companion devices, không thay backend (máy chủ cung cấp dữ liệu và nghiệp vụ) cho nhiều user/device. REST (kiểu thiết kế API theo tài nguyên) giữ catalog/entitlement authoritative; local sync tối ưu UX/offline. Watch app independent có thể có network riêng. Không gửi receipt/token nếu không cần.

## Chọn kênh truyền theo ý nghĩa của dữ liệu

Favorites là snapshot mới nhất, nếu nhận bản 10 thay bản 9 là đủ; thao tác increment hoặc add cần event ID để không mất khi update mới. WCSession updateApplicationContext giữ latest state, transferUserInfo queue event, transferFile cho file lớn, sendMessage tương tác khi counterpart reachable. Không coi activation thành công là counterpart luôn reachable.

## Kiểm tra kiến thức

### 1. sendMessage vs transferUserInfo?

sendMessage phù hợp thao tác cần reply nhanh khi reachable; reachability có thể đổi sau check, cần error handler. transferUserInfo queue dictionary giao khi hệ thống có điều kiện, không guarantee thời điểm. Với action durable, lưu event ID/version và reconcile; nếu cần cả hai kênh, dedup.

### 2. Context có mất update không?

updateApplicationContext đại diện bản latest, một update mới có thể thay bản chưa giao trước. Hợp settings/favorites snapshot; không dùng cho mỗi increment nếu phải xử lý đủ sự kiện. Receiver validate schema/version, bỏ stale theo authority. Event queue phù hợp các record cần giao riêng.

### 3. File transfer receiver cần làm gì?

URL file nhận là vị trí tạm do hệ thống quản lý; copy/move vào nơi app sở hữu trước khi callback kết thúc, validate size/type/assetID và xử lý lỗi. Không tin đường dẫn từ metadata, không giữ URL tạm dài hạn. Dùng file transfer thay nhét bitmap (ảnh đã biểu diễn theo pixel) lớn vào message dictionary.

### Câu hỏi ôn tập bổ sung

**Vì sao UI không update ngay?**

WCSessionDelegate có thể gọi trên queue không phải main. Receiver decode/validate snapshot và chuyển việc cập nhật UI lên MainActor (actor dùng cho state và công việc UI); không truy cập ViewModel/UI từ callback tùy ý. Hệ thống còn có lịch truyền riêng, nên UI chỉ phản ánh bản đã nhận thành công, không hứa sync realtime.

**transferUserInfo có giao ngay khi offline?**

Không. transferUserInfo đưa dictionary vào queue do hệ thống giao khi có điều kiện; offline có thể chờ lâu. Quản lý outstanding transfer, event ID/expiry và reconcile ở receiver. Không dùng để xác nhận ngay một thao tác phải có reply; sendMessage phù hợp interactive khi reachable.

**Có gửi UIImage trong dictionary?**

WCSession dictionary yêu cầu kiểu tương thích property list. UIImage là object, không gửi trực tiếp; có thể encode Data nhỏ, với asset lớn ưu tiên transferFile và metadata ID/schema. Downsample nếu chỉ cần thumbnail, validate file ở receiver và không nhét ảnh full-size làm message.

**Duplicate khi retry?**

Retry có thể gửi lại event đã được receiver xử lý. Gắn stable event ID, persist trạng thái đã áp dụng và viết thao tác idempotent để duplicate không tạo favorite/credit hai lần. Với snapshot dùng revision/authority và bỏ dữ liệu stale.

**isPaired, isWatchAppInstalled và isReachable khác nhau?**

Paired/installed mô tả companion presence trên iOS; reachable cho interactive messaging hiện tại, có thể đổi ngay.

**Watch đổi pairing thì session thế nào?**

iOS inactive/deactivate callbacks, reactivate session và reconcile watch-specific state; không dùng stale queued state tùy ý.

**Multi-device conflict favorites?**

Dùng stable item ID và chính sách ownership/revision; nếu hai device cùng sửa, backend hoặc một authority thống nhất quyết định merge. applicationContext chỉ latest snapshot, không bảo toàn từng event. Nếu cần event log, gửi event ID, dedup và reconcile theo source of truth.

## Bài thực hành

- Sync favorites context, event userInfo và thumbnail file; test offline, đổi watch, duplicate, stale version.
- Quan sát kết nối khi watch reachable và không reachable; gửi snapshot và file, test duplicate/version.

**Đề cương phần:** [Phần 9. Apple Watch và CarPlay](README.md)

**Bài trước:** [Apple Watch và CarPlay](README.md)

**Bài tiếp theo:** [PhotoKit, PhotosUI và Watch Faces](photo-watch-faces.md)
