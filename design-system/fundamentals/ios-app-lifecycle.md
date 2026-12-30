# Vòng đời ứng dụng iOS: App, Scene và Background

Khi người dùng đang xem Gallery rồi khóa máy, màn hình không còn tương tác nhưng không nhất thiết app bị terminate. Thay vì dựa vào một callback cuối cùng, hãy xác định phạm vi process, scene và các tài nguyên cần lưu/dừng. Điều này đặc biệt quan trọng khi gọi mạng hay xử lý background.

## Ứng dụng thay đổi trạng thái ra sao?

<figure><img src="../.gitbook/assets/image (3).png" alt="Các trạng thái vòng đời iOS"><figcaption>Sơ đồ app lifecycle truyền thống; iOS hiện đại bổ sung quản lý theo scene.</figcaption></figure>

| Trạng thái | Người dùng tương tác? | Code chạy? |
| --- | --- | --- |
| Active (foreground) | Có | Có |
| Inactive | Không nhận tương tác bình thường trong chuyển trạng thái | Có thể chạy |
| Background | Không hiển thị foreground | Thời gian/quyền chạy giới hạn |
| Suspended | Không | Process có thể còn memory nhưng không thực thi |
| Not running / terminated | Không | Không còn process thực thi |

Khi app launch, willFinishLaunching/didFinishLaunching là nơi cấu hình service ở phạm vi process nếu phù hợp. Khi người dùng rời app, scene chuyển inactive/background; hệ thống có thể suspend và terminate mà không gọi callback kết thúc. Không đợi applicationWillTerminate để persist dữ liệu quan trọng.

Background khác với background thread: tạo DispatchQueue hoặc Task không cấp quyền giữ app chạy nền.

## App lifecycle hiện đại: AppDelegate, SceneDelegate và SwiftUI

Từ iOS 13, app có thể có nhiều UIScene. UIApplicationDelegate xử lý process-level launch/registration, SceneDelegate xử lý từng window scene. SwiftUI dùng App/Scene và scenePhase (.active/.inactive/.background). Suspended là process còn trong memory nhưng không chạy code; không có thời hạn 5–10 giây cố định, có thể bị system terminate. System không đảm bảo callback applicationWillTerminate hoặc tự lưu mọi state.

```swift
import SwiftUI

struct LifecycleView: View {
    @Environment(\.scenePhase) private var phase
    var body: some View {
        Text("Home")
            .onChange(of: phase) { newPhase in
                if newPhase == .background {
                    // Persist small state, stop UI-only work.
                }
            }
    }
}
```

Ví dụ onChange overload iOS 14+, API mới iOS 17 có old/new value overload. Background execution giới hạn theo system: beginBackgroundTask để hoàn tất work ngắn với expiration handler, BGTaskScheduler cho deferred tasks, background URLSession cho transfer, capability theo feature. Không đảm bảo thời điểm chạy. Save quan trọng ngay khi state đổi, không chờ terminate.

## Kiểm tra kiến thức

**App inactive vs background?**

Inactive có thể foreground nhưng không nhận interaction; background không hiển thị, execution giới hạn.

**SceneDelegate vs AppDelegate?**

Scene xử lý window/session lifecycle, AppDelegate process-level.

**App bị kill có callback luôn không?**

Không; persist dữ liệu sớm và restore khi launch.

**async/await có giữ app chạy background?**

Không, cần system-approved background mode/task phù hợp.

**SwiftUI scenePhase và view onDisappear khác gì?**

Scene state toàn window/app context, onDisappear là view visibility/identity.

## Bài thực hành

Log launch, scene state khi Home/foreground/lock và mở lại sau kill. Kiểm tra dữ liệu quan trọng được persist trước đó.

**Đề cương phần:** [Phần 2. UIKit và SwiftUI](../ui-+-autolayout/README.md)

**Bài tiếp theo:** [Vòng đời UIViewController: từ init đến deinit](uiviewcontroller-lifecycle.md)
