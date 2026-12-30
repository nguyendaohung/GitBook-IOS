# iOS app lifecycle

Khi app khởi động, sẽ nhảy vào hàm willFinishLaunchingWithOptions và didFinishLaunchingWithOptions (hàm này chúng ta thường dùng để enable 1 số service như: IQKeyboard, Firebase, …

<figure><img src="../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>

Ngoài ra, ứng dụng iOS sẽ nằm 1 trong 5 trạng thái sau đây:

* Active (Foreground): Khi ứng dụng đang hoạt động bình thường, chúng ta thao tác trên đó
* Inactive (Foreground): nếu có sự kiện từ hệ thống (như có tin nhắn mới, có điện thoại) thì ứng dụng chuyển về **Inactive**
* Background: Khi người dùng bấm phím Home (ẩn ứng dụng xuống nền), ứng dụng sẽ chuyển sang trạng thái background. Ở trạng thái này, ứng dụng không hiển thị với người dùng nhưng vẫn thực hiện các dòng lệnh. Trong trạng thái này, app sẽ tiếp tục chạy nhưng sẽ bị giới hạn về tài nguyên và thời gian chạy
* Suspended: Ứng dụng ở trạng thái background nhưng không còn thực hiện dòng lệnh. Không có thời gian chuyển sang suspended cố định. Process có thể vẫn ở trong bộ nhớ nhưng không được thực thi. Hệ thống có thể terminate mà không báo trước; app phải chủ động lưu dữ liệu cần khôi phục.
* Terminated: Khi người dùng đóng app hoặc hệ thống bị đột ngột tắt, app sẽ bị giải phóng khỏi bộ nhớ và chuyển sang trạng thái Terminated. Điện thoại cần memory để chạy 1 ứng dụng khác, thì ứng dụng ở trạng thái suspended sẽ bị chấm dứt và chuyển xuống trạng thái Terminate&#x64;**.** Khi app chuyển sang trạng thái Terminated, tất cả các tài nguyên và bộ nhớ đang được sử dụng bởi app đều được giải phóng

## Kiến thức bổ sung

### App lifecycle hiện đại: AppDelegate, SceneDelegate và SwiftUI

Từ iOS 13, app có thể có nhiều UIScene. UIApplicationDelegate xử lý process-level launch/registration, SceneDelegate xử lý từng window scene. SwiftUI (framework mô tả giao diện theo state) dùng App/Scene và scenePhase (.active/.inactive/.background). Suspended (bị tạm ngừng thực thi) là process còn trong memory nhưng không chạy code; không có thời hạn 5–10 giây cố định, có thể bị system terminate. System không đảm bảo callback applicationWillTerminate hoặc tự lưu mọi state.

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

Ví dụ onChange overload (nạp chồng hàm theo signature) iOS 14+, API (giao diện giao tiếp giữa các thành phần/hệ thống) mới iOS 17 có old/new value overload. Background execution giới hạn theo system: beginBackgroundTask để hoàn tất work ngắn với expiration handler, BGTaskScheduler cho deferred tasks, background URLSession (API Apple để thực hiện network transfer) cho transfer, capability theo feature. Không đảm bảo thời điểm chạy. Save quan trọng ngay khi state đổi, không chờ terminate.

## Kiểm tra kiến thức

**Câu 1: SceneDelegate vs AppDelegate?**

AppDelegate xử lý sự kiện cấp ứng dụng như launch và một số system callbacks. SceneDelegate phụ trách từng UI scene/session trên app dùng scene-based lifecycle, ví dụ tạo window và scene foreground/background. Nhiều scene có thể ở trạng thái khác nhau. SwiftUI dùng App/Scene và scenePhase, vẫn có thể cần AppDelegate adaptor cho system callbacks.

**Câu 2: App bị kill có callback luôn không?**

Không. iOS có thể terminate app đang suspended hoặc bị memory pressure mà không báo. Persist dữ liệu khi transaction hoàn thành, không đợi terminate. Khi khởi động lại, load persisted state và reconcile backend; task đang chạy trong RAM không còn. Background transfer/extension có lifecycle riêng, không đồng nghĩa main app vẫn chạy.

**Câu 3: SwiftUI scenePhase và view onDisappear khác gì?**

scenePhase theo trạng thái UI scene (active, inactive, background); onDisappear theo sự hiện diện của một view trong hierarchy. Push màn hình có thể gọi onDisappear mà scene vẫn active; scene background không nhất thiết làm view biến mất. Chọn callback theo công việc muốn điều khiển.
