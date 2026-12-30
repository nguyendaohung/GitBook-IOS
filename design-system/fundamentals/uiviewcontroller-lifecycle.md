# Vòng đời UIViewController: từ init đến deinit

UIViewController quản lý một màn hình UIKit (framework giao diện truyền thống của iOS) và các View thuộc về màn hình đó. Trong quá trình tạo, hiển thị, chuyển sang màn hình khác rồi quay lại, hệ thống gọi các phương thức vòng đời khác nhau. Chúng ta cần hiểu từng phương thức được gọi khi nào và nên đặt đoạn code nào ở đó.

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

init tạo controller, nhưng root view có thể chưa load. init(coder:) dùng khi unarchive storyboard/XIB; init(nibName:bundle:) hỗ trợ tạo từ nib. loadView tạo root view khi cần; nếu override (ghi đè phương thức kế thừa) để xây programmatic root view, gán view đúng. viewDidLoad gọi mỗi lần root view được load (thường một lần trong vòng đời VC trên iOS hiện đại), không có cơ chế đảm bảo API (giao diện giao tiếp giữa các thành phần/hệ thống) chỉ chạy một lần toàn app.

Appearance callback (hàm được gọi lại khi có sự kiện hoặc kết quả) có thể lặp khi push/pop/present/dismiss. Layout callback có thể chạy nhiều lần khi constraint (ràng buộc bố cục), safe area (vùng bố trí tránh phần bị che của hệ thống), kích thước thay đổi. deinit (hàm chạy khi đối tượng được giải phóng) kiểm tra object vòng đời; didReceiveMemoryWarning là cơ hội loại bỏ cache (bộ nhớ đệm) tái tạo được, không nên dùng làm cơ chế lưu dữ liệu cuối cùng.

Đây là thứ tự điển hình, không phải log tuyệt đối cho mọi transition/containment hay interactive cancellation (yêu cầu hủy tác vụ). Phần ví dụ dưới đây giúp kiểm tra bằng thực nghiệm.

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

Không dùng viewDidLoad để đảm bảo API chỉ gọi một lần toàn app; VC mới tạo sẽ có lifecycle (vòng đời) mới. viewWillAppear có thể gọi lại khi dismiss/push/pop. Không đặt network request/constraint creation không guard trong viewDidLayoutSubviews. Khi app foreground/background (đang ở hậu cảnh), dùng Scene/App lifecycle thay vì suy ra chỉ từ VC appearance.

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

UIViewController hoạt động trên main actor trong SDK (bộ công cụ và thư viện phát triển) concurrency annotations; công việc tính toán nặng cần service/executor phù hợp. Task trên VC có thể giữ self qua await nếu capture mạnh; weak capture trước await và tránh giữ self lâu khi không cần. Cancellation không tự chấm dứt work không hỗ trợ cancel. Nếu data phải load khi screen bị cover/present, vòng đời chọn theo nghiệp vụ thay vì luôn cancel viewDidDisappear.

### UIKit và SwiftUI lifecycle

viewDidLoad không có tương đương hoàn toàn trong SwiftUI. View struct init/body có thể chạy nhiều lần, state sống theo identity; .task(id:) async theo identity, onAppear có thể lặp. UIKit quản lý UIViewController instance, SwiftUI quản lý UI declaration và state. Cùng một ViewModel/repository có thể chia sẻ giữa hai framework; xem bài [SwiftUI](../ui-+-autolayout/swiftui.md) để so sánh Counter, layout, navigation, UIHostingController và representable.

## Chọn callback dựa trên phần việc

Khi một UIViewController được tạo, view chưa nhất thiết load. viewDidLoad thích hợp setup hierarchy, constraint, binding mỗi lần view được load; viewWillAppear thích hợp đồng bộ state trước mỗi lần màn hình hiện; viewDidAppear dành cho hành động cần view đã xuất hiện. Layout callbacks có thể lặp nhiều lần khi đổi kích thước, rotation, Dynamic Type. Không đặt request mới vô điều kiện ở mọi callback.

## Kiểm tra kiến thức

### 1. viewDidLoad và viewWillAppear chọn chỗ gọi API?

Nếu chỉ tải lần đầu trong vòng đời view và đã có cơ chế retry, gọi từ viewDidLoad hoặc ViewModel được kích hoạt một lần. Nếu màn hình cần cập nhật khi quay lại từ Edit, viewWillAppear có thể kiểm tra dữ liệu dirty/TTL rồi refresh. Không mặc định gọi API mỗi lần viewWillAppear; tránh duplicate request và giữ UI state khi push/pop.

### 2. viewDidDisappear có nghĩa VC deinit?

Không. View controller có thể còn được navigation stack hoặc parent giữ; push B làm A disappear nhưng A vẫn sống. deinit chỉ chạy khi không còn strong owner. Nếu pop hẳn rồi không deinit, kiểm tra coordinator, callback, subscription hoặc task giữ VC.

### 3. viewDidLayoutSubviews có gọi một lần?

Không. UIKit có thể layout nhiều lần do constraint thay đổi hoặc bounds thay đổi. Dùng để cập nhật geometry cần kích thước cuối của view, không tạo subview hoặc network request mới mỗi lần. Nếu tính toán đắt, cache theo bounds và chỉ update khi thay đổi.

### Câu hỏi ôn tập bổ sung

**Khi nào deinit không chạy?**

Nếu còn strong owner, deinit chưa chạy: navigation/parent còn giữ, cache/coordinator giữ theo thiết kế, task/subscription/callback tạo strong cycle. Pop màn hình rồi dùng Memory Graph xác định path giữ. Không mặc định mọi object sống lâu đều leak; xem expected vòng đời.

**Child ViewController containment đúng thứ tự?**

Khi thêm, gọi parent.addChild(child), thêm child.view vào hierarchy, thiết lập layout rồi child.didMove(toParent: parent). Khi bỏ, child.willMove(toParent: nil), remove view và child.removeFromParent(). Containment giúp UIKit quản lý callback/lifecycle; chỉ addSubview child.view không đủ.

## Bài thực hành

- Push/pop VC, log lifecycle, rotate device; thêm task/cancellation và kiểm tra deinit.
- Log từng method ở A và B khi push/pop, rotation, present/dismiss. So sánh viewDidDisappear với deinit.

**Bài trước:** [Vòng đời ứng dụng iOS: App, Scene và Background](ios-app-lifecycle.md)

**Bài tiếp theo:** [Storyboard, XIB và Programmatic UIKit](../ui-+-autolayout/storyboard-vs-xib.md)
