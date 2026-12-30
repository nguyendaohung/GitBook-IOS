# Vòng đời ứng dụng iOS: App, Scene và Background

Vòng đời ứng dụng iOS mô tả những trạng thái ứng dụng đi qua từ khi khởi động, đang hoạt động, chuyển xuống nền cho tới khi bị hệ thống kết thúc. Ví dụ, khi người dùng khóa màn hình, ứng dụng không nhất thiết bị đóng ngay. Hiểu các trạng thái giúp chúng ta biết khi nào lưu dữ liệu, khi nào dừng công việc và khi nào khôi phục.

## Ứng dụng thay đổi trạng thái ra sao?

<figure><img src="../.gitbook/assets/image (3).png" alt="Các trạng thái vòng đời iOS"><figcaption>Sơ đồ app lifecycle truyền thống; iOS hiện đại bổ sung quản lý theo scene.</figcaption></figure>

| Trạng thái | Người dùng tương tác? | Code chạy? |
| --- | --- | --- |
| Active (foreground) | Có | Có |
| Inactive | Không nhận tương tác bình thường trong chuyển trạng thái | Có thể chạy |
| Background | Không hiển thị foreground | Thời gian/quyền chạy giới hạn |
| Suspended | Không | Process có thể còn memory nhưng không thực thi |
| Not running / terminated | Không | Không còn process thực thi |

Khi app launch, willFinishLaunching/didFinishLaunching là nơi cấu hình service ở phạm vi process nếu phù hợp. Khi người dùng rời app, scene (phiên giao diện ứng dụng) chuyển inactive/background (đang ở hậu cảnh); hệ thống có thể suspend và terminate mà không gọi callback (hàm được gọi lại khi có sự kiện hoặc kết quả) kết thúc. Không đợi applicationWillTerminate để persist dữ liệu quan trọng.

Background khác với background thread (luồng thực thi): tạo DispatchQueue hoặc Task không cấp quyền giữ app chạy nền.

## App lifecycle hiện đại: AppDelegate, SceneDelegate và SwiftUI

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

## Tách app process, scene và màn hình

Ví dụ app đang mở chi tiết, người dùng nhận cuộc gọi hoặc chuyển sang app khác. Scene (phiên giao diện) chuyển trạng thái active/inactive/background; màn hình vẫn có thể tồn tại trong memory. App process có thể bị suspend hoặc terminate mà không gọi callback dọn dẹp. Do đó lưu dữ liệu quan trọng khi thay đổi, giảm work khi background, khôi phục session khi mở lại; không chờ appWillTerminate để ghi dữ liệu.

## Kiểm tra kiến thức

### 1. SceneDelegate vs AppDelegate?

AppDelegate xử lý sự kiện cấp ứng dụng như launch và một số system callbacks. SceneDelegate phụ trách từng UI scene/session trên app dùng scene-based lifecycle (vòng đời), ví dụ tạo window và scene foreground/background. Nhiều scene có thể ở trạng thái khác nhau. SwiftUI dùng App/Scene và scenePhase, vẫn có thể cần AppDelegate adaptor cho system callbacks.

### 2. App bị kill có callback luôn không?

Không. iOS có thể terminate app đang suspended hoặc bị memory pressure (áp lực bộ nhớ) mà không báo. Persist dữ liệu khi transaction hoàn thành, không đợi terminate. Khi khởi động lại, load persisted state và reconcile backend (máy chủ cung cấp dữ liệu và nghiệp vụ); task đang chạy trong RAM không còn. Background transfer/extension có lifecycle riêng, không đồng nghĩa main app vẫn chạy.

### 3. SwiftUI scenePhase và view onDisappear khác gì?

scenePhase theo trạng thái UI scene (active, inactive, background); onDisappear theo sự hiện diện của một view trong hierarchy. Push màn hình có thể gọi onDisappear mà scene vẫn active; scene background không nhất thiết làm view biến mất. Chọn callback theo công việc muốn điều khiển.

### Câu hỏi ôn tập bổ sung

**App inactive vs background?**

Inactive có thể foreground nhưng không nhận interaction; background không hiển thị, execution giới hạn.

**async/await có giữ app chạy background?**

Không. Swift task chạy trong process và không cấp quyền background execution. Khi app suspend, work có thể ngừng; khi terminate, memory mất. Dùng system-approved background URLSession, BGTask hoặc capability phù hợp use case, lưu checkpoint và reconcile khi app mở lại.

## Bài thực hành

Log launch, scene state khi Home/foreground/lock và mở lại sau kill. Kiểm tra dữ liệu quan trọng được persist trước đó.

**Đề cương phần:** [Phần 2. UIKit và SwiftUI](../ui-+-autolayout/README.md)

**Bài tiếp theo:** [Vòng đời UIViewController: từ init đến deinit](uiviewcontroller-lifecycle.md)
