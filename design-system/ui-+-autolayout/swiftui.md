# SwiftUI

## 1. Định nghĩa

SwiftUI là framework declarative UI của Apple (iOS 13+). Thay vì trực tiếp thay đổi từng UIView, ta mô tả UI tương ứng với state hiện tại. Khi dependency thay đổi, SwiftUI tính lại body cần thiết, đối chiếu identity và cập nhật UI.

UIKit là imperative UI: tạo UIView/UIViewController, cấu hình constraint, quản lý lifecycle, nhận event rồi gọi code thay đổi view (set text, reloadData...). UIKit vẫn là framework native hiện đại; SwiftUI không thay thế mọi API UIKit.

```text
UIKit:   Event → Controller → mutate model → update từng view
SwiftUI: Event → update state → body(state) → framework update UI
```

| Tiêu chí | UIKit | SwiftUI |
| --- | --- | --- |
| UI | UIView/UIViewController (reference type) | View thường là struct, mô tả UI |
| Update | Gọi update/reload/snapshot, binding tự thiết kế | State thay đổi kích hoạt cập nhật dependency |
| Layout | Auto Layout, frame, UIStackView | HStack/VStack/ZStack, modifier, size proposal |
| Lifecycle | viewDidLoad, viewWillAppear, viewDidDisappear... | Identity, onAppear/onDisappear, task |
| List | UITableView/UICollectionView, reusable cells | List, ForEach, LazyVStack/LazyVGrid |
| Navigation | UINavigationController, present/dismiss | NavigationStack, path, sheet/alert theo state |
| Data binding | Delegate, closure, Combine, RxSwift | @State, @Binding, ObservableObject/Observation |
| Custom UI | UIView subclass, Core Animation, drawing | View composition, Shape, Canvas, representable |
| OS | Hỗ trợ app có deployment target cũ | API mới khác nhau theo iOS version |
| Testing | XCTest/UI test, VC/service test | Test state/model, preview, XCUITest |

### Khi nào sử dụng?

* App UIKit lớn, UI tùy chỉnh phức tạp, SDK phụ thuộc UIKit hoặc hỗ trợ OS cũ: giữ UIKit, migrate từng màn hình.
* Feature mới có UI theo state (settings, paywall, form, gallery): SwiftUI giảm boilerplate, dễ composition.
* Không kết luận framework nào luôn nhanh hơn. Profile launch, scrolling, memory, layout trên device thật. SwiftUI có thể tốn chi phí nếu identity không ổn định hoặc body làm việc nặng; UIKit có thể lag khi main thread xử lý layout/image decode.

## 2. Cùng một màn hình Counter bằng hai framework

### UIKit

```swift
import UIKit

final class CounterViewController: UIViewController {
    private var count = 0
    private let countLabel = UILabel()
    private let incrementButton = UIButton(type: .system)

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        incrementButton.setTitle("Increment", for: .normal)
        incrementButton.addTarget(self, action: #selector(increment),
                                  for: .touchUpInside)

        let stack = UIStackView(arrangedSubviews: [countLabel, incrementButton])
        stack.axis = .vertical
        stack.alignment = .center
        stack.spacing = 16
        stack.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(stack)
        NSLayoutConstraint.activate([
            stack.centerXAnchor.constraint(equalTo: view.centerXAnchor),
            stack.centerYAnchor.constraint(equalTo: view.centerYAnchor)
        ])
        render()
    }

    @objc private func increment() {
        count += 1
        render()
    }

    private func render() {
        countLabel.text = "Count: \(count)"
    }
}
```

Controller sở hữu count và label. Nếu đổi count mà quên gọi render(), UI không tự đổi. UIKit có thể dùng binding/Combine/RxSwift để tự động hóa render; imperative không nghĩa là không có data binding.

### SwiftUI

```swift
import SwiftUI

struct CounterView: View {
    @State private var count = 0

    var body: some View {
        VStack(spacing: 16) {
            Text("Count: \(count)")
            Button("Increment") {
                count += 1
            }
        }
    }
}
```

@State là storage do SwiftUI quản lý theo identity của CounterView. Khi count đổi, body được đánh giá lại; không cần giữ UILabel hay gọi render(). View struct có thể được tạo lại nhiều lần mà state vẫn còn nếu identity không đổi.

## 3. State, Binding và data flow

| Wrapper | Ownership | Sử dụng |
| --- | --- | --- |
| @State | View sở hữu storage | Giá trị local, ví dụ showSheet, selectedTab; iOS 17 có thể giữ @Observable reference |
| @Binding | Không sở hữu, đọc/ghi storage của owner | Child chỉnh state của parent |
| @StateObject | View sở hữu ObservableObject | Model tạo một lần theo identity, iOS 14+ |
| @ObservedObject | Không sở hữu lifetime | Model được parent/DI truyền vào |
| @EnvironmentObject | Không sở hữu | ObservableObject được inject vào environment |
| @Environment | Đọc environment value | dismiss, colorScheme, locale, dependency |
| @Observable / @Bindable | Observation iOS 17+ | Theo dõi property được đọc; tạo binding tới model |

```swift
import SwiftUI

struct SettingsView: View {
    @State private var notificationsEnabled = false

    var body: some View {
        VStack {
            NotificationToggle(isEnabled: $notificationsEnabled)
            Text(notificationsEnabled ? "Enabled" : "Disabled")
        }
    }
}

struct NotificationToggle: View {
    @Binding var isEnabled: Bool

    var body: some View {
        Toggle("Notifications", isOn: $isEnabled)
    }
}
```

$notificationsEnabled là projected value kiểu Binding<Bool>. Child không copy giá trị sang @State vì sẽ tạo hai nguồn sự thật khác nhau. Binding không tự lưu vào server/UserDefaults; persistence là trách nhiệm model/service.

### ObservableObject (iOS 14+) và Observation (iOS 17+)

```swift
import SwiftUI

@MainActor
final class LegacyProfileModel: ObservableObject {
    @Published var name = ""
    @Published private(set) var isSaving = false

    func save() async {
        guard !isSaving else { return }
        isSaving = true
        defer { isSaving = false }
        // Gọi repository thực tế tại đây.
    }
}

struct LegacyProfileView: View {
    @StateObject private var model = LegacyProfileModel()

    var body: some View {
        Form {
            TextField("Name", text: $model.name)
            Button("Save") {
                Task { await model.save() }
            }
            .disabled(model.isSaving)
        }
    }
}
```

Nếu parent đã sở hữu model, child dùng @ObservedObject var model: LegacyProfileModel. Không tạo @ObservedObject inline rồi kỳ vọng lifetime ổn định.

```swift
import SwiftUI
import Observation

@Observable
@MainActor
final class ProfileModel {
    var name = ""
    var email = ""
}

struct ModernProfileView: View {
    @State private var model = ProfileModel()

    var body: some View {
        ProfileForm(model: model)
    }
}

struct ProfileForm: View {
    @Bindable var model: ProfileModel

    var body: some View {
        Form {
            TextField("Name", text: $model.name)
            TextField("Email", text: $model.email)
        }
    }
}
```

Observation theo dõi property được đọc trong body; không cần @Published. @Bindable tạo binding, không tạo ownership. Cả hai mô hình cần main actor cho UI state; Observation không tự đảm bảo thread safety.

## 4. SwiftUI View lifecycle và identity

Khác với UIViewController là một class instance có lifecycle callbacks, SwiftUI View thường là struct mô tả UI. Cần phân biệt ba vòng đời: **View value** (init/body có thể chạy nhiều lần), **View identity/state** (tồn tại khi identity được framework giữ) và **appearance/task** (gắn với việc view xuất hiện hoặc biến mất). Không có một chuỗi callback cố định tương đương hoàn toàn UIKit.

### 4.1. Sơ đồ vòng đời SwiftUI

```text
Parent / Navigation / Conditional UI
                |
                v
         View.init(...)
                |
                v
   SwiftUI nhận diện View identity
   Tạo hoặc tái sử dụng state storage
                |
                v
          body evaluated
                |
                v
      Reconcile UI + layout
                |
                v
       onAppear / .task (*)
                |
                v
           View visible
                |
      State / Binding / Environment
      / Observable dependency đổi
                |
                v
       body có thể chạy lại
                |
                +----> Reconcile / layout
                |
                v
        View không còn xuất hiện
        onDisappear / task cancellation
                |
       +--------+---------+
       |                  |
  Identity giữ lại    Identity bị loại bỏ
  State có thể còn     State storage kết thúc
       |                  |
  Xuất hiện lại       Model deinit khi hết
  onAppear / task     strong references
```

(*) Sơ đồ là mô hình khái niệm, không phải cam kết thứ tự giữa layout, onAppear, task và frame đầu tiên. Framework có thể evaluate body hoặc tạo View value trước khi view thực sự xuất hiện; callbacks của parent/child và transitions không có thứ tự tổng quát cố định.

### 4.2. Ý nghĩa và cách sử dụng từng giai đoạn

#### init(...)

* Được gọi khi một View value được tạo. Có thể gọi nhiều lần khi parent body chạy lại, kể cả khi màn hình đang hiển thị.
* Dùng để nhận input, dependency và thiết lập giá trị ban đầu; không gọi API, tracking hoặc khởi tạo resource nặng tại đây.
* Không tương đương viewDidLoad. @State/@StateObject đã được gắn vào identity sẽ không tự reset chỉ vì init chạy lại.

#### body

* Mô tả UI dựa trên state/dependency hiện tại; SwiftUI có thể đọc body nhiều lần, gộp các thay đổi hoặc bỏ qua subtree không cần cập nhật.
* Body chạy lại không đồng nghĩa toàn bộ màn hình được render lại hoặc onAppear chạy lại.
* Giữ body nhẹ, không mutate state, gọi API, đăng ký observer hoặc thực hiện side effect tại đây.

#### onAppear

```swift
Text("Profile")
    .onAppear {
        print("Profile appeared")
    }
```

* Được gọi khi view xuất hiện theo semantics của container/modifier; Apple mô tả action hoàn thành trước frame đầu tiên của view xuất hiện, thời điểm chính xác phụ thuộc loại view.
* Có thể lặp khi pop về màn trước, đổi tab, show/hide conditional view hoặc lazy row xuất hiện lại.
* Dùng cho thao tác đồng bộ nhẹ, refresh trigger, tracking có kiểm soát duplicate. Không bảo đảm đúng một lần hay animation đã kết thúc.
* Gần với nhóm viewWillAppear/viewDidAppear về mục đích, không có mapping 1:1.

#### .task và .task(id:) (iOS 15+)

```swift
Text("Product")
    .task(id: productID) {
        await model.load(productID)
    }
```

* .task bắt đầu async work gắn với view; SwiftUI có thể hủy task khi view biến mất. Khi xuất hiện lại task có thể chạy lại.
* .task(id:) hủy task trước và bắt đầu task mới khi giá trị id thay đổi.
* Cancellation là cooperative: kiểm tra Task.checkCancellation() sau await, không ghi stale response; service phải hỗ trợ cancellation nếu muốn dừng work.
* Task { } tự tạo trong onAppear không tự được ràng buộc cancellation giống .task; cần giữ handle và cancel nếu phù hợp.
* Dùng .task để gọi API, search, quan sát AsyncSequence; không dùng body/init.

#### onChange(of:)

```swift
// iOS 17+
.onChange(of: selectedTab) { oldValue, newValue in
    print("Tab changed:", oldValue, newValue)
}
```

* Theo dõi thay đổi của giá trị Equatable trong quá trình cập nhật view; không phải callback cho mọi assignment.
* iOS 17 có overload initial: true để chạy cả lần đầu; iOS 14+ có overload closure nhận newValue (deprecated từ iOS 17).
* Dùng side effect nhẹ khi selection/filter thay đổi; dùng .task(id:) nếu cần async cancellation. Tránh cập nhật chính giá trị đang quan sát gây vòng lặp.

#### Layout

SwiftUI dùng size proposal, measurement và placement, có thể lặp nhiều lần mà không có viewWillLayoutSubviews/viewDidLayoutSubviews tương đương trực tiếp. Dùng GeometryReader hoặc custom Layout (iOS 16+) khi cần kích thước thực tế; không thay state vô điều kiện trong quá trình layout.

#### onDisappear

```swift
Text("Live room")
    .onDisappear {
        print("Live room disappeared")
    }
```

* Được gọi khi view biến mất theo semantics của container; thời điểm phụ thuộc loại view. Không bảo đảm object đã giải phóng, transition đã kết thúc hoặc app đã vào background.
* Dùng dừng timer/animation hoặc visibility-scoped subscription, flush tracking nếu phù hợp.
* Không tự disconnect WebSocket dùng chung toàn app chỉ vì một screen biến mất; chọn owner theo phạm vi connection.

#### Kết thúc identity và deinit

View struct copyable thông thường không có deinit. Khi identity bị loại bỏ, framework kết thúc state storage tương ứng; class ViewModel chỉ deinit khi không còn strong owner (có thể muộn hơn do Task, cache, coordinator hoặc subscription). onDisappear khác deinit.

### 4.3. So sánh với UIViewController lifecycle

| UIKit | SwiftUI | Khác biệt quan trọng |
| --- | --- | --- |
| init | View.init | SwiftUI value có thể được tạo lại nhiều lần |
| loadView | body / view composition | Declarative, không tạo root UIView thủ công |
| viewDidLoad | Không có tương đương trực tiếp | .task + guard/model ownership cho initial load |
| viewWillAppear | onAppear / .task | Không đảm bảo cùng thời điểm transition |
| viewDidAppear | Không có callback chính xác tương đương | onAppear không chứng minh frame/animation đã hoàn tất |
| viewWillLayoutSubviews / viewDidLayoutSubviews | Layout / GeometryReader | Nhiều layout passes, không có callback 1:1 |
| viewWillDisappear / viewDidDisappear | onDisappear | Không phân tách chính xác trước/sau transition |
| deinit | Model class deinit / identity removal | View value không phải object có ARC lifecycle riêng |
| App/Scene lifecycle | @Environment scenePhase | Tách biệt screen appearance |

Xem thêm [UIViewController lifecycle](../fundamentals/uiviewcontroller-lifecycle.md).

### 4.4. Thực hành log lifecycle: Screen A → Screen B → Pop A

Ví dụ iOS 16+, chạy từng thao tác và xem console Xcode.

```swift
import SwiftUI

final class LifecycleModel: ObservableObject {
    let name: String

    init(name: String) {
        self.name = name
        print(name, "model init")
    }

    deinit {
        print(name, "model deinit")
    }
}

struct LifecycleScreen: View {
    let name: String
    @State private var count = 0
    @StateObject private var model: LifecycleModel

    init(name: String) {
        self.name = name
        _model = StateObject(wrappedValue: LifecycleModel(name: name))
        print(name, "view init")
    }

    var body: some View {
        let _ = print(name, "body", count, model.name)

        VStack(spacing: 20) {
            Text("Screen " + name)
            Button("Count: " + String(count)) {
                count += 1
            }

            if name == "A" {
                NavigationLink("Push B") {
                    LifecycleScreen(name: "B")
                }
            }
        }
        .navigationTitle(name)
        .onAppear { print(name, "onAppear") }
        .onDisappear { print(name, "onDisappear") }
        .task {
            print(name, "task start")
            do {
                // Mô phỏng work theo visibility.
                try await Task.sleep(nanoseconds: 60_000_000_000)
                print(name, "task completed")
            } catch {
                print(name, "task cancelled")
            }
        }
    }
}

struct LifecycleDemo: View {
    var body: some View {
        NavigationStack {
            LifecycleScreen(name: "A")
        }
    }
}
```

Log minh họa có thể quan sát, không phải expected output cố định:

```text
Show A:
A view init
A model init
A body 0 A
A onAppear
A task start

Tap Count:
A body 1 A
// Không mặc định gọi lại onAppear, không reset count.

Push A -> B:
B view init
B model init
B body 0 B
A onDisappear
B onAppear
A task cancelled
B task start

Pop B -> A:
B onDisappear
A onAppear
B task cancelled
A task start
B model deinit (khi hết strong references)
// A count vẫn là 1 nếu identity được giữ.
```

NavigationStack thường giữ state của destination còn trong stack. Container/OS có thể tạo view trước, giữ lại view/model hoặc sắp xếp callbacks khác nhau; log model deinit có thể đến muộn. Không dùng số lần init/body/onAppear hoặc thứ tự log trên làm business contract.

| Tình huống | Điều thường xảy ra | State |
| --- | --- | --- |
| Mở A | init/body, appearance, task | Initial state |
| Count thay đổi | body có thể chạy lại | Count tăng |
| Push B | B xuất hiện, A có thể disappear | A thường được giữ |
| Pop B | A xuất hiện lại, B bị remove | A giữ state; B kết thúc identity nếu bị loại bỏ |
| Present/dismiss sheet | Sheet có lifecycle riêng; A có thể vẫn xuất hiện | Không giả định A onDisappear |
| Đổi tab | Appearance phụ thuộc container | State có thể được giữ |
| Scroll lazy list | Row appear/disappear có thể lặp | Không dùng row appearance làm one-time init |
| Đổi .id | Subtree identity mới | Local state reset |
| App background | scenePhase thay đổi | Không bảo đảm onDisappear |

### 4.5. Identity và lifetime của state

Structural identity phụ thuộc vị trí và kiểu view trong hierarchy; explicit identity có thể dùng .id hoặc stable ID của ForEach.

```swift
struct IdentityDemo: View {
    @State private var show = true
    @State private var version = 0

    var body: some View {
        VStack {
            Button("Show / Hide") { show.toggle() }
            Button("Reset child") { version += 1 }

            if show {
                LocalCounter()
                    .id(version)
            }
        }
    }
}

struct LocalCounter: View {
    @State private var count = 0

    var body: some View {
        Button("Count: " + String(count)) {
            count += 1
        }
    }
}
```

* Parent body chạy lại nhưng child identity giữ nguyên: count vẫn còn.
* show false loại bỏ child, show true tạo identity mới: count về 0.
* version đổi làm explicit identity đổi: state và StateObject của subtree có thể được khởi tạo lại.
* Không dùng .id(UUID()) mỗi render hoặc ForEach index cho collection reorder/insert/delete nếu state gắn với item; dùng ID nghiệp vụ ổn định.

| Property wrapper | Lifetime |
| --- | --- |
| @State | Storage theo view identity |
| @StateObject | Một owned ObservableObject theo identity; init expression được trì hoãn qua autoclosure |
| @ObservedObject | Observe model do nơi khác sở hữu; không bảo đảm giữ model ổn định khi view value được tạo lại |
| @Binding | Trỏ tới source of truth của owner |
| @State + @Observable (iOS 17+) | Giữ observable reference theo identity; expression tạo default object vẫn có thể được evaluate khi View value init |

Nếu parameter truyền vào StateObject thay đổi nhưng identity không đổi, model cũ vẫn được giữ; dùng method update, .task(id:) hoặc ownership khác, chỉ đổi .id khi thực sự muốn reset toàn subtree.

### 4.6. Gọi API lần đầu, refresh và cancellation

Không có viewDidLoad đúng nghĩa trong SwiftUI. Nếu nghiệp vụ yêu cầu load một lần mỗi model identity, dùng guard trong model, không chỉ đặt API vào onAppear. Ví dụ iOS 15+ (repository thật thay cho closure minh họa):

```swift
import SwiftUI

@MainActor
final class DetailModel: ObservableObject {
    @Published private(set) var title = ""
    @Published private(set) var error: String?
    @Published private(set) var isLoading = false

    private var loadedID: String?
    private var generation = 0

    func load(
        id: String,
        force: Bool = false,
        fetch: (String) async throws -> String
    ) async {
        if !force, loadedID == id { return }

        generation += 1
        let request = generation
        isLoading = true
        error = nil

        defer {
            if request == generation { isLoading = false }
        }

        do {
            let result = try await fetch(id)
            try Task.checkCancellation()
            guard request == generation else { return }
            title = result
            loadedID = id
        } catch {
            guard request == generation, !Task.isCancelled,
                  !(error is CancellationError) else { return }
            self.error = error.localizedDescription
        }
    }
}

struct DetailLifecycleView: View {
    let productID: String
    @StateObject private var model = DetailModel()

    var body: some View {
        VStack {
            Text(model.title)
            if model.isLoading { ProgressView() }
            if let error = model.error { Text(error) }
        }
        .task(id: productID) {
            await model.load(id: productID, fetch: fetch)
        }
    }

    private func fetch(_ id: String) async throws -> String {
        // Thay bằng repository.fetch(id).
        try await Task.sleep(nanoseconds: 500_000_000)
        return "Product " + id
    }
}
```

Guard loadedID giúp tránh load lại sau khi thành công cùng ID; nếu request bị cancel hoặc lỗi thì lần xuất hiện sau có thể retry. generation chặn response cũ ghi đè khi request overlap. Nếu cần refresh mỗi lần xuất hiện, bỏ guard theo nghiệp vụ hoặc dùng force. Với data phải tồn tại sau pop, đặt owner ở parent/store/repository thay vì local screen. Cache toàn app, dedup in-flight requests và screen-level initial load là các phạm vi khác nhau.

### 4.7. App/Scene lifecycle trong SwiftUI

App lifecycle không phải View lifecycle. iOS 14+ dùng App/WindowGroup và scenePhase; có thể dùng UIApplicationDelegateAdaptor khi cần tích hợp delegate SDK.

```text
App.init -> App.body -> Scene / WindowGroup
                            |
                          active
                            |
                         inactive
                            |
                         background
                            |
               inactive / active khi quay lại
```

Các chuyển đổi có thể bỏ qua trạng thái trung gian hoặc lặp, và hệ điều hành có thể terminate app ở background mà không có callback cuối đáng tin cậy.

```swift
import SwiftUI

struct SceneLifecycleView: View {
    @Environment(\.scenePhase) private var scenePhase

    var body: some View {
        Text("Scene lifecycle")
            // iOS 17+; iOS 14-16 dùng onChange nhận newValue.
            .onChange(of: scenePhase) { _, phase in
                switch phase {
                case .active:
                    print("Resume / refresh if needed")
                case .inactive:
                    print("Pause sensitive UI if needed")
                case .background:
                    print("Persist small changes / suspend work")
                @unknown default:
                    break
                }
            }
    }
}
```

* active: scene tương tác được; refresh token/data theo policy nếu cần.
* inactive: scene không active tạm thời (interruption/transition); không mặc định user đã logout.
* background: lưu state cần thiết, dừng tác vụ không cần thiết; iOS giới hạn background execution.
* App quay lại foreground không nhất thiết gọi onAppear vì screen identity và appearance có thể không đổi. Dùng scenePhase cho app/scene resume. Multi-window cần xác định scope từng scene; không giả định một scene background nghĩa toàn app background.

### 4.8. Áp dụng vào dự án Chat / Livestream / MVVM

| Tác vụ | Đặt ở đâu |
| --- | --- |
| Inject repository, nhận route ID | init nhẹ |
| Render loading/error/content | body |
| Fetch detail, pagination theo ID | .task / .task(id:) |
| Refresh khi quay lại | .task hoặc onAppear trigger theo policy |
| Tracking screen impression | onAppear với dedup và điều kiện visibility |
| Search/filter | .task(id:) + debounce/cancellation |
| Timer/animation theo screen | onAppear/onDisappear hoặc cancellable task |
| WebSocket connection dùng chung | Session/service owner, actor nếu shared mutable state |
| Subscribe room-specific events | Task/subscription theo screen hoặc room identity |
| Foreground reconnect / refresh token | scenePhase + session policy |
| Cleanup tài nguyên của model | Explicit cancel/stop, deinit khi phù hợp |

### 4.9. Câu hỏi phỏng vấn về lifecycle

**Q: SwiftUI có viewDidLoad không?** Không có callback tương đương 1:1. Dùng .task cho async initial load, guard theo model identity nếu chỉ cần một lần.

**Q: init và body được gọi bao nhiêu lần?** Có thể nhiều lần, framework quyết định; không đặt side effects ở đó.

**Q: State đổi thì onAppear có gọi lại không?** Không mặc định. State change có thể invalidate body; appearance thay đổi mới liên quan onAppear.

**Q: Push B rồi pop về A, @State có reset không?** Thường không nếu identity A vẫn giữ trong stack. Nếu identity bị remove/đổi thì state có thể reset.

**Q: onAppear có tương đương viewDidAppear không?** Không; không bảo đảm animation đã hoàn thành hay frame thực sự đã hiển thị.

**Q: onDisappear có nghĩa ViewModel deinit không?** Không. Model có thể vẫn được owner khác giữ, hoặc screen chỉ tạm bị che.

**Q: .task khác Task trong onAppear thế nào?** .task gắn cancellation với view; Task tự tạo cần quản lý handle/lifetime nếu muốn cancel khi screen biến mất.

**Q: .task(id:) hoạt động thế nào?** Khi ID đổi, task cũ được cancel và task mới bắt đầu; cần cooperative cancellation và chống stale result.

**Q: Khi nào @StateObject được tạo lại?** Khi ownership/identity mới được tạo; init của View chạy lại không đồng nghĩa tạo lại owned model.

**Q: App vào background có gọi onDisappear không?** Không bảo đảm. Quan sát scenePhase để xử lý scene lifecycle.

**Q: Tại sao không dùng UUID() làm .id mỗi body?** Identity đổi liên tục có thể reset state, tạo lại model/task và gây performance overhead.

**Bài tập:** Chạy LifecycleDemo, tăng count, push/pop, đổi tab, present sheet và đưa app background; đối chiếu log với state còn hay mất. Thử đổi .id và kiểm tra model deinit. Thử đổi productID trong lúc fetch để kiểm tra cancellation.

### Tài liệu tham khảo lifecycle

* [Apple WWDC — Demystify SwiftUI](https://developer.apple.com/videos/play/wwdc2021/10022/)
* [Apple — View.onAppear](https://developer.apple.com/documentation/swiftui/view/onappear(perform:))
* [Apple — View.task](https://developer.apple.com/documentation/swiftui/view/task(priority:_:))
* [Apple — StateObject](https://developer.apple.com/documentation/swiftui/stateobject)
* [Apple — ScenePhase](https://developer.apple.com/documentation/swiftui/scenephase)

## 5. Layout: Auto Layout vs SwiftUI

UIKit giải hệ constraint theo priority/intrinsic size. SwiftUI dùng size proposal: parent đề xuất kích thước, child chọn size, parent đặt child. Modifier tạo view mới bao quanh view cũ, thứ tự quan trọng.

```swift
Text("Hello")
    .padding(16)
    .background(Color.blue) // background bao cả padding

Text("Hello")
    .background(Color.blue)
    .padding(16) // padding nằm ngoài background
```

* VStack/HStack tương tự stack view nhưng không đồng nhất constraint. Spacer() chiếm không gian linh hoạt; layoutPriority hỗ trợ phân bổ size, không phải Auto Layout priority 1000.
* .frame(maxWidth: .infinity, alignment: .leading) nhận width đề xuất; không đặt width cứng theo UIScreen để hỗ trợ split view.
* GeometryReader nhận proposal và thường chiếm không gian có sẵn; dùng khi thực sự cần geometry, không lồng tùy ý.
* safeAreaInset, safe area, ScrollView, Dynamic Type; fixedSize chỉ khi cần intrinsic size, tránh text overflow.
* LazyVStack/LazyVGrid tạo content khi cần; List có behavior row/selection/swipe, không mặc định giống UITableView cell lifecycle.

## 6. MVVM + REST API thực tế: danh sách sản phẩm

Ví dụ chạy từ iOS 15+, endpoint minh họa; truyền URL backend thật khi tích hợp. Repository độc lập UI, ViewModel chịu trách nhiệm state, View chỉ render.

```swift
import Foundation

struct Product: Decodable, Identifiable, Hashable, Sendable {
    let id: Int
    let title: String
}

protocol ProductRepository: Sendable {
    func fetchProducts() async throws -> [Product]
}

struct RemoteProductRepository: ProductRepository {
    let url: URL

    func fetchProducts() async throws -> [Product] {
        let (data, response) = try await URLSession.shared.data(from: url)
        guard let response = response as? HTTPURLResponse,
              (200..<300).contains(response.statusCode) else {
            throw URLError(.badServerResponse)
        }
        return try JSONDecoder().decode([Product].self, from: data)
    }
}
```

```swift
import SwiftUI

@MainActor
final class ProductsModel: ObservableObject {
    enum State {
        case idle, loading, loaded([Product]), failed(String)
    }

    @Published private(set) var state: State = .idle
    private let repository: any ProductRepository
    private var generation = 0

    init(repository: any ProductRepository) {
        self.repository = repository
    }

    func load() async {
        generation += 1
        let requestID = generation
        state = .loading
        do {
            let products = try await repository.fetchProducts()
            try Task.checkCancellation()
            guard requestID == generation else { return }
            state = .loaded(products)
        } catch is CancellationError {
            guard requestID == generation else { return }
            state = .idle
        } catch {
            guard requestID == generation else { return }
            state = Task.isCancelled ? .idle : .failed("Could not load products")
        }
    }
}

struct ProductsView: View {
    @StateObject private var model: ProductsModel

    init(repository: any ProductRepository) {
        _model = StateObject(wrappedValue: ProductsModel(repository: repository))
    }

    var body: some View {
        Group {
            switch model.state {
            case .idle, .loading:
                ProgressView()
            case .loaded(let products):
                if products.isEmpty {
                    Text("No products")
                } else {
                    List(products) { product in
                        Text(product.title)
                    }
                }
            case .failed(let message):
                VStack {
                    Text(message)
                    Button("Retry") { Task { await model.load() } }
                }
            }
        }
        .task { await model.load() }
        .refreshable { await model.load() }
    }
}
```

Generation chống stale response khi refresh và retry overlap. Cancellation không đảm bảo server dừng xử lý, chỉ không dùng kết quả cũ. Production có thể giữ content khi refresh, thêm pagination và offline cache. Unit test inject fake repository trả success/failure, không cần render UI.

## 7. Navigation

UIKit pushViewController/popViewController, present/dismiss; Coordinator giữ navigation. SwiftUI NavigationStack (iOS 16+) quản lý stack dựa trên value/path.

```swift
import SwiftUI

struct CatalogView: View {
    @State private var path: [Int] = []

    var body: some View {
        NavigationStack(path: $path) {
            List([1, 2, 3], id: \.self) { id in
                NavigationLink("Product \(id)", value: id)
            }
            .navigationTitle("Catalog")
            .navigationDestination(for: Int.self) { id in
                Text("Detail \(id)")
            }
        }
    }
}
```

path.append(id) push bằng code; path.removeAll() pop root. Với app lớn dùng enum Route: Hashable, Coordinator/router quản lý deep link và auth guard. sheet(item:) cho optional identifiable item, tránh hai boolean bất đồng bộ. NavigationView cho OS cũ; kiểm tra availability.

## 8. UIKit ↔ SwiftUI

### Nhúng SwiftUI vào UIKit (UIHostingController)

```swift
import UIKit
import SwiftUI

final class LegacyCatalogController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()
        let host = UIHostingController(rootView: CounterView())
        addChild(host)
        host.view.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(host.view)
        NSLayoutConstraint.activate([
            host.view.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            host.view.bottomAnchor.constraint(equalTo: view.safeAreaLayoutGuide.bottomAnchor),
            host.view.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            host.view.trailingAnchor.constraint(equalTo: view.trailingAnchor)
        ])
        host.didMove(toParent: self)
    }
}
```

Có thể push/present hosting controller thay vì containment. Khi remove child: willMove(toParent:nil), remove view, removeFromParent. Dùng chung ViewModel/service thay vì copy state qua hai UI.

### Nhúng UIKit vào SwiftUI (UIViewRepresentable)

```swift
import SwiftUI
import UIKit

struct LegacyTextField: UIViewRepresentable {
    @Binding var text: String

    func makeCoordinator() -> Coordinator { Coordinator(self) }

    func makeUIView(context: Context) -> UITextField {
        let field = UITextField()
        field.borderStyle = .roundedRect
        field.addTarget(context.coordinator,
                        action: #selector(Coordinator.changed(_:)),
                        for: .editingChanged)
        return field
    }

    func updateUIView(_ uiView: UITextField, context: Context) {
        context.coordinator.parent = self
        if uiView.text != text { uiView.text = text }
    }

    final class Coordinator: NSObject {
        var parent: LegacyTextField

        init(_ parent: LegacyTextField) { self.parent = parent }

        @objc func changed(_ field: UITextField) {
            parent.text = field.text ?? ""
        }
    }
}
```

makeUIView tạo view, updateUIView đồng bộ khi state đổi; Coordinator chuyển delegate/event về Binding. Không set state vô điều kiện trong updateUIView, dễ vòng lặp. UIViewControllerRepresentable cho SDK có UIViewController. dismantleUIView để cleanup observer/resource.

## 9. Performance, animation, accessibility và lỗi thường gặp

* body phải nhẹ, không decode ảnh, query DB hoặc tạo network request. Dùng async service, downsample, cache, lazy container.
* Stable ID và state scope nhỏ; không đưa mọi app state vào một object lớn. Profile bằng Instruments, đừng dùng EquatableView/memoization theo thói quen.
* withAnimation thay đổi state trong transaction; .animation(_:value:) theo value cụ thể. Không animate mọi update lớn.
* accessibilityLabel, accessibilityValue, Dynamic Type, VoiceOver, contrast, Reduce Motion. UIKit accessibility tương tự nhưng gắn lên UIView.
* Preview dùng fake data/repository, không gọi production API. XCUITest chọn accessibilityIdentifier.
* @EnvironmentObject thiếu injection gây crash; @StateObject có thể giữ model cũ khi parameter đổi; dùng identity hoặc phương án ownership phù hợp.
* List nested scroll/GeometryReader dễ gây layout bất ngờ; thử size class/iPad, landscape, keyboard.

## 10. Q&A phỏng vấn

**Q: SwiftUI là MVC hay MVVM?** Framework UI không bắt buộc architecture. View state local phù hợp feature đơn giản, ViewModel tách nghiệp vụ/API cho feature phức tạp. Domain/data độc lập UI.

**Q: body chạy lại có nghĩa render toàn bộ màn hình?** Không. Body mô tả mới, SwiftUI reconcile theo dependency/identity. Không dựa vào số lần body chạy như lifecycle contract.

**Q: StateObject vs ObservedObject?** Ownership/lifetime. Parent tạo một model, child observe; nếu child tự sở hữu thì StateObject.

**Q: Khi nào @State vs @Binding?** State là source of truth local; Binding đọc/ghi source của owner.

**Q: @Observable khác ObservableObject?** Observation theo property access, iOS 17; ObservableObject phát objectWillChange/@Published, hỗ trợ OS cũ hơn.

**Q: onAppear vs task?** onAppear callback đồng bộ có thể lặp; task hỗ trợ async và cancellation theo view lifetime.

**Q: Có nên migrate cả app UIKit sang SwiftUI?** Không mặc định. Chọn theo deployment target, SDK, chi phí test, complexity. Migrate screen-by-screen qua UIHostingController, chia sẻ domain/repository.

**Q: SwiftUI list hiện sai state sau reorder?** Kiểm tra stable ID, ownership state và ForEach identity.

**Q: Làm sao test ViewModel SwiftUI?** Inject fake repository, test state transitions/async cancellation, UI test luồng người dùng; không cần phụ thuộc body.

### Bài tập thực hành

1. Viết Counter UIKit và SwiftUI, thêm reset và disable khi count = 0.
2. Tạo Product list có loading/empty/error/retry, fake repository trả lỗi sau delay.
3. Thêm search debounce/cancellation, kiểm tra response cũ không ghi đè kết quả mới.
4. Nhúng SwiftUI Product detail vào UIKit navigation, giữ cùng repository.
5. Thử đổi ID trong ForEach, quan sát state; sửa bằng stable ID.

### Tham khảo

* [SwiftUI - Apple](https://developer.apple.com/documentation/swiftui)
* [UIKit - Apple](https://developer.apple.com/documentation/uikit)
* [Observation - Apple](https://developer.apple.com/documentation/observation)
* [SwiftUI - FX Studio](https://fxstudio.dev/category/code/swiftui/page/6/)

## Câu hỏi phỏng vấn tình huống

**Q: Modifier .padding trước .background khác sau?** Modifier wrap view theo thứ tự, background sau padding phủ cả padded area; background trước padding chỉ phủ content.

**Q: NavigationStack path chứa gì?** Stable Hashable route values/IDs, không giữ VC hoặc mutable managed model; navigationDestination map route, deep link validate/auth.

**Q: UIKit representable updateUIView có gọi nhiều lần?** Có, sync state idempotently, không set Binding vô điều kiện gây feedback loop; coordinator refresh parent binding, cleanup observer.

**Q: SwiftUI dùng UIKit delegate như nào?** UIViewRepresentable/UIViewControllerRepresentable, Coordinator chuyển delegate events sang Binding/closure, UI lifecycle theo framework.

**Q: StateObject init nhận parameter thay đổi?** Model lifetime theo view identity, initial parameter mới không mặc định recreate; đổi identity có chủ đích hoặc inject owner model.
