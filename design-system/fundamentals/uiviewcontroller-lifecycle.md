# Vòng đời UIViewController: từ init đến deinit

Mở Gallery, push Detail rồi pop lại Gallery. Bạn có thấy Gallery được tạo lại không? Lifecycle phân biệt việc controller tồn tại, root view load, layout và visibility. Đặt code ở đúng giai đoạn giúp tránh thêm constraint nhiều lần hoặc gọi API không cần thiết.

## Theo dõi một lần mở màn hình

<figure><img src="../.gitbook/assets/image (2).png" alt="Sơ đồ vòng đời UIViewController"><figcaption>Vòng đời load, appearance và disappearance của controller.</figcaption></figure>

```text
init → loadView → viewDidLoad
     → viewWillAppear → layout (có thể lặp) → viewDidAppear
     → viewWillDisappear → viewDidDisappear
     → nếu hết strong owner: deinit

Khi quay lại A từ B (A vẫn thuộc navigation stack):
A.viewWillAppear → layout nếu cần → A.viewDidAppear
```

init tạo controller, nhưng root view có thể chưa load. init(coder:) dùng khi unarchive storyboard/XIB; init(nibName:bundle:) hỗ trợ tạo từ nib. loadView tạo root view khi cần; nếu override để xây programmatic root view, gán view đúng. viewDidLoad gọi mỗi lần root view được load (thường một lần trong vòng đời VC trên iOS hiện đại), không có cơ chế đảm bảo API chỉ chạy một lần toàn app.

Appearance callback có thể lặp khi push/pop/present/dismiss. Layout callback có thể chạy nhiều lần khi constraint, safe area, kích thước thay đổi. deinit kiểm tra object lifetime; didReceiveMemoryWarning là cơ hội loại bỏ cache tái tạo được, không nên dùng làm cơ chế lưu dữ liệu cuối cùng.

Đây là thứ tự điển hình, không phải log tuyệt đối cho mọi transition/containment hay interactive cancellation. Phần ví dụ dưới đây giúp kiểm tra bằng thực nghiệm.

## UIKit thực hành: xây màn hình theo lifecycle

### Khi nào dùng từng lifecycle method?

| Method | Khi sử dụng |
| --- | --- |
| loadView | Tạo root view thủ công nếu không dùng storyboard/XIB |
| viewDidLoad | Setup views, constraints, data source, binding một lần mỗi load |
| viewWillAppear | Refresh dữ liệu cần cập nhật mỗi khi quay lại màn hình |
| viewDidAppear | Bắt đầu tác vụ cần view đã hiển thị, analytics screen event |
| viewDidLayoutSubviews | Điều chỉnh theo bounds/layout thực tế, có thể chạy nhiều lần |
| viewWillDisappear | Chuẩn bị transition, commit editing khi phù hợp |
| viewDidDisappear | Dừng animation/timer/observer theo screen visibility |
| deinit | Kiểm tra giải phóng object và cleanup lifetime còn lại |

Không dùng viewDidLoad để đảm bảo API chỉ gọi một lần toàn app; VC mới tạo sẽ có lifecycle mới. viewWillAppear có thể gọi lại khi dismiss/push/pop. Không đặt network request/constraint creation không guard trong viewDidLayoutSubviews. Khi app foreground/background, dùng Scene/App lifecycle thay vì suy ra chỉ từ VC appearance.

### Ví dụ UIKit programmatic

```swift
import UIKit

final class DetailsViewController: UIViewController {
    private let titleLabel = UILabel()
    private var loadTask: Task<Void, Never>?

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        titleLabel.translatesAutoresizingMaskIntoConstraints = false
        titleLabel.numberOfLines = 0
        titleLabel.font = .preferredFont(forTextStyle: .headline)
        titleLabel.adjustsFontForContentSizeCategory = true
        view.addSubview(titleLabel)
        NSLayoutConstraint.activate([
            titleLabel.leadingAnchor.constraint(equalTo: view.layoutMarginsGuide.leadingAnchor),
            titleLabel.trailingAnchor.constraint(equalTo: view.layoutMarginsGuide.trailingAnchor),
            titleLabel.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor, constant: 16)
        ])
    }

    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        loadTask?.cancel()
        loadTask = Task { [weak self] in
            // Replace with a repository async API.
            await Task.yield()
            guard !Task.isCancelled else { return }
            self?.titleLabel.text = "Details loaded"
        }
    }

    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        loadTask?.cancel()
        loadTask = nil
    }
}
```

UIViewController hoạt động trên main actor trong SDK concurrency annotations; CPU-heavy work cần service/executor phù hợp. Task trên VC có thể giữ self qua await nếu capture mạnh; weak capture trước await và tránh giữ self lâu khi không cần. Cancellation không tự chấm dứt work không hỗ trợ cancel. Nếu data phải load khi screen bị cover/present, lifetime chọn theo nghiệp vụ thay vì luôn cancel viewDidDisappear.

### UIKit và SwiftUI lifecycle

viewDidLoad không có tương đương hoàn toàn trong SwiftUI. View struct init/body có thể chạy nhiều lần, state sống theo identity; .task(id:) async theo identity, onAppear có thể lặp. UIKit quản lý UIViewController instance, SwiftUI quản lý UI declaration và state. Cùng một ViewModel/repository có thể chia sẻ giữa hai framework; xem bài [SwiftUI](../ui-+-autolayout/swiftui.md) để so sánh Counter, layout, navigation, UIHostingController và representable.

## Bài tập trong bài

- Push/pop VC, log lifecycle, rotate device; thêm task/cancellation và kiểm tra deinit.

## Kiểm tra kiến thức

**viewDidLayoutSubviews có gọi một lần?**

Không, rotation, constraints, safe area, dynamic content đều có thể trigger.

**Khi nào deinit không chạy?**

Retain cycle, coordinator/parent giữ VC, observer/timer/subscription còn giữ object; dùng Memory Graph.

**viewDidLoad và viewWillAppear chọn chỗ gọi API?**

viewDidLoad setup/binding, load một lần mỗi VC nếu phù hợp; viewWillAppear refresh theo nghiệp vụ, có thể lặp. Cancel/guard stale results.

**Child ViewController containment đúng thứ tự?**

addChild, add child.view/layout, didMove; remove gọi willMove(nil), remove view, removeFromParent.

**viewDidDisappear có nghĩa VC deinit?**

Không, navigation stack/presenter/owner vẫn có thể giữ; cancel visibility work tùy lifetime.

## Bài thực hành

Log từng method ở A và B khi push/pop, rotation, present/dismiss. So sánh viewDidDisappear với deinit.

**Bài trước:** [Vòng đời ứng dụng iOS: App, Scene và Background](ios-app-lifecycle.md)

**Bài tiếp theo:** [Storyboard, XIB và Programmatic UIKit](../ui-+-autolayout/storyboard-vs-xib.md)
