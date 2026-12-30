# UserNotifications, APNs và Deep Link

Notification cho phép ứng dụng thông báo cho người dùng về một sự kiện. Local Notification do ứng dụng lên lịch trên thiết bị; Remote Notification được máy chủ gửi qua APNs (dịch vụ thông báo của Apple). Khi người dùng mở thông báo, Deep Link (liên kết mở một đích trong app) có thể giúp ứng dụng điều hướng tới màn hình liên quan, tùy quyền và trạng thái đăng nhập.

## Cách hoạt động

Remote push: app xin quyền hiển thị theo ngữ cảnh, đăng ký remote notifications và gửi device token (định danh đăng ký gửi push) hiện tại lên backend (máy chủ cung cấp dữ liệu và nghiệp vụ); server gửi payload đến APNs, hệ điều hành xử lý delivery. Tapping notification hoặc deep link tạo route đã validate; nếu session chưa sẵn sàng, điều hướng sau xác thực phù hợp.

## Các khái niệm và cách sử dụng

NotificationCenter là in-process event broadcast, khác UserNotifications (system local/remote notification). Local schedule trên thiết bị; remote gửi qua APNs từ server. FCM có thể làm trung gian APNs nhưng CV không xác nhận SDK (bộ công cụ và thư viện phát triển).

```swift
import UserNotifications

func scheduleReminder() async throws {
    let center = UNUserNotificationCenter.current()
    guard try await center.requestAuthorization(options: [.alert, .sound]) else {
        return
    }
    let content = UNMutableNotificationContent()
    content.title = "Reminder"
    content.body = "Check your favorites"
    content.userInfo = ["route": "favorites"]
    let request = UNNotificationRequest(
        identifier: "favorites-reminder",
        content: content,
        trigger: UNTimeIntervalNotificationTrigger(timeInterval: 3600, repeats: false)
    )
    try await center.add(request)
}
```

### Push flow

1. App đăng ký remote notifications, nhận APNs device token trong AppDelegate, gửi server theo user/device/environment; token có thể đổi.
2. Server gửi payload APNs với topic/token và authentication (xác thực danh tính); alert push vs background (đang ở hậu cảnh) push (content-available), đúng push type/priority.
3. Foreground (đang ở tiền cảnh) xử lý UNUserNotificationCenterDelegate.willPresent; tap dùng didReceive response. Cold start route khi app/session/navigation đã sẵn sàng.
4. Silent push (push hỗ trợ đánh thức/cập nhật dữ liệu theo điều kiện) không đảm bảo giao/thời điểm chạy; system throttle (giới hạn tốc độ phát sự kiện), không dùng thay job scheduler (cơ chế lập lịch thao tác hoặc delivery). Notification Service Extension có giới hạn thời gian để sửa nội dung remote mutable-content.

### Deep Link và Location

Custom scheme (cấu hình hành động build/run/test của Xcode) có thể bị app khác claim; Universal Links dùng Associated Domains + apple-app-site-association. Validate scheme/host/path, auth guard, route whitelist; không coi link là proof purchase. Location-based notifications có thể dùng UNLocationNotificationTrigger hoặc backend geofencing tùy feature/permission; không giả định cách dự án đã dùng. Xử lý quyền bị từ chối, timezone, duplicate identifier, notification settings.

**Liên hệ:** DaPass/BIDU, Karaoke, FastVPN, Watch Faces.

## Push notification từ server đến app

### APNs pipeline

```text
App -> registerForRemoteNotifications -> device token -> backend
Backend -> APNs (token, topic, push type, auth) -> iOS
-> notification center / app delegate / service extension
```

APNs token là opaque Data, có thể đổi, gửi backend khi callback (hàm được gọi lại khi có sự kiện hoặc kết quả); không ghi cố định length. Sandbox/production APNs environment phải khớp signing. Backend lưu token theo device/user, remove invalid token khi APNs báo invalid/unregistered; logout unlink người dùng. Alert permission khác registration. Foreground decide presentation bằng delegate; tap xử lý route; silent push không bảo đảm chạy.

```swift
import UIKit
import UserNotifications

final class AppDelegate: UIResponder, UIApplicationDelegate,
                         UNUserNotificationCenterDelegate {
    func application(_ application: UIApplication,
                     didFinishLaunchingWithOptions launchOptions:
                     [UIApplication.LaunchOptionsKey: Any]? = nil) -> Bool {
        UNUserNotificationCenter.current().delegate = self
        application.registerForRemoteNotifications()
        return true
    }

    func application(_ application: UIApplication,
                     didRegisterForRemoteNotificationsWithDeviceToken token: Data) {
        let hex = token.map { String(format: "%02x", $0) }.joined()
        // Send token to authenticated backend; do not log it.
        _ = hex
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter,
                                willPresent notification: UNNotification,
                                withCompletionHandler completionHandler:
                                @escaping (UNNotificationPresentationOptions) -> Void) {
        completionHandler([.banner, .sound])
    }
}
```

Ví dụ iOS 14+ cho .banner; SwiftUI App dùng UIApplicationDelegateAdaptor nếu cần. Authorization request riêng theo context. Server payload ví dụ:

```json
{"aps":{"alert":{"title":"New voucher","body":"View details"},"sound":"default"},"route":"voucher","id":"123"}
```

Không đưa secret/PII vào payload. APNs headers apns-topic, apns-push-type alert/background, priority phù hợp; collapse-id coalesce thông báo thay thế. Background content-available:1 không phải scheduler, system throttle. Service extension mutable-content dùng để sửa alert/media, có thời hạn; luôn có fallback.

### Deep link router

```swift
enum NotificationRoute {
    case voucher(id: String)
    case favorites
}

func route(from userInfo: [AnyHashable: Any]) -> NotificationRoute? {
    switch userInfo["route"] as? String {
    case "voucher":
        guard let id = userInfo["id"] as? String, !id.isEmpty else { return nil }
        return .voucher(id: id)
    case "favorites": return .favorites
    default: return nil
    }
}
```

Parse không đồng nghĩa authorize. Router chờ session/navigation ready, backend check voucher ownership; idempotent tap và cold launch. Universal Link AASA host/path, Associated Domains, test install/redirect; custom scheme tránh chứa token. Local trigger calendar/time interval/location, repeating interval tối thiểu theo API; identifier dùng cancel/reschedule.

## Ba quyết định độc lập trong push notification

Backend quyết định nội dung và device token đích, APNs vận chuyển theo environment/topic và hệ thống quyết định delivery/presentation dựa trên quyền, focus và trạng thái app. Khi người dùng tap, app parse route rồi chờ session/navigation ready. Push chỉ là hint; dữ liệu bảo vệ phải query backend, không đưa token hoặc thông tin nhạy cảm vào payload tùy ý.

## Kiểm tra kiến thức

### 1. Có permission alert mới nhận device token không?

Không nên gộp. RequestAuthorization quyết định quyền alert/badge/sound theo settings; registerForRemoteNotifications đăng ký APNs để nhận token (cần cấu hình entitlement). Token không có nghĩa chắc chắn banner được hiển thị. Server lưu token theo account/environment/topic, cập nhật callback và handle invalid token.

### 2. Tap notification lúc app chưa mở?

System có thể launch/activate app theo interaction. Parse payload thành route đã validate; nếu session chưa bootstrap, giữ pending route rồi kiểm tra auth/resource quyền trước điều hướng. Không giữ reference VC chưa tồn tại; xử lý dedup nếu route nhận nhiều nguồn. Notification tap không tự bypass login.

### 3. Silent push có dùng làm guaranteed scheduler?

Không. Background delivery/execution chịu hệ thống throttle, resource, network và force-quit policy. Dùng silent push như tín hiệu refresh cơ hội, không dựa vào nó để thực hiện transaction bắt buộc đúng giờ. Backend lưu trạng thái authoritative; app reconcile khi foreground.

### Câu hỏi ôn tập bổ sung

**Push nhận foreground nhưng không hiện banner?**

Khi app foreground, UNUserNotificationCenterDelegate.willPresent quyết định presentation options theo API. Kiểm tra delegate đã set, permission/settings và Focus/system policy. Callback nhận notification không mặc định banner; chọn .banner/.sound phù hợp và không hiển thị nội dung nhạy cảm tùy ý.

**Push token có thay đổi?**

Có thể thay khi hệ thống thay đổi registration/môi trường/thiết bị. Luôn gửi token mới từ callback register success tới backend, gắn account/environment/topic và unlink khi logout theo policy, xử lý invalid token từ APNs. Token push là địa chỉ gửi thông báo, không phải chứng thực tài khoản.

**APNs sandbox vs production token?**

Token/environment/topic cần đúng signing/backend, token opaque có thể đổi; unlink khi logout và handle invalid token.

**Universal Link có bypass login không?**

Không. Universal Link là route mở app đã được liên kết domain, không chứng minh người dùng được đọc resource. Parse và validate host/path/parameter, chờ session ready, backend kiểm tra auth/ownership. Nếu chưa login, giữ pending route an toàn và chỉ điều hướng sau khi session hợp lệ.

**Notification Service Extension timeout?**

Extension có thời gian xử lý giới hạn. Nếu đang tải media/decrypt phù hợp và không xong, trả best-attempt/fallback content trong serviceExtensionTimeWillExpire theo quy ước và gọi contentHandler đúng một lần. Không dựa vào extension để chạy work dài hoặc bảo đảm mọi push được biến đổi.

## Bài thực hành

- Schedule reminder, cancel theo ID, test foreground/cold launch route, payload thiếu field và quyền bị từ chối.
- Vẽ flow xin quyền, đăng ký APNs, upload token, nhận tap, kiểm tra authentication rồi mở đúng detail.

**Đề cương phần:** [Phần 8. Tính năng hệ thống iOS](README.md)

**Bài trước:** [Tính năng hệ thống iOS](README.md)

**Bài tiếp theo:** [Core Location, Permission và Map SDK](core-location.md)
